# Answering-Books

Answering Book | Where every answer is drawn solely from the user's own documents, with citations down to the page, and the app declines to answer rather than invent information.

---
<a href="https://ankurrai1.github.io/Answering-Books/" target="_blank" rel="noopener noreferrer">Todo: Progress checklist</a>
---

## Tools Used

**Backend**
- **Kotlin** for the application code
- **Spring Boot 4** for the REST API and application framework
- **Spring AI 2** for chat, embeddings, vector store, and text splitting
- **Spring Security** with **JWT** for authentication
- **Bucket4j** for rate limiting

**AI Models**
- **OpenAI GPT-4o-mini** for generating answers
- **OpenAI text-embedding-3-small** for turning text into vectors

**Data and Storage**
- **PostgreSQL** with the **pgvector** extension for storing and searching embeddings (HNSW index, cosine distance)
- **Backblaze B2** through its S3-compatible API for storing uploaded PDFs, using presigned URLs

**Document Processing**
- **Apache PDFBox** for extracting text page by page
- **JTokkit** for counting tokens
- **Spring AI TokenTextSplitter** for splitting text into chunks

**Frontend**
- **React** with **Vite** and **TypeScript**
- **React Router** for navigation
- **TanStack Query** for server state and status polling
- **react-markdown** with **remark-gfm** for rendering answers

**Infrastructure**
- **Docker** for running PostgreSQL and the application

---

## How It Works

### Document Ingestion

When a user uploads a PDF, it goes through five steps:

```mermaid
flowchart LR
    A[Upload PDF] --> B[Extract text<br/>page by page]
    B --> C[Split into<br/>token-sized chunks]
    C --> D[Create embeddings]
    D --> E[(Store vectors<br/>in pgvector)]
```

1. **Upload:** the file goes directly to Backblaze B2 using a presigned URL, so it never passes through the server.
2. **Extract:** PDFBox reads the text from each page and keeps the page number.
3. **Chunk:** the text is split into chunks by token count, and each chunk keeps its page number, document ID, and workspace ID.
4. **Embed:** each chunk is converted into a vector with OpenAI's embedding model.
5. **Store:** the vectors are saved in PostgreSQL with pgvector.

Ingestion runs in the background, so the upload returns right away. Each document shows its status as it moves through the pipeline, and a failed document shows the reason.

### Asking Questions

When a user asks a question in a chat:

```mermaid
flowchart LR
    A[Ask a question] --> B[Search the user's<br/>documents]
    B --> C{Enough evidence?}
    C -- No --> D[Decline to answer<br/>no model call]
    C -- Yes --> E[Build context<br/>within token budget]
    E --> F[Generate answer<br/>with citations]
```

1. **Ask:** the user sends a question in a chat.
2. **Search:** the question is embedded and compared against chunks from that workspace only.
3. **Check:** if no chunk meets the relevance threshold, the app declines to answer and the model is never called.
4. **Assemble:** the best chunks and recent chat history are fitted into the token budget.
5. **Answer:** GPT-4o-mini writes an answer using only those chunks, with numbered citations such as [1] and [2].

Each citation links to the document, the page number, and the excerpt it came from.

---

## Features

- **Accounts and login:** users register and log in with JWT-based authentication.
- **Workspaces:** each user creates workspaces to group related documents and chats.
- **PDF upload:** documents are stored in cloud storage and processed in the background.
- **Document status:** users see each document move from upload to ready, or see why it failed.
- **Chat with your documents:** ask questions and get answers based on the uploaded PDFs.
- **Page-level citations:** every answer points to the document and page it came from.
- **Honest refusals:** when the documents don't contain an answer, the app says so instead of guessing.
- **Chat history:** conversations continue across messages, with older messages trimmed to fit the token budget.
- **Private by design:** users only see their own workspaces, documents, and chats.
- **Rate limiting:** requests are limited per user, with a clear message when the limit is reached.
- **Source viewer:** open a cited page in the original PDF.
