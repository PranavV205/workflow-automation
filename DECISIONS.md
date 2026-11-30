# Decisions

Why things are the way they are. Newest first. Entries are not rewritten; a changed decision gets a new entry that supersedes the old one.

Format: context, decision, trade-offs.

---

## Initial architecture (March to April 2026)

### Split HTTP server and worker, connected by a BullMQ queue

**Decision.** The server only verifies, dedupes and enqueues, then responds. A separate worker process runs workflows.

**Trade-offs.** Webhook senders get fast responses and the workflow can retry independently of the HTTP request. Costs a second process and a Redis dependency.

### Idempotency keyed on the provider's delivery ID

**Decision.** Run state is created with Redis `SET NX` keyed on the delivery ID (GitHub's `x-github-delivery` header), and the same ID is the BullMQ `jobId`.

**Trade-offs.** Redelivered events are dropped cheaply. Known gap: if the process dies between creating state and enqueueing, the event is treated as a duplicate until the state key expires (3 days).

### Workflows are JSON DAGs executed level by level

**Decision.** Nodes and edges in JSON, ordered with Kahn's algorithm. Nodes in the same level run in parallel; when a node fails, every node downstream is marked skipped.

**Trade-offs.** Simple to reason about and to visualise. A node waits for its whole level to finish, not just its own parents. Nodes currently read upstream output by node type, so two nodes of the same type in one workflow collide.

### Run state updated with a Lua script

**Decision.** Each node update is a single Lua script that merges the node's status and recomputes the overall status atomically.

**Trade-offs.** Parallel nodes cannot overwrite each other's updates. The whole run is one JSON blob, which is fine at this size but not for large outputs.

### 4xx errors are not retried

**Decision.** Handlers throw BullMQ's `UnrecoverableError` for bad payloads and 4xx API responses; other errors retry with exponential backoff (5 attempts). Failed jobs are kept and can be replayed through admin endpoints.

**Trade-offs.** Avoids retrying requests that cannot succeed. A 429 (rate limit) is a 4xx that should retry and currently does not.

### OAuth tokens encrypted with AES-256-GCM

**Decision.** Tokens are encrypted before they reach Redis, with a random IV per write and an authentication tag. The key comes from `CREDENTIAL_ENCRYPTION_KEY`. OAuth `state` is stored in Redis for 10 minutes and checked on callback.

**Trade-offs.** A Redis dump alone does not expose tokens. Key rotation is not supported yet.
