# workflow-automation

A self-hosted workflow engine that turns webhooks into reliable, multi-step jobs. It is built around one question: **what happens when things go wrong?** That covers duplicate deliveries, crashed workers, expired tokens and APIs that fail halfway through a run.

Built with Node.js, Express, BullMQ and Redis.

## What it does

- **Triggers:** GitHub webhooks, verified with HMAC signatures.
- **Workflows as DAGs:** workflows are JSON graphs of nodes. Independent nodes run in parallel; when a node fails, everything downstream of it is skipped.
- **Durable execution:** every event goes through a queue with retries, exponential backoff and a dead-letter list you can replay.
- **Credentials:** OAuth for Google and Slack. Tokens are encrypted at rest and refreshed automatically before a node needs them.
- **Observability:** structured JSON logs for every step, run status per node, and queue health endpoints.

## Architecture

```mermaid
flowchart LR
    GH[GitHub webhook] -->|HMAC verified| S[HTTP server]
    S -->|dedupe by delivery ID| R[(Redis)]
    S -->|enqueue| Q[BullMQ queue]
    Q --> W[Worker]
    W -->|run DAG level by level| N[Node handlers]
    N -->|fresh OAuth token| T[Encrypted token store]
    W -->|atomic per-node status| R
```

1. The **server** verifies the request, creates a run keyed on the provider's delivery ID (a duplicate is dropped), enqueues a job and responds immediately.
2. The **worker** loads the workflow definition, orders the nodes into levels and runs each level in parallel.
3. Each node's status (`pending`, `running`, `completed`, `failed`, `skipped`) is written atomically, so a run can be inspected while it executes.

The reasoning behind each of these choices is in [DECISIONS.md](DECISIONS.md).

## A workflow definition

```json
{
  "id": "github-webhook-processor",
  "name": "GitHub Webhook Processor",
  "trigger": { "type": "webhook", "source": "github" },
  "nodes": [
    { "id": "fetch-metadata", "type": "fetchMetadata" },
    { "id": "validate-payload", "type": "validatePayload" },
    { "id": "transform-data", "type": "transformData" },
    { "id": "log-summary", "type": "logSummary" },
    { "id": "send-notification", "type": "sendNotification" }
  ],
  "edges": [
    { "from": "fetch-metadata", "to": "transform-data" },
    { "from": "validate-payload", "to": "transform-data" },
    { "from": "transform-data", "to": "log-summary" },
    { "from": "transform-data", "to": "send-notification" }
  ]
}
```

`fetch-metadata` and `validate-payload` run in parallel, `transform-data` waits for both, then the last two run in parallel. Definitions are validated when loaded: unknown node types, missing nodes, self-loops and cycles are all rejected.

## Running locally

Requirements: Node.js 20+ and Redis 6+.

```bash
npm install
cp .env.example .env
# generate an encryption key for stored credentials
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
# paste it into CREDENTIAL_ENCRYPTION_KEY in .env

redis-server                # in one terminal
npm run dev                 # HTTP server, port 3000 by default
npm run dev:worker          # worker
```

Connect Google by opening `http://localhost:3000/auth/google` in a browser.

## HTTP endpoints

| Method | Path | Purpose |
|---|---|---|
| POST | `/webhook` | GitHub webhook receiver |
| GET | `/auth/:provider` | Start OAuth (`google`, `slack`) |
| GET | `/workflow/:workflowId` | Run status with per-node detail |
| GET | `/workflow/delivery/:deliveryId` | Run status by delivery ID |
| GET | `/admin/queue/health` | Queue counts |
| GET | `/admin/queue/failed` | Failed jobs |
| POST | `/admin/queue/replay/:jobId` | Replay one failed job |
| POST | `/admin/queue/replay-failed` | Replay failed jobs in bulk |

## Current limitations

This is a work in progress. Known gaps, roughly in the order they will be fixed:

- Admin and status endpoints have no authentication yet. Do not expose this server publicly.
- Every GitHub event runs the same workflow; the `trigger` field is not used for routing yet.
- A retried job re-runs nodes that already succeeded.
- Nodes cannot take parameters or reference a specific upstream node's output yet.
- Redis is the only datastore, so run history and credentials depend on Redis persistence settings.
- No automated tests yet.

## How this was built

This started as a project to learn how workflow engines work under the hood, and grew one problem at a time: signature verification, then queues and retries, then idempotency, then a DAG executor, then OAuth and credential encryption.

I use AI coding agents as part of my workflow. The split is deliberate:

- **I decide** the architecture, the failure model and delivery guarantees, the data model, and what counts as done. Those decisions and their trade-offs are written up in [DECISIONS.md](DECISIONS.md).
- **Agents help with** implementation, boilerplate and first drafts of docs, working from rules I keep for the repo.
- **Nothing lands unreviewed.** I read and test every change, and each fix ships with a test that shows the failure it addresses.
