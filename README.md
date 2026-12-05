# PRSense AI

PRSense AI is a pull request review and repository intelligence platform. It combines a React frontend, a Java Spring Boot orchestration API, and a Python FastAPI/LangGraph analysis service backed by PostgreSQL and pgvector.

The implementation provides repository linking and indexing, GitHub webhook handling, pull request review execution, vector retrieval, learned repository conventions, review persistence, and GitHub review-comment posting.

## Live Deployments

The project deployment addresses are:

| Service | Deployment |
|---|---|
| Frontend (Vercel) | [https://prsense-ai.vercel.app/](https://prsense-ai.vercel.app/) |
| Spring Boot backend (Render) | [https://prsense-ai-1.onrender.com/](https://prsense-ai-1.onrender.com/) |
| FastAPI analysis service (Render) | [https://prsense-ai.onrender.com/](https://prsense-ai.onrender.com/) |
| Spring Boot Swagger | [https://prsense-ai-1.onrender.com/swagger-ui/index.html](https://prsense-ai-1.onrender.com/swagger-ui/index.html) |
| FastAPI OpenAPI documentation | [https://prsense-ai.onrender.com/docs](https://prsense-ai.onrender.com/docs) |

These are the configured project addresses; this README does not claim that their current availability has been independently checked.

The latest upstream deployment configuration and frontend API defaults instead reference the following Render service hosts:

- Spring Boot backend: [https://prsense-ai-88yl.onrender.com/](https://prsense-ai-88yl.onrender.com/)
- FastAPI analysis service: [https://prsense-ai-1-teia.onrender.com/](https://prsense-ai-1-teia.onrender.com/)
- Spring Boot Swagger: [https://prsense-ai-88yl.onrender.com/swagger-ui/index.html](https://prsense-ai-88yl.onrender.com/swagger-ui/index.html)
- FastAPI OpenAPI documentation: [https://prsense-ai-1-teia.onrender.com/docs](https://prsense-ai-1-teia.onrender.com/docs)

The original deployment links above are retained as requested; the newer hostnames reflect the deployment configuration currently present on the upstream branch. Neither list implies an independent uptime check.

## Architecture

```mermaid
graph TD
    GH[GitHub] -->|pull_request webhook| SB[Spring Boot orchestration service]
    UI[React frontend] --> SB
    SB -->|POST /api/review/run| FA[FastAPI analysis service]
    FA -->|GitHub API; local git fallback| GH
    FA -->|pgvector queries and writes| PG[(PostgreSQL + pgvector)]
    FA -->|review callback| SB
    SB -->|persist review and findings| PG
    SB -->|create review if GITHUB_TOKEN is set| GH
```

### Spring Boot orchestration service

The Java service in `prsense-backend/` owns the application entities, repositories, authentication, GitHub integration, and the webhook entry points. It:

- receives GitHub webhook events;
- persists repository and pull request records;
- creates review records;
- sends review requests to FastAPI;
- receives completed or failed review callbacks;
- persists findings and execution metadata;
- optionally posts a review to GitHub using `GITHUB_TOKEN`.

### FastAPI analysis service

The Python service in `prsense-ai-service/` exposes HTTP routes, indexes repository files, retrieves pgvector context, runs the LangGraph review workflow, and posts asynchronous status callbacks to Spring Boot.

## GitHub webhook workflow

GitHub sends pull request events to:

```text
POST /api/webhooks/github
```

The Spring endpoint reads `X-GitHub-Event` and the JSON payload. It currently handles:

- `opened` and `synchronize`: creates or updates a pull request record and starts an AI review;
- `reopened`: updates the local pull request status to `OPEN`;
- `closed` with `merged=true`: marks the pull request `MERGED` and starts the learner flow;
- `closed` without a merge: marks the pull request `CLOSED`.

For `opened` and `synchronize`, Spring creates a review with status `IN_PROGRESS`, then runs `AiIndexingClient.runReview(...)` asynchronously with `CompletableFuture.runAsync(...)`.

The exact REST forwarding implementation is:

```text
POST ${AI_SERVICE_URL}/api/review/run
```

Spring sends this JSON body:

```json
{
  "review_id": 123,
  "repo_full_name": "owner/repository",
  "pr_title": "Pull request title",
  "pr_diff": "",
  "organization_id": "organization-id",
  "commit_sha": "head-sha"
}
```

The webhook currently constructs `pr_diff` as an empty string. FastAPI accepts the review ID, queries PostgreSQL for the PR number and repository details, and fetches the diff from the GitHub API. If that request fails, it attempts a shallow local clone and git diff. If the clone succeeds but no diff is produced by its fallbacks, the code synthesizes a placeholder diff, so a review may proceed on placeholder content instead of the PR's changes. A clone-level error returns an empty diff.

FastAPI schedules `process_review_event` with Starlette/FastAPI `BackgroundTasks` and returns a success/message JSON response immediately (the route does not set an HTTP 202 status). Completed and failed results are sent to:

```text
POST /api/reviews/callback
```

### Webhook signature security

The webhook method declares an optional `X-Hub-Signature-256` header, but the implementation does not read or validate it. There is no HMAC/SHA-256 verification, webhook secret, timestamp check, or replay protection.

The webhook routes are permitted by Spring Security, so signature protection is not supplied by authentication or authorization. The repository should treat GitHub webhook payloads as unauthenticated input until signature validation is implemented.

## LangGraph review workflow

The implemented review graph is linear:

```mermaid
graph LR
    P[prepare_pr] --> E[execute_agents]
    E --> M[merge_findings]
    M --> S[synthesize_summary]
    S --> END
```

The active implementation in `prsense-ai-service/services/langgraph_service.py` registers these node names:

1. `prepare_pr`: initializes review state and retrieves repository RAG context plus engineering-memory context.
2. `execute_agents`: selects and executes the review agents.
3. `merge_findings`: deduplicates findings by `(agent, file_path, recommendation)`.
4. `synthesize_summary`: produces the review summary and severity/confidence values.

There is also a smaller graph implementation in `prsense-ai-service/graph/workflow.py`; the production review service uses `LangGraphService` and `TelemetryPRSenseAgent`.

### Agent execution model

Four base agents always run:

- Static Analysis Agent
- Security Agent
- Architecture Agent
- Style Agent

Up to eight additional agents can be scheduled based on keyword/path content in the diff:

- DevOps
- Database
- API
- Testing
- Performance
- Accessibility
- Documentation
- Compliance

The optional agents are selected from keywords in `execute_parallel_review(...)`. For example, test/spec/assert text schedules Testing, SQL/database/migration text schedules Database, and Docker/YAML text schedules DevOps.

The selected tasks are passed to `await asyncio.gather(*tasks)`. This executes scheduled agents concurrently, but not every one of the twelve agents runs for every pull request.

Static Analysis first calls the repository static-analysis engine and also prompts the LLM. Other agents use the configured LLM provider and repository context. Provider fallback and prompt routing are implemented in `services/llm_provider.py` and `services/prompt_registry.py`.

After agent tasks finish, the merge node removes exact duplicates. The summary node:

- returns a no-findings summary when no findings exist;
- asks the LLM for a concise summary when findings exist;
- derives overall severity from finding severity counts;
- averages normalized finding confidence values.

## pgvector retrieval and memory

PostgreSQL is configured through `DATABASE_URL` or individual `POSTGRES_*` variables. The Spring service uses JPA/Hibernate with `ddl-auto: update`; the FastAPI service creates the vector extension and vector tables at startup.

The pgvector tables include:

- `style_guidelines(guideline_text, source_file, embedding vector(1536), organization_id, commit_sha)`
- `memory_documents(title, content, content_type, repo_name, embedding vector(1536), organization_id, commit_sha, created_at)`
- `repository_summaries`

Embedding generation uses the configured LLM provider. The service normalizes every generated vector to exactly 1,536 dimensions by truncating or zero-padding. HNSW cosine indexes are created for:

- `style_guidelines_embedding_idx` on `style_guidelines.embedding`;
- `memory_documents_embedding_idx` on `memory_documents.embedding`.

Both index definitions use `vector_cosine_ops`. Startup logs a warning if index creation fails and continues initialization.

Memory-document retrieval uses pgvector cosine distance (`embedding <=> query_vector`), excludes chunks farther than `0.70` cosine distance, and orders results by cosine distance. Style-guideline retrieval orders with `<->`, pgvector's Euclidean-distance operator, and does not filter by repository name; it supports organization and commit filters. Therefore, the style query does not use cosine distance even though its declared HNSW index uses cosine operator classes.

Repository files are chunked and embedded for indexing. The merge of merged pull requests can learn coding preferences and store them as `learned_preference` memory documents.

## Repository and review model

The Spring JPA model includes repositories, pull requests, reviews, review findings, agent outputs, review timelines, repository snapshots, users, organizations, and subscription/billing-related entities.

The review callback persists:

- overall status and summary;
- confidence and severity;
- execution time;
- de-duplicated findings;
- line references;
- LLM agent outputs;
- per-step timelines, estimated token usage, and estimated cost.

After persistence, Spring may post a GitHub review. If `GITHUB_TOKEN` is absent, posting is simulated with logs and no GitHub API call is made.

## Frontend behavior

The React/Vite frontend displays repository, PR, review, agent, monitoring, and settings views. Some landing-page and visual-timeline values are simulations or demo presentation values. In particular, the landing-page hero increments token and cost counters with `Math.random()` and should not be interpreted as measured runtime usage or performance.

Dashboard and monitoring values may be backend-returned or estimated by the application; they should not be treated as independently measured performance or cost metrics without validating their data source.

## Local development

### Prerequisites

- JDK 17
- Python 3.11
- Node.js and npm
- PostgreSQL 15 or 16 with the `pgvector` extension
- Git

### PostgreSQL

The root Docker Compose configuration uses `pgvector/pgvector:pg15`; the backend's separate Compose file uses `pgvector/pgvector:pg16`. The FastAPI service attempts to execute:

```sql
CREATE EXTENSION IF NOT EXISTS vector;
```

For an external database, create the extension before starting the Python service.

### FastAPI

```bash
cd prsense-ai-service
python -m venv .venv
# Windows PowerShell
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

Health endpoint:

```text
GET http://localhost:8000/health
```

### Spring Boot

```bash
cd prsense-backend
mvn spring-boot:run
```

Maven must be installed; this repository does not include a Maven wrapper.

### React

```bash
cd prsense-frontend
npm install
npm run dev
```

### Docker Compose

The repository includes `docker-compose.production.yml` for PostgreSQL, Spring Boot, and FastAPI:

```bash
docker compose -f docker-compose.production.yml up --build
```

This configuration expects the relevant API keys to be supplied through environment variables.

## Environment variables

### Spring Boot

| Variable | Purpose |
|---|---|
| `SPRING_DATASOURCE_URL` | PostgreSQL JDBC URL, for example `jdbc:postgresql://localhost:5432/prsense_db` |
| `DATABASE_URL` | Spring datasource fallback; provide a JDBC URL here as well |
| `SPRING_DATASOURCE_USERNAME` / `DB_USER` | Database username |
| `SPRING_DATASOURCE_PASSWORD` / `DB_PASS` | Database password |
| `JWT_SECRET` | JWT signing secret |
| `AI_SERVICE_URL` | FastAPI base URL, default `http://localhost:8000` |
| `ALLOWED_ORIGINS` | Comma-separated CORS origins |
| `GITHUB_TOKEN` | GitHub API token for diff/comment operations |

### FastAPI

| Variable | Purpose |
|---|---|
| `LLM_PROVIDER` | `gemini`, `groq`, or `openai` |
| `GEMINI_API_KEY` | Gemini API credential |
| `GROQ_API_KEY` | Groq API credential |
| `OPENAI_API_KEY` | OpenAI API credential |
| `DATABASE_URL` or `SPRING_DATASOURCE_URL` | PostgreSQL connection URL |
| `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` | Individual PostgreSQL settings |
| `BACKEND_URL` / `BACKEND_CALLBACK_URL` | Spring callback base/address |
| `GITHUB_TOKEN` or `GITHUB_ACCESS_TOKEN` | GitHub diff retrieval and repository cloning |

For FastAPI, `DATABASE_URL` may be a PostgreSQL connection URI; the service also accepts `SPRING_DATASOURCE_URL` and strips a `jdbc:` prefix. Example templates are provided in:

- `.env.example`
- `prsense-ai-service/.env.example`
- `prsense-frontend/.env.example`

Additional configuration notes are in [`docs/configuration.md`](docs/configuration.md) and [`docs/engineering-notes.md`](docs/engineering-notes.md).

## Deployment configuration

The repository includes:

- Spring Boot `Dockerfile`;
- FastAPI `Dockerfile`;
- `docker-compose.production.yml`;
- a root `deploy.sh`;
- `render.yaml` entries for Render services.

`vercel.json` contains frontend hosting configuration. These files describe deployment configuration; they do not establish current uptime. The root Compose file uses development database credentials and should not be deployed unchanged.

## Testing status

No automated application test suite was found in the repository: no Java `@Test` test sources, pytest test functions, or frontend test/spec files are present.

The Python file `prsense-ai-service/temp_clones/test_db_conn.py` is a manual database connection probe, not an automated test suite. The Spring POM includes test dependencies, but `prsense-backend/src/test/` has no test sources.

No test pass or coverage claim is made.

## Known implementation gaps and limitations

- GitHub webhook signatures are declared but not cryptographically verified.
- The `/api/webhooks/github` route is public; unauthenticated callers can submit payload-shaped requests.
- The webhook forwards an empty `pr_diff`; FastAPI then attempts to retrieve it separately.
- Learner webhook forwarding sends an empty diff and no PR number, so the learner can fail unless a diff is available through another route.
- The callback endpoints are not authenticated or signed from FastAPI to Spring.
- If a local clone succeeds but no diff is generated, the diff fallback can supply placeholder content; a clone-level error returns an empty diff.
- Review execution is asynchronous and error handling depends on callback delivery.
- `GitHubService` either posts a real review or logs a simulated result; it does not fall back to a partial inline-comment implementation.
- Agent output quality depends on external LLM/API availability and provider credentials.
- The UI estimates or simulates some telemetry values. Landing-page token and cost counters change randomly and are not measured usage, savings, speed, or performance metrics.
- The repository uses direct HTTP orchestration; no durable job queue is implemented.
- Redis references remain in configuration, but the inspected RAG cache and task code no longer use Redis as an active cache or broker.
- No automated test suite exists for Java, Python, or frontend behavior.

## Technology

- React and Vite
- Spring Boot 3.3 / Java 17
- Spring Security and JPA/Hibernate
- FastAPI and Pydantic
- LangGraph
- PostgreSQL and pgvector
- HNSW and cosine similarity
- LLM providers: Gemini, Groq, and OpenAI

## License

This project is licensed under the MIT License. See `LICENSE`.
