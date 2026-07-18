# RAG Architecture — Documentation

## What is RAG?

Retrieval-Augmented Generation (RAG) is an architecture that combines two
things large language models are individually weak at doing well together:
**retrieving specific, up-to-date facts** and **generating fluent, coherent
language**. Instead of relying only on what an LLM learned during training
— which is frozen at a cutoff date and knows nothing about your private
documents — RAG retrieves relevant passages from an external knowledge
base *at query time* and hands them to the LLM as context before it
answers.

This is the difference between asking a person to answer from memory
alone, versus letting them open the exact right page of a reference book
first. The second approach is more accurate, more current, and lets you
verify where the answer came from.

---

## The RAG Workflow, End to End

RAG naturally splits into two phases that run at very different times:

- **Indexing phase** — done once (or whenever your documents change).
  Expensive, but infrequent.
- **Query phase** — done every single time a user asks something.
  Fast and cheap, because the expensive work already happened.

See `diagram/rag_pipeline.png` for the full visual pipeline, and
`pseudocode.md` for the algorithmic detail. This document explains *why*
each stage exists and *how* it connects to the next.

---

## Stage 1: Data Ingestion

**What happens:** raw source documents — PDFs, Word docs, web pages,
plain text — are loaded and their text is extracted and cleaned.

**Why it matters:** an LLM can't read a PDF file directly; it can only
read text. This stage is the bridge between "a document that exists in
the world" and "text a machine can process." Cleaning matters too — PDF
extraction often introduces artifacts like broken hyphenation across line
wraps or stray page numbers, and leaving those in degrades embedding
quality downstream.

---

## Stage 2: Text Chunking

**What happens:** the cleaned document text is split into smaller,
overlapping passages ("chunks") rather than being kept as one giant blob
or one embedding per entire document.

**Why it matters:** embeddings work best over focused, single-topic spans
of text. A whole 20-page document embedded as one vector produces a
blurry, averaged-out representation that doesn't clearly match any
specific question. Small chunks retrieve precisely — a query about one
paragraph's worth of content should match that paragraph, not compete
against noise from unrelated sections of the same document. The overlap
between consecutive chunks (a small trailing slice of one chunk carried
into the start of the next) prevents a concept that happens to fall near
a chunk boundary from being cut in half and losing meaning in both
directions.

---

## Stage 3: Embedding Generation

**What happens:** each chunk of text is passed through an embedding
model (e.g. `sentence-transformers`) that converts it into a dense
numerical vector — typically a few hundred dimensions — that captures its
*meaning*.

**Why it matters:** this is what makes semantic search possible at all.
Two chunks discussing the same idea in completely different words end up
close together in this vector space, while unrelated chunks end up far
apart. This is fundamentally different from keyword search, which only
matches exact words.

---

## Stage 4: Vector Storage (FAISS)

**What happens:** all the chunk embeddings are loaded into a FAISS
(Facebook AI Similarity Search) index — a data structure purpose-built
for storing large numbers of vectors and searching them quickly.

**Why it matters:** without an efficient index, finding the closest
vectors to a query would mean comparing it against every single stored
vector one by one — fine for 50 chunks, hopeless for 5 million. FAISS
solves this with data structures and search algorithms designed
specifically for high-dimensional similarity search, making retrieval
fast even at large scale. Vectors are typically L2-normalized first, so
that an inner-product search becomes mathematically equivalent to cosine
similarity.

---

## Stage 5: Retrieval

**What happens:** when a user asks a question, that question is embedded
using the *exact same* embedding model used during indexing, then FAISS
is searched for the `top_k` stored vectors most similar to the query
vector.

**Why it matters:** this is the "R" in RAG — it's the step that grounds
the LLM in real, specific information rather than letting it answer from
general training knowledge alone. It's critical that the same embedding
model is used for both documents and queries; embeddings from different
models aren't comparable to each other.

---

## Stage 6: LLM Response Generation

**What happens:** the retrieved chunks are inserted into a prompt
alongside the user's original question — typically with an instruction
like "answer using only the context below" — and this augmented prompt is
sent to the LLM, which generates the final natural-language answer.

**Why it matters:** this is where retrieval and generation actually meet.
The LLM's job shrinks from "know everything" to "read this specific
context carefully and answer accurately from it" — which is a much more
reliable task, and one where the model's fluency is used for what it's
best at: turning retrieved facts into a clear, well-written answer,
rather than for recalling facts from memory.

---

## How It All Works Together

1. Documents are ingested and cleaned **once**.
2. They're chunked and embedded **once**, and stored in FAISS.
3. A user asks a question — this triggers the query phase.
4. The question is embedded the same way the documents were.
5. FAISS instantly returns the most relevant chunks.
6. Those chunks + the question are combined into one prompt.
7. The LLM generates an answer grounded in that retrieved context.

The result behaves like a domain expert who has actually read your
documents, rather than a generalist guessing from training data — while
the heavy lifting (embedding a whole knowledge base) only ever happens
once, no matter how many questions get asked afterward.
