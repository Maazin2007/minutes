# Minutes

**Enterprise AI Meeting Intelligence** — automatically extracts structured decisions and action items from raw meeting transcripts, so nothing agreed on in a meeting gets lost the moment the call ends.

Upload a transcript from Zoom, Teams, WebEx, or an in-person conference recording — Minutes doesn't care which tool the meeting happened in. It standardizes everything into a single, centrally-owned, structured record: who decided what, and who's on the hook to do it.

## Why This Exists

Native meeting-AI features (Zoom AI Companion, Teams Copilot) are walled gardens — they only work if your whole company standardizes on one platform, and most companies don't. If Teams handles internal meetings, Zoom handles client calls, and Meet handles vendor syncs, your action items are scattered across three ecosystems you don't control.

Minutes is platform-agnostic by design: it extracts the data *out* of whichever vendor's ecosystem it was born in, so your company owns a single, queryable record of what was decided and who's accountable — independent of which tool anyone happened to be using that day.

This is a personal/portfolio project, not a commercial claim to originality — tools like Fireflies.ai and Otter.ai solve a similar problem well. This project exists to demonstrate the underlying data pipeline, tenant isolation, and production infrastructure end-to-end.

## System Architecture

```
[ Next.js Client ] ──(1. Request Upload URL)──> [ Spring Boot API ]
        │                                               │
        │ (2. Direct Upload)                            │ (3. Check Cache)
        ▼                                               ▼
[ AWS S3 Bucket ]                               [ Redis Cache ]
                                                        │
                                                        │ (4. Cache Miss -> Call AI)
                                                        ▼
                                            [ AWS Bedrock (Spring AI) ]
```

1. Client requests a presigned S3 upload URL from the backend (no file bytes ever pass through Spring Boot).
2. Client uploads the transcript directly to S3.
3. On processing, the backend checks Redis for a cached result keyed by transcript hash.
4. On a cache miss, the backend fetches the transcript text from S3, sends it to AWS Bedrock via Spring AI, caches the structured result, and persists it to Postgres — scoped to the requesting user's tenant.

## Tech Stack

| Category | Technology |
|---|---|
| Frontend | Next.js (App Router), React, Tailwind CSS |
| Backend | Java 17, Spring Boot 3, Spring AI, Spring Security (JWT) |
| Cloud Services | AWS S3 (Presigned URLs), AWS Bedrock (Generative AI) |
| Data & Caching | PostgreSQL, Redis |
| DevOps | Docker, Docker Compose, GitHub Actions, AWS App Runner |
| Testing | JUnit 5, Mockito, React Testing Library, Testcontainers |
| Monitoring | Spring Boot Actuator, Micrometer, AWS CloudWatch |
| DB Migrations | Flyway |
| API Docs | springdoc-openapi (Swagger UI) |

## Key Features

- **Stateless Cloud Uploads** — AWS S3 presigned URLs let the frontend upload large `.vtt`/`.txt` files directly to cloud storage, eliminating backend memory bloat and thread blocking on large file transfers.
- **Tenant-Scoped Data Isolation** — every transcript, decision, and action item is scoped to the authenticated user's organization at the query level, so one company's meeting data is never reachable from another's session.
- **Generative AI Orchestration** — AWS Bedrock, via Spring AI, parses unstructured transcript text into strictly typed JSON (decisions, tasks, assignees) rather than a free-text summary.
- **Caching Layer** — Redis, keyed by transcript hash, avoids redundant LLM calls if the same transcript is ever reprocessed. (Note: for typical usage — each transcript is usually unique — the realistic cache hit rate is low; this exists primarily to demonstrate the caching pattern.)
- **Automated CI/CD** — GitHub Actions runs the full test suite on every push, builds multi-stage Docker images, and deploys to AWS App Runner on merge to `main`.

## API Reference

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/auth/register` | Registers a new user, returns a JWT. |
| `POST` | `/api/auth/login` | Authenticates a user, issues a stateless session JWT. |
| `POST` | `/api/transcripts/upload-url` | Generates a presigned S3 URL for direct client-side upload. |
| `POST` | `/api/transcripts/process` | Checks Redis for a cached result; on a miss, fetches the transcript from S3, calls Bedrock, caches and persists the result. |
| `GET` | `/api/transcripts/{id}` | Retrieves the structured decisions/action items for a previously processed meeting. |

## Local Development Setup

**1. Clone the repository**
```bash
git clone https://github.com/yourusername/minutes.git
cd minutes
```

**2. Configure environment variables**

Create a `.env` file in the `backend` directory:
```
AWS_ACCESS_KEY_ID=your_access_key
AWS_SECRET_ACCESS_KEY=your_secret_key
AWS_REGION=us-east-1
S3_BUCKET_NAME=your-transcript-bucket
REDIS_HOST=localhost
REDIS_PORT=6379
JWT_SECRET=your_secure_jwt_secret
```

**3. Spin up local infrastructure**
```bash
docker compose up -d
```
This starts Postgres and Redis locally alongside the backend service.

**4. Start the frontend**
```bash
cd frontend
npm install
npm run dev
```

## Testing

Testing is enforced for both business logic and cloud integrations — no test should make a real network call to AWS.

- **Backend (unit & integration):** `mvn test` — runs the JUnit 5 suite. Mockito mocks `S3Client` and `BedrockClient` so unit tests never touch real AWS resources. Testcontainers spins up a real Postgres instance for integration tests against the actual persistence layer.
- **Frontend (component):** `npm run test` — runs React Testing Library suites, verifying UI state during async API calls and data rendering.

## Deployment

GitHub Actions runs on every push to `main`:
1. Run backend (`mvn test`) and frontend (`npm run test`) suites — pipeline fails on any test failure.
2. Build multi-stage Docker images for backend and frontend.
3. Push images and deploy to AWS App Runner with zero-downtime rollout.

## Monitoring

Spring Boot Actuator is enabled to expose production-readiness endpoints without hand-rolling them:

- `/actuator/health` — liveness/readiness checks, including downstream health (Postgres, Redis connectivity).
- `/actuator/metrics` — request latency, JVM stats, and custom Micrometer counters (e.g. `bedrock.calls.total`, `cache.hit.ratio`, `transcript.processing.duration`).
- `/actuator/info` — build/version metadata, useful for confirming what's actually deployed after a CI/CD run.

Micrometer's CloudWatch registry ships these metrics to AWS CloudWatch, where a basic dashboard and alarm (e.g. on Bedrock call error rate or elevated p99 latency) provide visibility into the deployed app's health — not just "is it up," but "is it behaving."

## Database Migrations & API Docs

- **Flyway** manages schema changes as versioned SQL files (`V1__create_users_table.sql`, `V2__add_tenant_id.sql`, ...) that run automatically on startup, instead of relying on Hibernate's `ddl-auto`. This keeps schema history explicit and safe to apply in any environment.
- **springdoc-openapi** auto-generates a live Swagger UI (`/swagger-ui.html`) directly from the controller annotations, keeping API documentation in sync with the code with no manual upkeep.

## Roadmap / Notes

- [ ] CloudWatch dashboard and alarm thresholds
- [ ] Structured JSON logging (SLF4J/Logback) correlated with request IDs
- [ ] Architecture diagram and screenshots (this section)

## Design Choices

# WHY RELATIONAL DATABASE OVER NON-RELATIONAL DATABASE?

- Data has real, fixed relationships: an Organization has many Users and many Transcripts; a Transcript has many Decisions and many Action Items. This is inherently foreign-key/join shaped, not document shaped.
- Tenant isolation is a correctness guarantee, not a nice-to-have — "Company A can never see Company B's data" needs to be enforced by the database itself via `tenant_id` constraints, not just trusted to application code.
- Transactions matter here: writing a Transcript + its Decisions + its Action Items together needs to either fully succeed or fully roll back. A half-written meeting (transcript saved, action items missing) is a real bug a transaction prevents.
- Individual rows can be updated safely and independently (e.g. marking one action item "done") without read-modify-write races that a single JSON blob would have.
- Real queries are needed: "show all my open action items across every meeting" is a simple indexed `SELECT ... WHERE assignee = ? AND status = 'open'` in Postgres — clumsy or impossible to do efficiently in a document store without denormalizing.
- NoSQL earns its keep when data is naturally schema-less or write-scale needs horizontal sharding past what one relational instance can handle — neither applies at this project's scale.

# WHY USE AMAZON S3 BUCKETS?

- Databases are bad at storing large blobs. A transcript can be tens of thousands of words — storing that in a Postgres column bloats table size and slows backups/replication.
- S3 is purpose-built object storage: durable, cheap at scale, and completely decoupled from app server compute.
- Presigned URLs let the client upload directly to S3, bypassing the backend entirely — the backend just issues a short-lived signed permission slip instead of buffering file bytes in memory per upload (which would block threads under concurrent load).
- The raw transcript still needs to be recoverable (e.g. to verify what was actually said) — S3 stores the original file; Postgres only stores the small, structured, frequently-queried extraction results plus the `s3_key` pointing back to it.
- Storage (S3) and structured data (Postgres) each do the job they're actually built for, instead of forcing one store to do both.
