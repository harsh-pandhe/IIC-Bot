<div align="center">

# IIC Compliance Officer Bot — RAG Assistant for Campus Governance

**Retrieval-Augmented Generation (RAG) AI assistant answering IIC SOPs, compliance rules, and workflows in real time.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Security Policy](https://img.shields.io/badge/Security-Policy-green.svg)](SECURITY.md)
[![Private Core](https://img.shields.io/badge/Source-Private%20Core-orange.svg)](.github/ISSUE_TEMPLATE/request_access.yml)

Live Demo: https://iic-bot.vercel.app

</div>

---

## Overview

This public repository serves as the **documentation, architecture showcase, changelog, and issue tracker** for **IIC-Bot**. To protect operational configurations, API keys, and proprietary core logic, the source code is maintained in the private companion repository `harsh-pandhe/IIC-Bot-core`.

## Key Capabilities

- **RAG Knowledge Base:** Semantic retrieval over official IIC SOPs and institutional guidelines
- **Ultra-Fast Inference:** Groq-hosted LLaMA 3.3 responses grounded in Pinecone embeddings
- **Redis Caching & Logging:** Low-latency repeated query caching and structured audit logs
- **Production CI:** Automated dependency and security workflow checks

## System Architecture

```mermaid
flowchart TD
    U[Faculty / Student] --> FE[Next.js Chat UI]
    FE --> BE[Express API + Env Validator]
    BE --> RD[(Redis Cache)]
    BE --> PC[(Pinecone Vector Index)]
    PC --> LLM[Groq LLaMA 3.3 via LangChain]
```

## Request / Data Flow

```mermaid
sequenceDiagram
    actor User
    participant UI as IIC-Bot Web
    participant API as Express RAG API
    participant PC as Pinecone
    participant LLM as Groq LLaMA 3.3
    User->>UI: Ask SOP Compliance Question
    UI->>API: POST /api/chat
    API->>PC: Similarity Search (Top-K)
    PC-->>API: Relevant SOP Chunks
    API->>LLM: Grounded Prompt + Context
    LLM-->>UI: Cited Compliance Answer
```

## Technology Stack

| Layer | Technology |
|---|---|
| **Frontend** | Next.js + TypeScript + Tailwind |
| **Backend** | Node.js + Express + Redis |
| **AI / RAG** | LangChain + Groq LLaMA 3.3 + Pinecone Vector DB |
| **Security** | GitHub Actions CI + Env Validator |

## Dual-Repo Security Model

```mermaid
flowchart LR
    PUB[Public Showcase: IIC-Bot] -->|Docs, Issues, Releases| EXT[Community / Recruiters]
    EXT -->|Access Request Issue| REV[Maintainer Review]
    REV -->|Approved| CORE[Private Core: IIC-Bot-core]
```

## Request Private Core Access

Recruiters, collaborators, and technical reviewers can request read access to `IIC-Bot-core`:
1. Open an issue using the **[Request Private Core Access](.github/ISSUE_TEMPLATE/request_access.yml)** template, or
2. Reach out directly via the contact channels below.

## Contact

- **Author:** Harsh Pandhe
- **Portfolio:** https://harshpandhe.com
- **GitHub:** [@harsh-pandhe](https://github.com/harsh-pandhe)
- **Email:** harshpandhehome@gmail.com
