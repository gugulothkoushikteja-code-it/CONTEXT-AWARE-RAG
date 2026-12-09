# Context-Aware RAG and Semantic Retrieval Engine

A locally hosted Retrieval-Augmented Generation pipeline. Documents are split into chunks, embedded with an Ollama embedding model and stored in ChromaDB. A question retrieves the most similar chunks, weak matches are filtered out by a relevance threshold, and a local LLM answers using only the retrieved context, with sources returned alongside the answer.

## Architecture

![Architecture](docs/architecture.png)

Measures that keep answers grounded:

- A relevance threshold (`SCORE_THRESHOLD`) discards weak chunks before they reach the model.
- If no chunk passes the threshold, the pipeline answers "I don't know based on the provided documents." without calling the LLM.
- The prompt tells the model to use only the supplied context, and the LLM runs at temperature 0.
- Every answer returns the source file, page and relevance score of the chunks used.

## Web interface

The screenshots below are the real `static/index.html` rendered in a browser. The API responses in them are sample data, so answers and scores will differ for your documents and model.

**Answer with sources.** Each retrieved chunk is listed with its relevance score, and the timings are shown under the answer.

![Answer screen](docs/ui-1-answer.png)

**Question outside the documents.** Nothing passes the threshold, so the engine declines to answer.

![No answer screen](docs/ui-2-no-answer.png)

## Project structure

```
context-aware-rag/
├── rag_engine/
│   ├── ingest.py           load, chunk, embed, store
│   ├── pipeline.py         retrieval, threshold filter, answer generation
│   ├── api.py              FastAPI service and UI route
│   ├── benchmark.py        chunk size and top-k sweep
│   └── config.py           environment settings
├── static/index.html       browser UI
├── ask.py                  one-off question from the terminal
├── data/                   put your documents here
├── requirements.txt
└── .env.example
```

## Requirements

- Python 3.10 or newer
- [Ollama](https://ollama.com) running locally

## Setup

```bash
git clone https://github.com/gugulothkoushikteja-code-it/context-aware-rag.git
cd context-aware-rag

ollama pull llama3.1:8b
ollama pull nomic-embed-text

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env             # Windows: copy .env.example .env
```

## Usage

**1. Add documents.** Copy `.pdf`, `.txt` or `.md` files into `data/`. Only the text of PDFs is read.

**2. Build the index.**

```bash
python -m rag_engine.ingest --reset
```

`--reset` deletes the existing index first. Without it, re-running ingestion adds the same chunks again, so use `--reset` whenever the documents or chunk settings change. Optional flags: `--chunk-size`, `--overlap`, `--data-dir`.

**3. Ask questions.**

```bash
python ask.py "What does the document say about X?"
```

or start the web interface and API:

```bash
uvicorn rag_engine.api:app --reload
```

Open http://localhost:8000 for the UI. The same service accepts API calls:

```bash
curl -X POST http://localhost:8000/query \
  -H "Content-Type: application/json" \
  -d '{"question": "What does the document say about X?", "top_k": 4}'
```

Response:

```json
{
  "answer": "...",
  "sources": [{"source": "data/handbook.pdf", "page": 12, "score": 0.812}],
  "latency": {"retrieval_s": 0.084, "generation_s": 3.912}
}
```

`GET /health` returns `{"status": "ok"}`.

## Configuration

Set these in `.env`.

| Variable | Default | Meaning |
|---|---|---|
| `LLM_MODEL` | `llama3.1:8b` | Ollama model used for answers |
| `EMBED_MODEL` | `nomic-embed-text` | Ollama model used for embeddings |
| `OLLAMA_BASE_URL` | `http://localhost:11434` | Ollama server address |
| `CHUNK_SIZE` | `800` | Characters per chunk |
| `CHUNK_OVERLAP` | `120` | Characters shared between neighbouring chunks |
| `TOP_K` | `4` | Chunks retrieved per question |
| `SCORE_THRESHOLD` | `0.30` | Minimum cosine relevance score (0 to 1) a chunk needs |
| `CHROMA_DIR` | `chroma_db` | Where the index is stored |
| `DATA_DIR` | `data` | Where documents are read from |

## Experiments

```bash
python -m rag_engine.benchmark --questions questions.txt
```

`questions.txt` holds one question per line. The script rebuilds an index for every chunk size in `--chunk-sizes` (default 400, 800, 1200), runs your questions at every value in `--top-ks` (default 2, 4, 6), and writes `benchmark_results.csv` with:

| Column | Meaning |
|---|---|
| `chunk_size`, `top_k`, `chunks` | The settings used and the number of chunks created |
| `avg_retrieval_s` | Mean time to retrieve chunks |
| `avg_generation_s` | Mean time for the LLM to answer |
| `rss_mb` | Memory used by the Python process |

`rss_mb` measures the Python process only. Memory used by the Ollama server is not included. To compare quantised models, change `LLM_MODEL` to different tags (for example a `q4` and a `q8` variant) and run the benchmark once per tag. The benchmark measures speed and memory, not answer quality or hallucination rate.

## Limitations

- Text only: images inside PDFs are ignored, and scanned PDFs without a text layer produce no chunks.
- The embedding model is fixed by `EMBED_MODEL`; changing it requires re-ingesting with `--reset`.
- There is no reranking, and no conversation memory between questions.
- The API has no authentication and is intended for local use.

## Tech stack

Python, LangChain, ChromaDB, Ollama, FastAPI, pypdf
