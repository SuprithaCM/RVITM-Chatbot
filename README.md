# RVITM College Q&A: RAG with Gemini and ChromaDB

A Retrieval-Augmented Generation (RAG) pipeline that answers questions about [RV Institute of Technology and Management (RVITM)](https://rvitm.edu.in/) using content crawled from the college website.

![Python](https://img.shields.io/badge/Python-3-blue)
![LangChain](https://img.shields.io/badge/Framework-LangChain-green)
![Gemini](https://img.shields.io/badge/LLM-Google%20Gemini-orange)
![ChromaDB](https://img.shields.io/badge/Vector%20DB-ChromaDB-purple)

## Overview

A language model on its own may not know details about a specific institution. This project crawls the RVITM website, stores the content as vector embeddings, and retrieves relevant passages so Gemini can answer from them.

## Architecture

```mermaid
flowchart LR
    A[RVITM website] --> B[Web crawler]
    B --> C[Text splitter]
    C --> D[Gemini embeddings]
    D --> E[(ChromaDB)]
    Q[User question] --> R[Retriever]
    E --> R
    R --> P[Prompt + context]
    Q --> P
    P --> L[Gemini LLM]
    L --> O[Answer]
```

## Features

- **Breadth-first web crawler** restricted to the college domain, with URL normalization and de-duplication
- **Noise filtering** that skips media and document files, login and feed pages, and near-empty pages
- **Controlled crawling** with a 1-second delay, a 150-page cap and limits on query-string variants
- **Rate-limit handling** through batched embedding and exponential backoff
- **Persistent vector store** saved to `./chroma_db`
- **Concise answers**, with the model instructed to say when it doesn't know

## Tech Stack

| Component | Tool |
|---|---|
| LLM | `gemini-3.6-flash` |
| Embeddings | `gemini-embedding-001` |
| Vector database | ChromaDB |
| Web scraping | Requests, BeautifulSoup |
| Environment | Google Colab |

## Getting Started

### Prerequisites

- A Google account for Colab
- A Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey)

### Setup

1. Open `RAG_LLM.ipynb` in [Google Colab](https://colab.research.google.com/).
2. Open the **Secrets** panel (key icon), add a secret named `GeminiAPI` with your API key, and enable notebook access.
3. Run all cells in order.


## Usage

```python
rag_chain.invoke("Is computer science course available in rvitm?")
```

Sample output:

> Yes, RVITM offers a B.E. in Computer Science and Engineering (CSE). The programme is offered by the Department of Computer Science and Engineering and is affiliated with Visvesvaraya Technological University (VTU) and approved by AICTE.


## Limitations

- Answers come only from website text. PDFs and images are not processed.
- Answers do not cite source URLs.
- Re-running the indexing cell against an existing `./chroma_db` adds duplicate chunks. Delete the folder before re-indexing.


## Disclaimer

This is an educational project and is not affiliated with or endorsed by RVITM. Verify admissions, fees and other important details on the official website.
