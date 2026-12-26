# DocuMind AI

[![Python](https://img.shields.io/badge/Python-3.11%2B-blue.svg)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/UI-Streamlit-FF4B4B.svg)](https://streamlit.io/)
[![Requests](https://img.shields.io/badge/HTTP-requests-0284c7.svg)](https://requests.readthedocs.io/)
[![Docker](https://img.shields.io/badge/Container-Docker-2496ED.svg)](https://www.docker.com/)
[![Indic Corpus API](https://img.shields.io/badge/API-Indic%20Corpus%20v1-6d28d9.svg)](https://api.corpus.swecha.org)

Intelligent corpus document assistant with a Streamlit web dashboard, a Tkinter desktop client, and a Typer command-line interface. DocuMind AI connects to the **Indic Corpus Collections API** (`https://api.corpus.swecha.org`) to search, inspect, ingest, and summarize corpus records.

> **Documentation scope:** This README documents the code currently published in this repository. The previous root README contained an unrelated personal profile and has been replaced with project documentation.

---

## Overview

DocuMind AI provides a unified interface for exploring documents stored in the Indic Corpus platform. Authenticated users can search records by keyword, browse categories, inspect full document metadata and extracted content (including audio transcriptions and audio playback when a file URL is present), upload files for indexing, and generate extractive summaries from available text.

## Problem Statement

Corpus documents are distributed across categories and formats, and raw API responses can be difficult to explore without a friendly interface. Users need a single workflow to authenticate, discover relevant records, read extracted text or transcriptions, inspect metadata, and submit new documents without writing HTTP requests manually.

## Proposed Solution

A lightweight Python client that wraps the Indic Corpus REST API and exposes the workflow through three interfaces:

- **Streamlit web app** (`documind-ai/client/app.py`) — primary dashboard, packaged in the included `Dockerfile`.
- **Tkinter desktop GUI** (`documind-ai/client/gui.py`).
- **Typer CLI** (`documind-ai/client/main.py`).

All interfaces share `api_client.py`, `auth.py`, `config.py`, and `session.py`.

## Key Implemented Features

| Feature | Implementation | API / Local behaviour |
| :--- | :--- | :--- |
| Phone/password login | `auth.login()`, `app.py`, `gui.py`, `main.py` | `POST /api/v1/auth/login`; stores `access_token` via `session.py` |
| Account registration form | `app.py`, `gui.py` | Attempts `POST /auth/register`; falls back to saving a local session entry |
| Keyword search | `CorpusClient.search()` | `GET /api/v1/records/search?query=...`, merged with locally uploaded records |
| Category explorer | `CorpusClient.get_categories()` | `GET /api/v1/categories/` |
| Full record inspection | `CorpusClient.get_record()`, `extract_complete_text()` | `GET /api/v1/records/{id}`; shows language, word count, type, extracted text/transcription, raw JSON, and download/file URL |
| Audio playback | `app.py` record viewer | `st.audio(file_url)` when `media_type` or file extension indicates audio |
| Document upload | `CorpusClient.upload_document()` | Streams a single binary chunk to `POST /api/v1/records/upload/chunk` and indexes the record in `local_uploads_db.json` |
| Extractive summarization | `CorpusClient.summarize()`, `app.py` | `GET /api/v1/records/{id}/extracted_text` or first sentences of locally stored text; no LLM call |
| Session persistence | `session.py` | `session.json` in the working directory |
| Local upload index | `api_client.py` | `local_uploads_db.json` in the working directory |

## Technology Stack

- **Language:** Python (Docker image uses Python 3.11; `pyproject.toml` declares `requires-python = ">=3.14"` for the CLI environment)
- **Web UI:** Streamlit with custom dual-theme CSS in `app.py`
- **Desktop UI:** Tkinter (Python standard library)
- **CLI:** Typer + Rich (`pyproject.toml`)
- **HTTP client:** `requests`
- **Containerisation:** `Dockerfile` (Python 3.11 slim, Streamlit on port 10000)

Runtime dependencies for the containerised web app are listed in `documind-ai/client/requirements.txt`: `streamlit`, `requests`.

## Application Architecture

```mermaid
flowchart LR
  subgraph Clients["User Interfaces"]
    Web["Streamlit Web App<br/>client/app.py"]
    Desktop["Tkinter GUI<br/>client/gui.py"]
    CLI["Typer CLI<br/>client/main.py"]
  end

  subgraph Shared["Python Client Layer (client/)"]
    Auth["auth.py<br/>login()"]
    Api["api_client.py<br/>CorpusClient"]
    Sess["session.py<br/>session.json"]
    Cfg["config.py<br/>BASE_URL"]
    Local["local_uploads_db.json"]
  end

  subgraph External["External Service"]
    Corpus["Indic Corpus Collections API<br/>https://api.corpus.swecha.org"]
  end

  Web --> Auth
  Web --> Api
  Desktop --> Auth
  Desktop --> Api
  CLI --> Auth
  CLI --> Api
  Auth --> Corpus
  Api --> Cfg
  Api --> Sess
  Api --> Local
  Api -->|"HTTP + Bearer token"| Corpus
```

### Document Processing Workflow

1. **Authenticate** with phone number and password via `/api/v1/auth/login`; the returned `access_token` is stored in `session.json` and attached as an `Authorization: Bearer` header.
2. **Discover** records through keyword search (`/api/v1/records/search`) and category listing (`/api/v1/categories/`), merged with the local upload index.
3. **Inspect** a record by ID (`/api/v1/records/{id}`); `extract_complete_text()` resolves `extracted_text.segments` (ASR word segments), `extracted_text.text`, or common text keys (`raw_text`, `transcription`, `full_text`, `text`, `content`, `body`, `description`). Audio URLs are played via `st.audio`.
4. **Ingest** a selected file by streaming it as chunk 0 to `/api/v1/records/upload/chunk` and saving its filename/text/metadata locally so it appears immediately in search, view, and summarise views.
5. **Summarise** by reading `/api/v1/records/{id}/extracted_text` (or local text) and displaying the first sentences as an executive overview and key highlights. This is extractive text formatting, not generative AI summarization.

## Supported Document Formats

The file pickers in `app.py` and `gui.py` accept: **PDF, TXT, DOCX, CSV**.

`upload_document()` reads the file as UTF-8 text (ignoring decode errors) for the local index and streams the raw bytes as `text/plain` in the chunk upload.

## Supported Languages

There is no hardcoded language whitelist. `upload_document()` defaults to `language="en"` (currently unused in the request payload), and the record viewer displays the corpus-provided `language` field, falling back to the label `"Telugu / Indic"` when absent. Supported languages are therefore determined by the Indic Corpus backend.

## Project Directory Structure

```text
.
├── README.md                       # This project README
└── documind-ai/
    ├── Dockerfile                  # Python 3.11 slim + Streamlit on port 10000
    └── client/
        ├── README.md               # Existing brief client notes (kept as-is)
        ├── app.py                  # Streamlit web dashboard (main entrypoint)
        ├── gui.py                  # Tkinter desktop client
        ├── main.py                 # Typer CLI commands
        ├── api_client.py           # CorpusClient: search, view, upload, summarize
        ├── auth.py                 # POST /api/v1/auth/login
        ├── config.py               # BASE_URL = https://api.corpus.swecha.org
        ├── session.py              # session.json read/write/clear
        ├── requirements.txt        # streamlit, requests
        ├── pyproject.toml          # CLI project metadata (Typer, Rich, requests, openai)
        ├── uv.lock                 # Lockfile for the CLI environment
        ├── test_login.py           # Manual interactive login smoke script
        ├── sample_data.py          # Static sample records used by CLI categories
        ├── content.txt             # Sample corpus text document
        ├── notes.txt               # Sample corpus text document
        └── .gitignore              # Ignores session.json and local_uploads_db.json
```

## Prerequisites

- Python 3.11+ (matches the Dockerfile; `pyproject.toml` specifies `>=3.14` for the CLI/uv environment)
- `pip` (or `uv` for the CLI environment)
- Network access to `https://api.corpus.swecha.org` and valid Indic Corpus account credentials
- Docker (optional, for containerised web app)

## Installation

Clone and install the web app dependencies:

```bash
git clone https://github.com/aksharavangari/Documind-ai.git
cd Documind-ai/documind-ai/client
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

For the Typer CLI dependencies declared in `pyproject.toml`, you can alternatively use `uv sync` inside `documind-ai/client/`.

## Environment Variable Configuration

The current codebase does **not** read any environment variables. There is no `.env` file or `os.environ` usage. The only configurable endpoint is the constant `BASE_URL` in `client/config.py`:

```python
BASE_URL = "https://api.corpus.swecha.org"
```

To point the clients at a different Indic Corpus deployment, edit that constant before running.

## Google Gemini API Setup

**No Google Gemini API integration exists in this repository.** A search of the published source shows no `google-genai`, Gemini client, or `GEMINI_API_KEY` usage; the "Summarize Document" view builds an extractive summary from `/api/v1/records/{id}/extracted_text` or local text, and `pyproject.toml` lists `openai` as a dependency but it is not imported by any source file. Consequently, **no API key is required or configured** to run the application as published. If generative summaries are added later, credentials should be supplied via environment variables and never committed to the repository.

## Local Application Startup

Run the Streamlit web dashboard from `documind-ai/client/`:

```bash
streamlit run app.py
```

Optional Typer CLI commands from the same directory:

```bash
python main.py --help
python main.py login
python main.py search "keyword"
python main.py categories
python main.py version
```

Manual login check:

```bash
python test_login.py
```

> Note: `main.py` contains legacy demo commands (`view`, `summarize`, `category`, `upload`) that call methods such as `get_document()` on `CorpusClient` or read `sample_data.py`. These are demo-mode commands and are not connected to the live corpus API.

## Docker Instructions

The `Dockerfile` is located at `documind-ai/Dockerfile` and uses `documind-ai/` as its build context:

```bash
cd Documind-ai/documind-ai
docker build -t documind-ai .
docker run --rm -p 10000:10000 documind-ai
```

Then open `http://localhost:10000`. The container installs `client/requirements.txt`, copies `client/` into `/app`, exposes port `10000`, and starts `streamlit run app.py --server.port=10000 --server.address=0.0.0.0`.

## Usage

1. Open the Streamlit app and sign in with your Indic Corpus phone number and password under **Login**, or create an account under **Create Account**.
2. Use the sidebar to navigate:
   - **Search Documents** — enter a keyword to search live and locally indexed records; expand a result to preview content and record ID.
   - **Categories Explorer** — list categories returned by the API.
   - **View Document Record** — enter a Record ID to see metadata, language, word count, audio player (if audio), extracted text/transcription, original file link, and raw JSON.
   - **Upload File to Corpus** — select a PDF/TXT/DOCX/CSV file and upload it; the record is streamed to the API chunk endpoint and indexed locally.
   - **Summarize Document** — enter a Record ID to view an extractive overview and key highlights.
3. Use **Logout** to clear the in-memory Streamlit session state.

## Screenshots

No application screenshots are committed to this repository, so none are embedded here.

## Privacy and Security Considerations

- Authentication uses bearer tokens from `/api/v1/auth/login` in the `Authorization` header.
- `session.py` writes `session.json` in the working directory containing the phone number, **plaintext password**, username, and `access_token`. The file is listed in `.gitignore`, but it is not encrypted; avoid running on shared machines and remove it after use.
- `local_uploads_db.json` stores the text content of uploaded files locally and is also gitignored.
- The registration path in `app.py`/`gui.py` falls back to saving credentials locally when the register endpoint fails, without confirming account creation; treat this as a known weakness rather than verified registration.
- API error responses and metadata are displayed in the UI; avoid sharing raw JSON dumps containing sensitive corpus metadata.

## Current Limitations

- No generative AI / LLM summarization; summaries are sentence-based extractions from available text.
- Upload sends a single chunk (`chunk_index=0`, `total_chunks=1`) as `text/plain`, and the local record is what search/view/summarise read immediately; server-side ingestion status is not confirmed.
- Legacy CLI demo commands reference `CorpusClient.get_document()`, which does not exist in `api_client.py`.
- `client/README.md` is an older, incomplete document and contains unverified claims (for example, `POST /api/v1/summarize` and a Render deployment badge); this root README reflects the actual source code.
- Registration endpoint path differs between `app.py`/`gui.py` (`/auth/register`) and the `/api/v1/...` namespace used elsewhere.
- No automated test suite, license file, CI configuration, or production deployment configuration is present.

## Future Enhancements

- Replace local plaintext credential storage with encrypted/OS keychain session storage and add explicit logout token revocation.
- Verify and document the registration endpoint, and align it with the `/api/v1` API namespace.
- Add real server-side upload confirmation, multi-chunk uploads, and proper file-type handling for PDF/DOCX text extraction.
- Add optional generative summarization with a documented provider/API key setup.
- Fix or remove legacy CLI demo commands and reconcile `pyproject.toml` Python/dependency requirements with the Docker runtime.
- Add automated tests and a license file.

## Author & Contributions

Author: **Akshara Vangari** — [GitHub](https://github.com/aksharavangari), [LinkedIn](https://linkedin.com/in/akshara-vangari)

Contributions, issue reports, and improvements are welcome. Please open an issue or pull request against this repository.

## License

No license file is present in this repository. Until a license is added, no redistribution rights are granted beyond GitHub's platform terms.
