<div align="center">

# IIC Compliance Bot — RAG Assistant for Campus Governance

**A RAG chat assistant that answers questions about the IIC-SIT club's SOPs, rules and workflows, grounded in the club's own documents.**

[![Showcase](https://img.shields.io/badge/showcase-portfolio%20project-blue.svg)](#what-it-does)
[![Status](https://img.shields.io/badge/demo-offline%20since%20Dec%202026-lightgrey.svg)](#status)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

</div>

## What it does

IIC-Bot is a chat assistant for members of the Institution's Innovation Council at SIT Lonavala. A student or faculty member types a question ("what does the hiring SOP say about interviews?") and the bot answers from the club's own documents: 23 SOPs and rule books, such as the constitution, the penalty schedule and each team's SOP.

It uses retrieval-augmented generation (RAG): the SOP PDFs are split into chunks, embedded and stored in a vector index, and each question pulls the closest chunks into the prompt, so answers stay grounded in the documents instead of the model's guesses.

## How it works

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

## Highlights

- **Grounded answers:** every reply is built from the top-matching SOP chunks, not from the model's memory.
- **Streaming chat:** answers stream token by token over `/chat/stream`.
- **Accounts and history:** JWT sign-in, saved chat history, and answer ratings for feedback.
- **Admin view:** usage analytics, content the bot learned from conversations, and a cache-clear control.
- **Hardened API:** rate limits per route, input validation, an environment validator at start-up, structured logs, and a security scan in CI.

## Source code

This public repository is the showcase: overview, architecture and changelog. The source lives in the private companion repository `harsh-pandhe/IIC-Bot-core`, which has full instructions to run it locally. Recruiters and reviewers can ask for read access with the [access request template](.github/ISSUE_TEMPLATE/request_access.yml) or by email.

## Status

- Built and run in 2026 (chat UI on Vercel, API on Render). The hosted demo was switched off in December 2026 and there's no further development planned; the code and docs stay here as a showcase.
- See [CHANGELOG.md](CHANGELOG.md) for the history.

## Contact

- **Author:** Harsh Pandhe
- **Portfolio:** https://harshpandhe.com
- **GitHub:** [@harsh-pandhe](https://github.com/harsh-pandhe)
- **Email:** harshpandhehome@gmail.com
