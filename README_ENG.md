# Multi-user RAG assistant

[English](/README_ENG.md) · [Русский](/README.md) · [English (PDF)](/README_ENG.pdf) · [Русский (PDF)](/README.pdf)

Users upload documents to a personal library and ask questions in the browser. The assistant retrieves relevant passages, passes them to a local model and shows the source page so the reader can check the answer.

[Workspace](#section-2) · [Documents](#section-3) · [Retrieval and generation](#section-4) · [Data model](#section-5) · [Connections](#section-6) · [Repository map](#section-7) · [Runbook](#section-8)

### How the components connect

```mermaid
flowchart TD
    ui["Browser"]
    api["FastAPI"]
    smtp["SMTP"]
    doc["Document worker"]
    db["PostgreSQL"]
    gen["Generation service"]
    ui -->|"HTTP / SSE"| api
    api -->|"email"| smtp
    api -->|"SQL"| db
    doc -->|"revisions"| db
    gen -->|"requests"| db
```

| Component | What it does |
| --- | --- |
| Browser UI | Manages conversations, uploads and source selection. The active tab receives answer events. |
| Backend | Runs three processes. The API handles HTTP, the document worker indexes files, and the generation service runs answer requests. |
| PostgreSQL + pgvector | Stores application state and embeddings. Retrieval is scoped to the document owner and published revision. |

**Two ways to ask**

Search all ready documents in your library or select individual files. With no selection and no ready documents, the assistant opens a general chat with the local model.

[Backend](/backend/app/launcher.py) · [API](/backend/app/main.py) · [Frontend](/frontend/src/app.js)

<a id="section-2"></a>

## How to check an answer against its source

Open the evidence panel for an answer. In this example, a question about the annual budget is linked to a passage on page 1 of budget-evidence.txt. The screenshot shows the Russian interface.

![The right panel shows the file, page and exact quotation: “The annual budget is 100 euros.”](/docs/images/answer-evidence.png)

| Action | What to look for |
| --- | --- |
| 1. Upload a file | Select files in Documents, upload them and wait until they are ready. For PDFs you can compare page text with the original. |
| 2. Ask a question | Open a conversation, choose sources and send a question. You can stop generation while an answer is in progress. |
| 3. Check a citation | In the evidence panel, match the citation number, file name, page and saved passage. The source record shows which passages reached the model. |

[UI](/frontend/src/conversations.js) · [Library](/frontend/src/documents.js)

<a id="section-3"></a>

## From upload to searchable text

The API registers the upload before accepting the original bytes. The worker checks the digest, extracts text and builds a new revision. Retrieval can use the revision once every page has been published together.

### Document pipeline

```mermaid
flowchart LR
    a["Upload"]
    b["Original"]
    c["Text / OCR"]
    d["Passages"]
    e["E5 · 384"]
    f["Publish"]
    a -->|"PUT"| b
    b -->|"SHA-256"| c
    c -->|"pages"| d
    d -->|"text"| e
    e -->|"vectors"| f
```

| File | Processing |
| --- | --- |
| TXT, MD | Decodes UTF-8 with optional BOM. Each passage retains its start and end offsets. |
| DOCX | Extracts paragraphs and supporting document parts. Embedded images pass through OCR and each passage retains its archive part name. |
| PDF | PaddleOCR-VL reads printed text. D-FINE locates handwriting regions, which Qwen transcribes with a vision projector. Skipped regions are excluded from retrieval. |

**After a correction**

The owner checks the text against the original and submits a correction. The worker indexes a new revision and switches the published version after processing succeeds.

[Worker](/backend/app/document_worker.py) · [OCR](/backend/app/ocr.py) · [Limits](/backend/config/documents.toml)

<a id="section-4"></a>

## Which passages reach the model

The request records its search scope when submitted. By default, multilingual-e5-small encodes the question as a 384-dimensional vector and pgvector ranks passages by cosine similarity.

### How the prompt is assembled

```mermaid
flowchart LR
    q["Question"]
    e["E5 · query"]
    p["pgvector"]
    k["Context"]
    m["Qwen3.5-2B"]
    a["Answer"]
    q -->|"text"| e
    e -->|"vector"| p
    p -->|"up to 12"| k
    k -->|"prompt"| m
    m -->|"SSE"| a
```

| Condition | Behavior |
| --- | --- |
| Explicit selection | Retrieval stays within that selection. If none of the selected documents are ready, the API returns 409 no_ready_sources. |
| No selection | The request uses all ready documents belonging to the owner. If none are ready, it runs in chat mode. |
| Similarity and budget | The default cutoff is 0.75, with up to 12 passages. To fit the context window, older turns are dropped first, then the lowest-ranked passages. |

**Reading the source record**

found records retrieved passages and passed records those included in the prompt. The marker [source:1] points to the first included passage. Its citation carries the revision, page, offsets and text. If no passage fits or qualifies in document mode, the record flags insufficient evidence.

[RAG](/backend/app/rag.py) · [SQL](/backend/app/sources.py) · [TOML](/backend/config/runtime.toml)

<a id="section-5"></a>

## How an answer refers to a revision

PostgreSQL records two related paths. One leads from a conversation to a request, the other from a document to its pages. The request_sources table records the revisions on which a request depended.

### Core table relationships

```mermaid
flowchart LR
    conv["conversations"]
    req["requests"]
    rs["request_sources"]
    doc["documents"]
    rev["source_revisions"]
    pg["source_pages"]
    conv -->|"1:N"| req
    req -->|"1:N"| rs
    doc -->|"1:N"| rev
    rev -->|"1:N"| pg
    rs -->|"revision"| rev
```

| Group | What it stores |
| --- | --- |
| accounts, sessions, tabs | Account, session and tab presence are used to check access before delivering events. |
| documents, document_files | Owner, current published revision, upload state, file name and original digest. |
| source_pages, source_chunks | Page, passage type, text, coordinates and vector. Full page text and OCR regions live in document_page_texts. |
| requests, messages, events | Questions, answers, source records and events for the tab. LangGraph stores checkpoints in the same database. |

[SQLAlchemy models](/backend/app/models) · [Alembic](/backend/migrations/versions)

<a id="section-6"></a>

## External sources and storage

At runtime, users supply the documents and models load from disk. Model publishers are contacted when an operator explicitly downloads the installation artifacts.

### Setup and runtime connections

```mermaid
flowchart LR
    hf["Hugging Face"]
    prep["prepare_models.py"]
    weights["rag/local_models"]
    user["User files"]
    api["FastAPI"]
    fs["storage.originals"]
    mail["SMTP"]
    db["PostgreSQL"]
    worker["Worker"]
    hf -->|"HTTPS"| prep
    prep -->|"weights"| weights
    user -->|"HTTP"| api
    api -->|"bytes"| fs
    api -->|"SQL"| db
    api -->|"email"| mail
    fs -->|"read"| worker
    worker -->|"index"| db
```

| From → to | What moves and when |
| --- | --- |
| Browser ⇄ API | HTTP carries files, account operations and questions. Server-Sent Events stream answer progress back. The public frontend config sets the API origin. |
| API → SMTP → mailbox | A one-use registration verification link. SMTP host, transport security and credentials are configured on the server. |
| API ⇄ disk → worker | Originals default to backend/var/originals. The worker reads the file and verifies SHA-256. |
| Services ⇄ PostgreSQL | Sessions, history, pages and vectors are persisted via psycopg. Embeddings require the vector extension. |
| Hugging Face → disk | prepare_models.py downloads pinned revisions or copies a prepared directory. File sizes and SHA-256 digests are checked against the manifest. |

### Model artifact size by publisher repository

| Repository | Size, GB | Share of total |
| --- | ---: | ---: |
| Qwen3.5-2B-GGUF | 1.95 | 47% |
| PaddleOCR-VL-1.5-GGUF | 1.82 | 44% |
| dfine-egret-x-rukopys-ONNX | 0.25 | 6% |
| multilingual-e5-small | 0.14 | 3% |

Total of 4.15 GB in the manifest, including projectors and tokenizer. GB = 10⁹ bytes.

[Manifest](/backend/config/models.toml) · [SMTP / SQL](/backend/config/service.local.example.toml)

<a id="section-7"></a>

## Where to find the implementation

The application has two entry points. The backend launches the API and workers. The frontend serves HTML and JavaScript separately and supplies the public API origin.

```text
./
├─ frontend/                web interface
│  ├─ main.py               static HTTP server
│  ├─ src/                  conversations, documents, accounts
│  └─ config/               public settings
├─ backend/                 API and workers
│  ├─ main.py               launches three processes
│  ├─ prepare_models.py     prepares model artifacts
│  ├─ app/                  API, retrieval, OCR, inference
│  ├─ config/               TOML templates and model manifest
│  ├─ migrations/           PostgreSQL schema and Alembic
│  └─ tests/                application tests
├─ rag/local_models/        local model weights
└─ harness/                 rules, decisions and test evidence
```

| To inspect… | Start here |
| --- | --- |
| Trace an answer | backend/app/answers.py admits the request, rag.py builds context, generation.py coordinates inference and sources.py checks citations. |
| Configure an installation | service.local.toml in backend/config sets the database, SMTP and paths. Its counterpart in frontend/config sets public addresses. |
| Find tests | backend/tests/browser covers UI interactions, integration covers end-to-end scenarios, and runtime exercises model execution. |

[Backend](/backend) · [Frontend](/frontend) · [Tests](/backend/tests)

<a id="section-8"></a>

## Prepare a local installation

Run these commands from the repository root on Linux. The backend requires Python 3.12, uv and a compatible CPU build of llama.cpp with MTMD. The frontend uses the Python 3.11+ standard library.

### 1. Prepare the services and configuration

Provision a PostgreSQL database with pgvector and a role that can apply migrations. Enable the vector extension in the database or grant permission to create it. Arrange SMTP for registration. Copy the template once and fill in the DSN, mail settings and model paths in the local file.

```sh
cp -n backend/config/service.local.example.toml backend/config/service.local.toml
uv sync --project backend --frozen
```

### 2. Prepare models and native libraries

To download the complete model set, run the following command. If you already have the files, replace --download with --source /path/to/models. At startup the bootstrap checks native library hashes against KNOWN_NATIVE. A fresh machine may require additional native setup after uv sync.

```sh
python3.12 backend/prepare_models.py --download
```

### 3. Start the backend and frontend in separate terminals

```sh
# Terminal 1
python3.12 backend/main.py
# Terminal 2
python3 frontend/main.py
```

**First request**

Open http://127.0.0.1:8080, register and verify your email. Upload a short TXT containing a known fact, wait until it is ready and ask about that fact. Check the page and quotation in the evidence panel. Public API settings are available at http://127.0.0.1:8000/api/public-settings.

[Bootstrap](/backend/bootstrap.py) · [Config template](/backend/config/service.local.example.toml) · [Models](/backend/prepare_models.py)
