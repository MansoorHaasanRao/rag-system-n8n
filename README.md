# RAG System (n8n)

A [n8n](https://n8n.io) Retrieval-Augmented Generation (RAG) pipeline: it ingests a document from Google Drive into a Pinecone vector store, then answers chat questions grounded in that document's content.

## What it does

### Ingestion (manual trigger)
1. **When clicking 'Execute workflow'** — manual trigger to (re)index the source document.
2. **Download file** — downloads a Google Drive document (`flower data.docx`).
3. **Default Data Loader** + **Embeddings OpenAI** — splits the document and generates embeddings for each chunk.
4. **Pinecone Vector Store** (insert mode) — stores the embedded chunks in a Pinecone index (`flowerupdatedata`, namespace `flowers`).

### Querying (chat trigger)
1. **When chat message received** — chat trigger for user questions.
2. **Question and Answer Chain** — a Retrieval QA chain that:
   - Uses **OpenAI Chat Model** (GPT-4o-mini) to generate answers.
   - Uses **Vector Store Retriever** → **Pinecone Vector Store1** (+ **Embeddings OpenAI1**) to fetch the most relevant document chunks for the question before answering.

## Architecture

```
Ingestion: Manual trigger → Download (Google Drive) → Embed → Pinecone (insert)

Query:     Chat message → QA Chain ── retrieves ──▶ Pinecone (search) → relevant chunks → GPT-4o-mini → answer
```

## Tech / Services used

| Component | Purpose |
|---|---|
| n8n | Workflow orchestration |
| Google Drive | Source document storage |
| OpenAI Embeddings + GPT-4o-mini | Chunk embedding + answer generation |
| Pinecone | Vector database for semantic search |

## Setup

1. Import `rag-system.json` into n8n.
2. Configure credentials:
   - **Google Drive OAuth2** — and update the `fileId` in **Download file** to point at your own document.
   - **OpenAI** — API key.
   - **Pinecone** — API key, and create an index matching the name used in the vector store nodes (or update it to your own).
3. Run the workflow once manually to ingest the document into Pinecone.
4. Activate the chat trigger and ask questions about the ingested document.
