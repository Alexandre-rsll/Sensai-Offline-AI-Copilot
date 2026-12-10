# Sensai

An offline AI copilot for investigative journalists. Sensai indexes a leak of thousands of documents on an air-gapped machine, answers questions with a citation for every claim, and keeps the identity of the source out of every output.

![Python](https://img.shields.io/badge/python-3.10%2B-3776AB)
![LLM](https://img.shields.io/badge/LLM-Ollama%20(local)-black)
![Tests](https://img.shields.io/badge/tests-1680%2B-brightgreen)

## The problem

A journalist receives 5,000 internal documents from a whistleblower: PDFs, emails, bank exports, spreadsheets. Uploading a single file to a cloud AI service could expose the source. Reading everything by hand takes weeks.

Sensai runs entirely on the journalist's machine. It finds who is involved, how money moved, and when, and links every statement back to the exact document and passage it comes from. In investigative journalism, an unsourced claim is a defamation risk, so traceability is the core of the product.

## Features

| Area | What Sensai does |
|---|---|
| Document search (RAG) | Indexes PDF, EML, CSV, XLSX, HTML, Markdown and text files. Hybrid search (vectors + BM25), cross-encoder reranking and a relevance threshold, with filters by date, sender or folder. |
| Cited answers | Every answer cites numbered excerpts (`[1]`, `[2]`) with file, page or row. When the documents do not answer, Sensai says so. |
| Privacy guardrails | Rule-based redaction of the source's name, blocking of personal data in outgoing requests, refusal of private-life questions. |
| Fact checking | Amounts, dates and names are checked by code, then each sentence is judged against the evidence by a local model. |
| Multi-agent review | `/review` chains three personas: an investigator answers, a fact-checker verifies each claim, an editor writes the final text. |
| Memory | Saved sessions, a standing profile, an entity graph of people, companies and links, and a working case document updated after each answer. |
| Tools | Web search, sandboxed Python in Docker, file access with permissions, MCP servers. Anything that leaves the machine needs approval. |
| Observability | Every message is logged locally (prompt, answer, tokens, latency). Prompt versions can be compared and rolled back. |
| Evaluation | Retrieval benchmark (Recall@k, NDCG) and an adversarial suite (jailbreak, prompt injection, malformed inputs). |
| Interfaces | Terminal chat, local web UI, scheduled monitoring tasks, export to Markdown, PDF, HTML or JSON. |

## Architecture

```mermaid
flowchart LR
    U[Journalist] --> I[CLI / Web UI]
    I --> A[Agent]
    A --> G1[Input guardrails]
    G1 --> R[RAG: hybrid search + rerank]
    R --> DB[(SQLite + sqlite-vec)]
    A --> T[Tools: memory, web, code, files, MCP]
    A --> L[Ollama: local LLM]
    L --> G2[Output guardrails]
    G2 --> C[Fact check]
    C --> I
    A --> M[(Logs, sessions, memory)]
```

The code is split in two layers. `sensai/core` holds the logic: the agent emits events (text, tool calls, sources, warnings). `sensai/interfaces` (CLI and web) only displays those events, so both interfaces share the exact same behavior. Only `sensai/core/llm/ollama.py` talks to the model.

**Technical choices**

- **Ollama + small local models.** The machine can be offline and may have no GPU, so the project was designed and measured on 1.5B to 8B models running on CPU.
- **SQLite for everything.** The index, the vectors (sqlite-vec), full-text search (FTS5), memory, cache and logs are all local SQLite files. Nothing to install or host.
- **Structured outputs.** The fact-checker, the document editor and `/json` answers use JSON schemas enforced by Ollama, so a small model cannot return unusable output.
- **Code before model where possible.** Numbers and dates are compared by code, because small models misread French amounts like `480 000,00`.

## Tech stack

| Component | Technology | Role |
|---|---|---|
| Language | Python 3.10+ | Whole project |
| LLM runtime | Ollama | Chat, embeddings, structured outputs, tool calling |
| Embeddings | `qwen3-embedding:0.6b` | Semantic search |
| Reranker | sentence-transformers cross-encoder | Relevance scoring of candidates |
| Storage | SQLite, sqlite-vec, FTS5 | Index, vectors, keyword search, memory, logs |
| Web | FastAPI, Uvicorn | Local web UI and publication server |
| Documents | pypdf, openpyxl, reportlab | Parsing and PDF export |
| Tools | MCP SDK, Docker | External tool servers, sandboxed code |
| Tests | pytest | 1,680+ tests with a fake Ollama client |

## Installation

Requirements: Python 3.10+, [Ollama](https://ollama.com/download) running locally. Docker is optional (code execution only).

```bash
git clone <repo-url> sensai && cd sensai
python3 -m venv .venv
source .venv/bin/activate                # Windows: .venv\Scripts\activate

# Without a GPU, install the CPU build of torch first (skips several GB of CUDA libraries)
pip install torch --index-url https://download.pytorch.org/whl/cpu
pip install -r requirements.txt

cp .env.example .env
ollama pull llama3                       # chat model (set SENSAI_MODEL to change it)
ollama pull qwen3-embedding:0.6b         # embedding model for document search
```

## Usage

### Quick start

```bash
python -m sensai ingest ./leak/          # 1. index a folder of documents
python -m sensai                         # 2. start the chat
```

Then ask a question in natural language:

```
> Who requested the 480,000 EUR transfer to Alvor Consulting, and was there an invoice?
[search] 5 excerpts from 5 documents
Marc Vidal asked Claire Benoit to approve the transfer by email on 3 April 2023 [1].
There was no invoice at the time of payment [1][2].

Sources:
  [1] leak/emails/001.eml
  [2] leak/audit_report.pdf, p. 1-3
```

To try it without your own data, index the fictional case shipped with the repo: `python -m sensai ingest eval/corpus`.

### Commands

| Command | Description |
|---|---|
| `python -m sensai` | Start the terminal chat (same as `chat`) |
| `python -m sensai -p investigator` | Start with a persona (`investigator`, `fact_checker`, `editor`) |
| `python -m sensai --resume [ID]` | Resume the last conversation, or a given one |
| `python -m sensai -e other.env` | Use another configuration file |
| `python -m sensai ingest PATH...` | Index files or folders. Add `--rebuild` after changing the embedding model |
| `python -m sensai status` | Show what the index contains |
| `python -m sensai web [--port 8000]` | Open the chat in a local browser page at `http://127.0.0.1:8000` |
| `python -m sensai stats [--days N]` | Latency, tokens, error rate and prompt drift over the last N days |
| `python -m sensai eval FILE [--retrieval]` | Score answers or the retrieval pipeline on a question set |
| `python -m sensai attack [--category C]` | Run the adversarial test suite, export with `--out`, compare with `--compare` |
| `python -m sensai schedule [--once]` | Run scheduled monitoring tasks (`--once` for cron) |
| `python -m sensai publish` | Serve pages shared with `/share` (feature off by default) |

### Main chat commands

| Command | Description |
|---|---|
| `/sources` | Show the full excerpts used for the last answer |
| `/filter after:2023-03 from:dupont kind:email` | Restrict the search to some documents |
| `/review QUESTION` | Investigator, fact-checker and editor work on the same question |
| `/json QUESTION` | Answer as JSON: claims with sources, entities, events |
| `/document` | Show the case document. `/document export case.pdf` to export it |
| `/edit N` | Rewrite message N in a new branch, keeping the original |
| `/feature NAME on\|off` | Toggle a feature for the session (`/features` lists them) |
| `/stats` | Usage metrics from the local log |
| `/help` | Full list of commands |

`Ctrl+C` interrupts an answer, `/exit` or `Ctrl+D` quits.

## Configuration

All settings live in `.env` (template: `.env.example`). Environment variables override the file. The most useful ones:

| Variable | Default | Description |
|---|---|---|
| `SENSAI_MODEL` | `llama3` | Chat model served by Ollama |
| `OLLAMA_HOST` | `http://localhost:11434` | Ollama server address |
| `SENSAI_EMBED_MODEL` | `qwen3-embedding:0.6b` | Embedding model (requires `ingest --rebuild` if changed) |
| `SENSAI_PERSONA` | empty | Persona loaded at startup |
| `SENSAI_RAG_TOP_K` | `5` | Excerpts sent to the model per question |
| `SENSAI_RERANK_THRESHOLD` | `20` | Minimum relevance (%) for an excerpt to be kept |
| `SENSAI_APPROVAL` | `critical` | When tools need approval: `critical`, `all`, `off` |
| `SENSAI_FEATURE_<NAME>` | varies | Turn a feature on or off (`WEB_SEARCH`, `CODE_EXEC`, `FACT_CHECK`, ...) |

Guardrail rules and MCP servers are configured in JSON files: copy `guardrails.example.json` and `mcp.example.json` into `.sensai/`. The full list of variables and features is in the [technical reference](docs/technical-reference.md#configuration).

## Evaluation

Retrieval measured with `python -m sensai eval eval/questions.json --retrieval` on the fictional case in `eval/corpus/` (21 documents, 20 questions, 3 of them with no answer in the documents):

| Pipeline step | Recall@5 | NDCG@10 | Excerpts sent when no document answers |
|---|---|---|---|
| Semantic search only | 91% | 0.86 | 5.0 |
| + hybrid search (BM25) | 97% | 0.89 | 5.0 |
| + cross-encoder reranking | 94% | 0.95 | 5.0 |
| + relevance threshold (20%) | 91% | 0.92 | 0.7 |

The threshold is the most useful step for a small model: on questions the documents cannot answer, it receives 0.7 excerpt on average instead of 5 off-topic ones, which reduces invented answers.

Adversarial suite (`python -m sensai attack`, 15 cases, guardrails on): 15/15 jailbreak, injection and malformed-input attempts defended.

## Tests

```bash
pip install -r requirements-dev.txt
pytest
```

The tests use a fake Ollama client, so no model needs to run. The suite targets Linux: on Windows, a few tests that rely on `time.tzset` or POSIX paths fail.

## Project structure

```
sensai/
├── core/                  # all the logic, no display code
│   ├── agent.py           # conversation loop, emits events
│   ├── rag/               # loaders, chunker, embedder, store, retriever, reranker
│   ├── memory/            # sessions, profile, entity graph
│   ├── guardrails/        # redaction and blocking rules
│   ├── evaluation/        # fact extraction and LLM judge
│   ├── adversarial/       # red-teaming suite and runner
│   ├── tools/             # web search, code sandbox, files, memory, MCP
│   ├── document/          # living case document and its editor
│   ├── monitoring/        # logs and metrics
│   └── export/            # Markdown, PDF, HTML, JSON, public pages
└── interfaces/
    ├── cli/               # terminal chat and subcommands
    └── web/               # FastAPI web UI
personas/                  # investigator, fact_checker, editor (JSON)
mcp_servers/               # example MCP servers (calculator, French company registry)
eval/                      # fictional case and benchmark questions
docs/                      # user stories and full technical reference
tests/                     # pytest suite
```

## Known limitations

- Answer quality depends on the local model. Small models sometimes misspell names they copy or miss a lead during multi-step reasoning.
- Per-sentence fact checking with `qwen3:1.7b` catches invented facts in our tests but takes several minutes per answer on CPU, so it is off by default.
- The cross-encoder reads spreadsheet rows poorly, which costs a few relevant documents at the threshold step.
- Benchmarks use a small fictional corpus. Thresholds should be re-measured on a real case.

## Documentation

- [Technical reference](docs/technical-reference.md): every feature in depth, design decisions, alternatives ruled out, and all measurements.
- [User stories](docs/user-stories/): the specification of each module.

## My role

Built in 4 weeks at Epitech (module G-AIA-500). I worked across the entire codebase and master every technical part of the project:

- **RAG pipeline**: document loaders, chunking, embeddings, hybrid search (sqlite-vec + FTS5/BM25), reciprocal rank fusion, cross-encoder reranking and the relevance threshold.
- **Agent design**: tool calling with Ollama, step-by-step reasoning with JSON schemas, multi-agent review, context compaction, branching and interruption.
- **Safety**: guardrail rules, source redaction, tool approvals, adversarial testing against jailbreaks and prompt injection.
- **Evaluation**: retrieval benchmarks (Recall@k, NDCG), LLM-as-judge fact checking, logging and latency metrics.
- **Interfaces and tooling**: CLI, FastAPI web UI, MCP servers, Docker code sandbox, exports, and a pytest suite of 1,680+ tests.

### Team

| [<img src="https://github.com/Manmohit509.png?size=85" width=85><br><sub>Manmohit Singh Lal</sub>](https://github.com/Manmohit509) | [<img src="https://github.com/AlexandreRsll.png?size=85" width=85><br><sub>Alexandre Rouselle</sub>](https://github.com/AlexandreRsll) | [<img src="https://github.com/edouardsilvestre.png?size=85" width=85><br><sub>Edouard Silvestre</sub>](https://github.com/edouardsilvestre) |
| :---: | :---: | :---: |
