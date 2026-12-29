<div align="center">

# IIC Compliance Bot (shelved)

**A RAG chat assistant that answered questions about the IIC-SIT club's SOPs, rules and workflows.**

[![Status: Shelved](https://img.shields.io/badge/status-shelved%20Dec%202026-lightgrey.svg)](#status)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

</div>

> **Status: shelved in December 2026.** The hosted demo is switched off and this repository is archived (read-only). It stays here as a record of the project. Nothing is deployed anywhere.

## What it was

IIC-Bot was a chat assistant for members of the Institution's Innovation Council at SIT Lonavala. A student or faculty member typed a question ("what does the hiring SOP say about interviews?") and the bot answered from the club's own documents: 23 SOPs and rule books, such as the constitution, the penalty schedule and each team's SOP.

It used retrieval-augmented generation (RAG): the SOP PDFs were split into chunks, embedded and stored in a vector index, and each question pulled the closest chunks into the prompt so the answer stayed grounded in the documents.

## How it worked

```mermaid
flowchart TD
    U[Student / faculty] --> FE[Next.js chat UI]
    FE -->|POST /chat, /chat/stream| BE[Express API]
    BE --> RD[(Redis cache, optional)]
    BE --> DB[(MongoDB: users, chat history, ratings)]
    BE --> PC[(Pinecone vector index)]
    BE --> LLM[Groq: llama-3.1-8b-instant via LangChain]
    ING[ingest.js] -->|SOP PDFs to BGE embeddings| PC
```

| Layer | Technology |
|---|---|
| Frontend | Next.js, TypeScript, Tailwind CSS |
| Backend | Node.js, Express 5, rate limiting, JWT auth, Winston logs |
| Retrieval | LangChain, Pinecone, Hugging Face `BAAI/bge-base-en-v1.5` embeddings |
| Model | Groq `llama-3.1-8b-instant` |
| Storage | MongoDB (Mongoose), Redis cache (optional) |

Features: streaming answers, answer ratings, chat history for signed-in users, an admin view of usage analytics, and a cache-clear endpoint.

## Where it ran (now off)

| Part | Host | State |
|---|---|---|
| Chat UI | Vercel (free) | Project paused, Dec 2026 |
| API | Render (free web service) | Being suspended, Dec 2026 |
| Vectors, model, data | Pinecone, Groq, MongoDB Atlas, Hugging Face (free tiers) | Not in use; keys to be revoked |

## Source code

The source lives in the private companion repository `harsh-pandhe/IIC-Bot-core`, which has full instructions to run it locally. It is archived too. If you'd like to read it, contact me below.

## Status

- Last working version: December 2026.
- No further work planned. The repository is archived on GitHub.
- See [CHANGELOG.md](CHANGELOG.md) for the history.

## Contact

- **Author:** Harsh Pandhe
- **Portfolio:** https://harshpandhe.com
- **GitHub:** [@harsh-pandhe](https://github.com/harsh-pandhe)
- **Email:** harshpandhehome@gmail.com
