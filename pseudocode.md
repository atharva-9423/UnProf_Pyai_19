# RAG Workflow — Pseudocode

This describes the complete Retrieval-Augmented Generation pipeline in two
phases: an **Indexing Phase** (done once, or whenever documents change)
and a **Query Phase** (done every time a user asks a question).

---

## Phase 1 — Indexing (offline, done once)

```
FUNCTION build_knowledge_base(document_paths):

    all_chunks = []

    // ---- 1. Data Ingestion ----
    FOR EACH path IN document_paths:
        raw_text = extract_text(path)          // e.g. read PDF pages
        cleaned_text = clean_text(raw_text)      // fix whitespace, line-wraps, etc.

        // ---- 2. Text Chunking ----
        sentences = split_into_sentences(cleaned_text)
        chunks = []
        current_chunk = ""

        FOR EACH sentence IN sentences:
            IF length(current_chunk) + length(sentence) > CHUNK_SIZE:
                chunks.append(current_chunk)
                current_chunk = overlap_tail(current_chunk) + sentence
            ELSE:
                current_chunk = current_chunk + " " + sentence

        chunks.append(current_chunk)             // last leftover chunk

        FOR EACH chunk IN chunks:
            all_chunks.append({ source: path, text: chunk })

    // ---- 3. Embedding Generation ----
    embeddings = []
    FOR EACH record IN all_chunks:
        vector = embedding_model.encode(record.text)   // e.g. sentence-transformers
        embeddings.append(normalize(vector))            // L2-normalize for cosine similarity

    // ---- 4. Vector Storage (FAISS) ----
    faiss_index = FAISS.create_index(dimension = embeddings[0].length)
    faiss_index.add(embeddings)

    RETURN faiss_index, all_chunks   // keep chunk text alongside the index

END FUNCTION
```

---

## Phase 2 — Query (runtime, per user question)

```
FUNCTION answer_query(user_query, faiss_index, all_chunks, top_k = 5):

    // ---- 5. Retrieval ----
    query_vector = embedding_model.encode(user_query)
    query_vector = normalize(query_vector)

    top_indices, similarity_scores = faiss_index.search(query_vector, top_k)

    retrieved_chunks = []
    FOR EACH idx IN top_indices:
        retrieved_chunks.append(all_chunks[idx].text)

    // ---- 6. Prompt Augmentation ----
    context_block = join(retrieved_chunks, separator = "\n\n")

    augmented_prompt = """
        Answer the question using ONLY the context below.
        If the answer isn't in the context, say you don't know.

        Context:
        {context_block}

        Question: {user_query}
    """

    // ---- 7. LLM Response Generation ----
    response = llm.generate(
        system_prompt = "You are a helpful assistant that answers from provided context.",
        user_prompt = augmented_prompt,
        temperature = 0.2          // lower temperature for grounded, factual answers
    )

    RETURN response

END FUNCTION
```

---

## Putting it together

```
// Run once, or whenever the document set changes:
faiss_index, all_chunks = build_knowledge_base(["manual.pdf", "notes.pdf"])

// Run every time a user asks something:
answer = answer_query("How do I reset my device?", faiss_index, all_chunks)
PRINT answer
```

The key idea: **indexing is expensive and done rarely; querying is cheap
and done constantly.** Separating these two phases is what makes RAG
practical for real applications — you don't re-embed your entire
knowledge base every time someone asks a question.
