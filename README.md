# CLUSTER

CLUSTER is a private, chat-first research feed for consulting teams. It turns shared links, charts, screenshots, and observations into a structured intelligence stream with two-bullet briefs, strategic pillars, secondary topics, country coverage, isolated discussions, a global coverage dashboard, and evidence-backed client research mandates.

The application is intentionally a simple single-server stack: React and nginx in front of an async FastAPI API and PostgreSQL 16. It remains fully usable without an Anthropic key by switching every post to deterministic offline enrichment.

## Start the application

1. Copy the environment template and choose a strong JWT secret:

   ```bash
   cp .env.example .env
   ```

2. Build and start all three services:

   ```bash
   docker compose up --build
   ```

3. In another terminal, load the realistic nine-post demo dataset:

   ```bash
   docker compose exec api python -m app.cli seed
   ```

Open [http://localhost:8080](http://localhost:8080).

The seeded admin account is `lucia.rossi@cluster.local` with password `ClusterAdmin!2026`. The seeded one-use registration code is `JOINCLSTR1`. Seed credentials are for local evaluation only and must be changed before deployment. Two member accounts are also included: `marco.bianchi@cluster.local` and `sofia.conti@cluster.local`, both using `ClusterMember!2026`.

## Environment variables

| Variable | Required | Purpose |
|---|---:|---|
| `DATABASE_URL` | Yes | Async SQLAlchemy PostgreSQL connection string. |
| `POSTGRES_DB` | Docker | Database created by the PostgreSQL container. |
| `POSTGRES_USER` | Docker | PostgreSQL application user. |
| `POSTGRES_PASSWORD` | Docker | PostgreSQL application password. |
| `JWT_SECRET` | Yes | Signing secret; use at least 32 random characters. |
| `ANTHROPIC_API_KEY` | No | Enables Claude enrichment. Missing or failed calls use the offline path. |
| `APP_ENV` | Yes | Set to `production` in production. |
| `COOKIE_SECURE` | Yes | Keep `false` for local HTTP; set `true` behind production HTTPS. |
| `UPLOAD_DIR` | Yes | Local image volume path; Docker uses `/data/uploads`. |
| `WEB_ORIGIN` | Yes | Allowed browser origin for credentialed requests. |

The API key is consumed only by the API container and is never part of the frontend build.

## Bootstrap an admin and invite users

For a clean database without demo data, create the first administrator interactively:

```bash
docker compose exec api python -m app.cli create-admin
```

Non-interactive deployment systems can pass `--email`, `--name`, and `--password`. The command prints the first single-use, 14-day invite code; once signed in, the administrator can create more from the account menu. Registration will reject missing, expired, used, or unknown codes.

## Enrichment behavior

Posting never waits for AI work. The API stores and broadcasts a pending card immediately, then enriches it in a background task and broadcasts the completed card to every open feed.

With `ANTHROPIC_API_KEY` configured, one Claude request returns the pillar, exactly two bullets, up to three seeded topic slugs, and substantive ISO-3 country coverage. Invalid output is corrected once. Missing credentials, request failures, or repeated validation errors activate the deterministic offline classifier, sentence summarizer, tag matcher, and country alias matcher. A final defensive failure state preserves the original post for manual administrator correction.

URL retrieval enforces a 10-second timeout, two-redirect maximum, HTML-only and 5 MB limits, and blocks private, loopback, link-local, reserved, and otherwise non-global network destinations on every redirect.

## Message lifecycle

Authors can edit their message text for two hours after posting. The API enforces the deadline, records the edit timestamp, reruns enrichment when the text changes, and broadcasts the updated message to every open feed. Authors can delete their own messages at any time. Administrators retain permanent deletion access for moderation. Deletion also removes related replies, reactions, reads, classifications, and uploaded attachments.

## Research mandates

The **Mandates** view turns a client problem scope into a seven-parameter research plan spanning economics, finance, legal entry, regulation, trade and operations, geopolitics, and technology. Country and decision language in the scope set the market-specific labels and critical priorities.

Every readiness score is derived from recorded forum activity:

- matched, source-linked forum posts contribute 35%, against a target of three unique posts;
- opened source articles contribute 40%, against a target of two unique articles;
- discussion replies contribute 25%, against a target of two replies.

Opening a source from either the feed or a recommendation records one idempotent read per user and article. New posts, enrichment, reads, deletions, edits, and reply-count changes refresh open mandates over the feed WebSocket, with a 15-second recovery poll. Recommendations come from real source-linked forum posts and prioritise unread evidence for the weakest critical parameter. Wider-web article discovery is intentionally separate and requires an approved news/search provider.

## Database and migrations

The API container applies Alembic migrations on startup. To create a new migration during development:

```bash
docker compose exec api alembic revision --autogenerate -m "describe the change"
docker compose exec api alembic upgrade head
```

The initial migration creates the full schema and seeds the fixed 12-topic taxonomy. The demo seed is idempotent and never calls the AI API.

## Tests

The backend suite uses an isolated async SQLite database for fast behavior checks:

```bash
cd backend
python -m pytest
```

It covers invite-gated authentication, mocked online enrichment, offline fallback, ten classifier fixtures, transactional comment counters, analytics percentages and zero-count tags, measured mandate progress and idempotent reads, and the SSRF loopback guard.

Build the frontend independently with:

```bash
cd frontend
corepack enable
pnpm install --frozen-lockfile
pnpm run build
```

## Production notes

- Terminate TLS in front of nginx and set both `APP_ENV=production` and `COOKIE_SECURE=true`.
- Replace every sample secret and demo password.
- Back up the PostgreSQL and `uploads` Docker volumes together.
- The in-process hourly limiter and FastAPI background tasks match the intended single-API-server deployment. Do not horizontally scale the API without replacing those two intentionally local mechanisms.
- The shared interface copy lives only in `locales/en.json`; a future Italian file can replace it without editing components.
