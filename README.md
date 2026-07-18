<div align="center">

# 🏗️ RAG Architecture Documentation

**A complete explanation of the Retrieval-Augmented Generation pipeline — diagram, pseudocode, and stage-by-stage documentation.**

![Status](https://img.shields.io/badge/status-complete-22c55e?style=flat-square)
![Phase](https://img.shields.io/badge/Phase%203-LLM%20%26%20RAG%20Core%20Day%2019-3b82f6?style=flat-square)

</div>

---

## 📖 What's in this folder

This is a documentation-only task — there's no application to run here.
The goal is to clearly explain how RAG works before building RAG-powered
applications in the days ahead.

| File | What it covers |
|---|---|
| [`diagram/rag_pipeline.png`](diagram/rag_pipeline.png) | Visual pipeline diagram — indexing phase and query phase |
| [`diagram/rag_pipeline.pdf`](diagram/rag_pipeline.pdf) | Same diagram, PDF format |
| [`pseudocode.md`](pseudocode.md) | Full algorithmic pseudocode for both phases of the RAG workflow |
| [`documentation.md`](documentation.md) | Stage-by-stage explanation of *why* each part of the pipeline exists |

---

## 🧭 The RAG Pipeline at a Glance

```
INDEXING PHASE (done once)
  Data Ingestion → Text Chunking → Embedding Generation → FAISS Vector Storage

QUERY PHASE (done per question)
  User Query → Embed Query → Retriever (FAISS search) → Top-K Chunks
    → Augmented Prompt → LLM Response Generation → Final Answer
```

See `diagram/rag_pipeline.png` for the full visual version of this flow.

---

## 🔑 Core Concepts

- **RAG (Retrieval-Augmented Generation)** — an architecture that retrieves relevant external context before an LLM generates a response, rather than relying solely on the model's frozen training knowledge.
- **Retriever** — the component that, given a query, finds the most relevant stored chunks by comparing vector embeddings.
- **Vector Database (FAISS)** — stores embeddings and performs fast similarity search over potentially millions of vectors.
- **LLM Response Generation** — the final step where the LLM writes a natural-language answer grounded in the retrieved context, rather than from memory alone.

Full explanations of each stage — data ingestion, chunking, embeddings, vector storage, retrieval, and generation — are in [`documentation.md`](documentation.md).

---

## 💡 Why This Matters

This architecture is the foundation for every RAG-powered application built in the phases ahead — PDF search tools, document Q&A bots, customer support assistants, and production-grade AI systems that need to answer from custom knowledge rather than general training data alone. Understanding *why* each stage exists (not just what it does) makes it much easier to debug and improve a real RAG pipeline later.

---

<div align="center">

Built during **Phase 3 – LLM & RAG Core**, Day 19: *RAG Architecture*

</div>
