# AI Research Assistant: Checklist & To-Dos

| Backend | Frontend |
| :--- | :--- |
| `Kotlin` `Spring Boot 4` `Spring AI 2` `PostgreSQL + pgvector` `OpenAI` `Backblaze B2` `Docker` | `React` `rspack` `TypeScript` |


## Decisions to make first

- [ ] Token storage: httpOnly cookie, in-memory, or localStorage (recommended: httpOnly cookie)
- [x] Styling: Tailwind CSS
- [ ] Ingestion status: polling (simpler) or Server-Sent Events (live updates)
- [ ] Chat history limit: how many past messages go into the token budget
- [ ] Refusal threshold: the minimum similarity score that counts as "evidence"
- [ ] Max PDF size and page count

---

## Phase 0: Repository, Setup and Pipeline

### Repository
- [x] Create the GitHub repository `Answering-Books` (private until the first release)
- [x] Use a monorepo layout: `backend/` (Kotlin), `frontend/` (React), `docs/`, and `docker-compose.yml` at the root
- [x] Add `.gitignore` for Gradle, Node, IDE files, build output, and `.env` files
- [ ] Add `.env.example` with placeholder values for every required variable
- [ ] Add `.editorconfig` for consistent indentation and line endings
- [x] Add a pull request template and issue templates

### Branches and Review
- [x] Protect `main`: require pull requests, and passing CI before merge
- [x] Block force pushes and branch deletion on `main`
- [ ] Set the branch naming pattern (`feature/…`, `fix/…`, `chore/…`)
- [ ] Enable "delete branch after merge"

### Code Quality Tools
- [ ] Backend: configure ktlint or detekt, and run them in the build
- [ ] Frontend: configure TypeScript in strict mode, ESLint, and Prettier
- [ ] Add pre-commit hooks (for example, lefthook or husky) that run formatting and lint on changed files
- [ ] Add npm and Gradle scripts that run the same checks locally as CI

### Secrets and Security
- [ ] Confirm no secrets are committed, and add a secret-scanning check (GitHub secret scanning or gitleaks)
- [ ] Store the OpenAI key, Backblaze keys, and JWT secret in GitHub Actions secrets, not in the repo
- [ ] Enable Dependabot or Renovate for Gradle, npm, Docker, and GitHub Actions updates
- [ ] Enable CodeQL analysis for Kotlin and JavaScript/TypeScript
- [ ] Run dependency audits in CI (`npm audit` and a Gradle dependency check)

### Continuous Integration (GitHub Actions)
- [ ] Backend job: set up JDK 21, run `./gradlew build` with tests, and cache Gradle
- [ ] Backend tests: start a pgvector service container for integration tests
- [ ] Frontend job: install with the lockfile, then run typecheck, lint, tests, and the Rspack production build, and cache npm
- [ ] Docker job: build the backend and frontend images to confirm they build
- [ ] Run CI on every pull request and on every push to `main`
- [ ] Add CI status badges to the project README

### Delivery Pipeline
- [ ] On merge to `main`, build and push Docker images to GitHub Container Registry, tagged with the commit SHA
- [ ] Create GitHub environments: `development`, `staging`, and `production`, each with its own secrets
- [ ] Require manual approval for the `production` environment
- [ ] Add a deploy job placeholder, to be filled in when the hosting target is chosen

### Backend Setup
- [ ] Create a Spring Boot 4 project in Kotlin (Gradle)
- [ ] Add Spring AI 2, PDFBox, JTokkit, and Bucket4j dependencies
- [ ] Set up Docker Compose with PostgreSQL + pgvector
- [ ] Enable the pgvector extension and add an HNSW index with cosine distance
- [ ] Configure environment variables for OpenAI, Backblaze, and JWT secrets (no secrets in code)
- [ ] Create the Backblaze B2 bucket and configure the S3 client
- [ ] Add a health endpoint and confirm the app starts in Docker

### Frontend Setup
- [ ] Create the React + TypeScript project with Rspack
- [ ] Install Tailwind CSS, React Router, TanStack Query, react-markdown, and remark-gfm
- [ ] Configure Tailwind through PostCSS and Rspack's CSS rules
- [ ] Set the Rspack dev server to port 3000
- [ ] Set up the API client with the base URL from `API_BASE_URL`
- [ ] Configure CORS on the backend for `localhost:3000`

### Verification
- [ ] Push a "hello world" commit to confirm CI runs end to end
- [ ] Confirm a failing test blocks the merge
- [ ] Confirm the `main` branch protection rules work as expected
- [ ] Document the pipeline stages in the project README

---

## Phase 1: Security and tenancy (backend)

- [ ] Spring Security with JWT register and login
- [ ] Password hashing with BCrypt
- [ ] Rate limiting with Bucket4j, returning `429` and `Retry-After`
- [ ] Workspaces owned by a user, with every query filtered by owner
- [ ] Tests proving user A cannot read or search user B's workspace or documents

## Phase 2: Documents and storage (backend)

- [ ] Generate presigned upload URLs with size and type limits
- [ ] Generate presigned download URLs for viewing a PDF at a page
- [ ] Complete endpoint that marks the upload and queues ingestion
- [ ] Document status model: `UPLOADED`, `EXTRACTING`, `EMBEDDING`, `READY`, `FAILED`
- [ ] Documents list endpoint that includes status and failure reason

## Phase 3: Ingestion pipeline (backend)

- [ ] Run ingestion asynchronously so uploads return right away
- [ ] Extract text page by page with Apache PDFBox, keeping the page number
- [ ] Handle scanned or empty pages and corrupt files, and mark them `FAILED` with a reason
- [ ] Count tokens with JTokkit
- [ ] Chunk with Spring AI `TokenTextSplitter`, saving the page number, document ID, and workspace ID with each chunk
- [ ] Create embeddings with `text-embedding-3-small` in batches
- [ ] Store vectors in pgvector through Spring AI's VectorStore
- [ ] Retry failed embedding calls with backoff

## Phase 4: Search and grounded answers (backend)

- [ ] Semantic search filtered to one workspace (and the user's ownership)
- [ ] Refusal guard: if no chunk meets the threshold, return `refused: true` without calling the model
- [ ] Assemble context within a token budget, ranking chunks by score
- [ ] Add chat history within the budget, trimming the oldest messages first
- [ ] Prompt that forbids answers outside the given sources and requires `[n]` citations
- [ ] Use `GPT-4o-mini` through Spring AI `ChatClient`
- [ ] Map `[n]` markers back to citations with document name, page, and excerpt
- [ ] Chats and messages endpoints with ownership checks

## Phase 5: Auth screens (React)

- [ ] Register and login forms with validation and error messages
- [ ] Store the session according to the decision above
- [ ] Protected routes that redirect to login
- [ ] Global handling for `401` responses

## Phase 6: Workspaces (React)

- [ ] Workspace list with empty state
- [ ] Create workspace form
- [ ] Delete workspace with a confirmation step
- [ ] Workspace page with a documents panel and a chats panel

## Phase 7: Documents (React)

- [ ] File picker and drag-and-drop, limited to PDFs
- [ ] Client-side size check that matches the backend limit
- [ ] Upload with progress to the presigned URL
- [ ] Call the complete endpoint after upload
- [ ] Poll status with badges for each state, stopping at `READY` or `FAILED`
- [ ] Show the failure reason on `FAILED` documents

## Phase 8: Chat (React)

- [ ] Chat list and new chat creation
- [ ] Message thread with auto-scroll
- [ ] Question input that sends on Enter and disables while pending
- [ ] Loading indicator for pending answers
- [ ] Render answers as Markdown without raw HTML
- [ ] Turn `[n]` markers into clickable citation chips with document and page
- [ ] Refusal card for `refused: true`, with no answer text shown

## Phase 9: Sources (React)

- [ ] Source panel showing the excerpt, document name, and page
- [ ] "Open page N" link that opens the PDF at that page using a fresh presigned URL
- [ ] Close and keyboard navigation for the panel

## Phase 10: Errors, polish, and accessibility (React)

- [ ] `429` message with a countdown from `Retry-After`
- [ ] Clear messages for `413` and `415` on upload
- [ ] Retry button for network failures
- [ ] Empty states for workspaces, documents, and chats
- [ ] Responsive layout for mobile
- [ ] Keyboard navigation and focus styles
- [ ] Accessible labels on buttons, inputs, and citation chips

## Phase 11: Testing and delivery

- [ ] Backend unit tests for chunking, the refusal guard, and token budgeting
- [ ] Backend integration tests with a pgvector Testcontainer
- [ ] Tenant isolation tests (user A cannot access user B's data)
- [ ] Frontend tests for the upload flow and the refusal state
- [ ] Dockerize the backend and the frontend
- [ ] Update both READMEs with run instructions and screenshots
