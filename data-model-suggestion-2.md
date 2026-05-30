# Data Model Suggestion 2: Event-Sourced / CQRS Approach

> Project: GraphQL Schema Management (Candidate #283)
> Approach: Event sourcing with Command Query Responsibility Segregation (CQRS)

---

## Summary

This approach treats every mutation to the schema registry as an immutable event appended to an event store. Schema publishes, checks, approvals, policy changes, and usage reports are all captured as events. Read models (projections) are materialised from the event stream to serve queries for the dashboard, CLI, and API. CQRS separates the write path (commands that produce events) from the read path (projections optimised for specific query patterns).

This model is a natural fit for a schema registry because schema evolution is inherently a versioned, append-only process -- you never "update" a schema version, you publish a new one. The full history of every schema change, check result, and governance decision is preserved by default, enabling powerful auditing, AI training on historical patterns, and temporal queries ("what did the schema look like at 3pm last Tuesday?").

---

## Key Entities and Relationships

### Event Store Design

```
EventStream (append-only)
    │
    ├── SchemaPublished
    ├── SchemaCheckRequested
    ├── SchemaCheckCompleted
    ├── BreakingChangeDetected
    ├── BreakingChangeOverridden
    ├── CompositionSucceeded
    ├── CompositionFailed
    ├── PolicyCreated / PolicyUpdated
    ├── LintRuleConfigured
    ├── OperationRegistered
    ├── UsageBatchIngested
    ├── MemberInvited / MemberRemoved
    ├── TokenCreated / TokenRevoked
    └── ...

Projections (read models)
    ├── CurrentSchemaView         (latest SDL per target/service)
    ├── SchemaHistoryView         (version timeline)
    ├── CheckResultsView          (check status dashboard)
    ├── BreakingChangeReportView  (impact analysis)
    ├── UsageAnalyticsView        (field-level usage aggregations)
    ├── GovernanceAuditView       (policy decision log)
    └── OrganisationMemberView    (access control)
```

### Event Store Schema

```sql
-- =============================================
-- EVENT STORE (append-only, immutable)
-- =============================================

CREATE TABLE event_store (
    event_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_id       UUID NOT NULL,                -- aggregate root ID (e.g. target_id, org_id)
    stream_type     VARCHAR(100) NOT NULL,         -- e.g. 'Target', 'Organisation', 'SchemaCheck'
    event_type      VARCHAR(200) NOT NULL,         -- e.g. 'SchemaPublished', 'BreakingChangeDetected'
    event_version   INTEGER NOT NULL DEFAULT 1,    -- schema version of the event payload
    payload         JSONB NOT NULL,                -- event-specific data
    metadata        JSONB NOT NULL DEFAULT '{}',   -- correlation_id, causation_id, user_id, ip
    sequence_number BIGSERIAL,                     -- global ordering
    stream_position INTEGER NOT NULL,              -- position within the stream
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),

    UNIQUE (stream_id, stream_position)
);

-- Global ordering index for projections that replay all events
CREATE INDEX idx_event_store_sequence
    ON event_store(sequence_number);

-- Stream-specific replay
CREATE INDEX idx_event_store_stream
    ON event_store(stream_id, stream_position);

-- Event type filtering for targeted projections
CREATE INDEX idx_event_store_type
    ON event_store(event_type, sequence_number);

-- =============================================
-- SNAPSHOT STORE (optional, for performance)
-- =============================================

CREATE TABLE snapshots (
    stream_id       UUID NOT NULL,
    stream_type     VARCHAR(100) NOT NULL,
    snapshot_data   JSONB NOT NULL,
    stream_position INTEGER NOT NULL,              -- position at which snapshot was taken
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (stream_id)
);
```

### Example Event Payloads

```jsonc
// SchemaPublished event
{
    "event_type": "SchemaPublished",
    "stream_id": "target-uuid-123",
    "stream_type": "Target",
    "payload": {
        "service_name": "users-subgraph",
        "version_number": 42,
        "sdl_hash": "sha256:abc123...",
        "sdl": "type User { id: ID! name: String! email: String }",
        "commit_sha": "a1b2c3d",
        "is_composable": true,
        "supergraph_sdl_hash": "sha256:def456..."
    },
    "metadata": {
        "user_id": "user-uuid-456",
        "correlation_id": "ci-pipeline-run-789",
        "source": "cli/rover"
    }
}

// BreakingChangeDetected event
{
    "event_type": "BreakingChangeDetected",
    "stream_id": "check-uuid-789",
    "stream_type": "SchemaCheck",
    "payload": {
        "target_id": "target-uuid-123",
        "change_type": "FIELD_REMOVED",
        "path": "User.email",
        "severity": "breaking",
        "message": "Field 'email' was removed from type 'User'",
        "usage_count": 145832,
        "affected_operations": ["GetUserProfile", "UserSettings"],
        "ai_risk_assessment": "critical"
    },
    "metadata": {
        "causation_id": "check-requested-event-id",
        "correlation_id": "pr-check-456"
    }
}

// UsageBatchIngested event
{
    "event_type": "UsageBatchIngested",
    "stream_id": "target-uuid-123",
    "stream_type": "Target",
    "payload": {
        "period_start": "2026-05-25T00:00:00Z",
        "period_end": "2026-05-25T01:00:00Z",
        "total_operations": 1250000,
        "coordinates_touched": [
            {"coordinate": "User.email", "count": 89000},
            {"coordinate": "User.name", "count": 124000},
            {"coordinate": "Query.user", "count": 213000}
        ]
    }
}
```

### Read Model Projections

```sql
-- =============================================
-- PROJECTION: Current Schema View
-- (materialised from SchemaPublished events)
-- =============================================

CREATE TABLE proj_current_schema (
    target_id       UUID NOT NULL,
    service_name    VARCHAR(255),                  -- NULL for monolithic
    current_sdl     TEXT NOT NULL,
    sdl_hash        VARCHAR(64) NOT NULL,
    version_number  INTEGER NOT NULL,
    supergraph_sdl  TEXT,
    last_published  TIMESTAMPTZ NOT NULL,
    published_by    UUID,
    last_event_seq  BIGINT NOT NULL,               -- watermark for replay
    PRIMARY KEY (target_id, service_name)
);

-- =============================================
-- PROJECTION: Schema History Timeline
-- (materialised from SchemaPublished + CompositionSucceeded events)
-- =============================================

CREATE TABLE proj_schema_history (
    id              BIGSERIAL PRIMARY KEY,
    target_id       UUID NOT NULL,
    service_name    VARCHAR(255),
    version_number  INTEGER NOT NULL,
    sdl_hash        VARCHAR(64) NOT NULL,
    is_composable   BOOLEAN NOT NULL,
    commit_sha      VARCHAR(40),
    published_by    UUID,
    published_at    TIMESTAMPTZ NOT NULL,
    event_id        UUID NOT NULL                  -- link back to source event
);

CREATE INDEX idx_proj_schema_history_target
    ON proj_schema_history(target_id, published_at DESC);

-- =============================================
-- PROJECTION: Check Results Dashboard
-- (materialised from SchemaCheck* and BreakingChange* events)
-- =============================================

CREATE TABLE proj_check_results (
    check_id        UUID PRIMARY KEY,
    target_id       UUID NOT NULL,
    service_name    VARCHAR(255),
    status          VARCHAR(20) NOT NULL,
    is_breaking     BOOLEAN NOT NULL DEFAULT false,
    breaking_count  INTEGER NOT NULL DEFAULT 0,
    safe_count      INTEGER NOT NULL DEFAULT 0,
    dangerous_count INTEGER NOT NULL DEFAULT 0,
    commit_sha      VARCHAR(40),
    pull_request    VARCHAR(2048),
    triggered_by    UUID,
    requested_at    TIMESTAMPTZ NOT NULL,
    completed_at    TIMESTAMPTZ,
    last_event_seq  BIGINT NOT NULL
);

-- =============================================
-- PROJECTION: Usage Analytics (pre-aggregated)
-- (materialised from UsageBatchIngested events)
-- =============================================

CREATE TABLE proj_usage_by_coordinate (
    target_id       UUID NOT NULL,
    coordinate      VARCHAR(1024) NOT NULL,
    period          DATE NOT NULL,
    total_requests  BIGINT NOT NULL DEFAULT 0,
    PRIMARY KEY (target_id, coordinate, period)
);

-- =============================================
-- PROJECTION: Governance Audit Trail
-- (materialised from all policy and override events)
-- =============================================

CREATE TABLE proj_governance_audit (
    id              BIGSERIAL PRIMARY KEY,
    org_id          UUID NOT NULL,
    target_id       UUID,
    event_type      VARCHAR(200) NOT NULL,
    actor_id        UUID,
    summary         TEXT NOT NULL,                 -- human-readable description
    detail          JSONB NOT NULL DEFAULT '{}',
    occurred_at     TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_proj_governance_audit_org
    ON proj_governance_audit(org_id, occurred_at DESC);
```

### Command Handlers (Application Layer)

```typescript
// Pseudocode showing the command/event flow

interface PublishSchemaCommand {
    targetId: string;
    serviceName?: string;
    sdl: string;
    commitSha?: string;
    userId: string;
}

async function handlePublishSchema(cmd: PublishSchemaCommand): Promise<void> {
    // 1. Validate the SDL parses correctly
    const parsed = parseGraphQLSDL(cmd.sdl);

    // 2. Compute hash for deduplication
    const sdlHash = sha256(cmd.sdl);

    // 3. Load current state from event stream (or snapshot)
    const target = await loadAggregate('Target', cmd.targetId);

    // 4. Business logic: compose if federation, detect version number
    const versionNumber = target.nextVersion(cmd.serviceName);
    const composition = await composeSupergraph(target, cmd.serviceName, cmd.sdl);

    // 5. Append events
    await appendEvents(cmd.targetId, 'Target', [
        {
            type: 'SchemaPublished',
            payload: { serviceName: cmd.serviceName, versionNumber, sdl: cmd.sdl, sdlHash, ... }
        },
        composition.success
            ? { type: 'CompositionSucceeded', payload: { supergraphSdl: composition.sdl } }
            : { type: 'CompositionFailed', payload: { errors: composition.errors } }
    ]);
    // Projections are updated asynchronously by projection handlers
}
```

---

## Pros and Cons

### Pros

- **Complete audit trail by design**: Every schema change, check result, governance decision, and override is preserved as an immutable event. This is essential for compliance, debugging, and the AI-native features (training on historical change patterns).
- **Temporal queries**: "What was the schema at timestamp X?" is answered by replaying events up to that point. This is invaluable for incident response and for the AI risk-assessment feature that correlates schema changes with production issues.
- **Natural fit for schema versioning**: Schema evolution is inherently append-only -- you never mutate a published schema. Event sourcing aligns perfectly with this semantic.
- **Decoupled read models**: Each dashboard, API, and analytics view can have its own optimised projection. The CLI needs fast current-schema lookups; the dashboard needs historical timelines; the AI needs full event streams for training. Each gets a purpose-built read model.
- **Event-driven integrations**: Downstream systems (CI/CD webhooks, Slack notifications, AI processors) subscribe to the event stream directly rather than polling for changes.
- **Rebuild and replay**: If a projection is corrupted or a new view is needed, it can be rebuilt from scratch by replaying the event log. New features get retroactive data for free.

### Cons

- **Operational complexity**: Running an event store, projection handlers, and potentially a message broker (Kafka/NATS) is significantly more complex than a single PostgreSQL database. The team needs event-sourcing expertise.
- **Eventual consistency**: Read models are updated asynchronously after events are appended. The dashboard may show stale data for a brief period after a schema publish. This can be mitigated with synchronous projections for critical paths, but adds complexity.
- **Event schema evolution**: Ironically, the event payloads themselves need versioning. As the platform evolves, old events in the store must remain readable. This requires upcast/transform logic for every event type.
- **Query complexity**: Ad-hoc queries across the event store are difficult. You cannot simply `SELECT * FROM schemas WHERE ...` -- you must either query a projection or replay events. Debugging production issues requires tooling.
- **Storage growth**: The event store grows indefinitely. At high usage-analytics volumes (billions of operations/month), the event store for `UsageBatchIngested` events alone could reach terabytes. Snapshotting and archival strategies are required.
- **Steep learning curve**: CQRS/ES is well-understood in the DDD community but unfamiliar to many web developers. Hiring and onboarding are harder compared to a standard relational model.

---

## Technology Recommendations

| Component | Recommendation |
|-----------|---------------|
| **Event Store** | PostgreSQL with append-only table (simple, proven) or EventStoreDB (purpose-built, supports subscriptions natively) |
| **Message Broker** | Apache Kafka or NATS JetStream (for event distribution to projection handlers and external consumers) |
| **Projection Database** | PostgreSQL for transactional projections; ClickHouse for analytics projections |
| **Application Framework** | Node.js/TypeScript with a lightweight ES library (e.g. `@event-driven-io/pongo` or custom) |
| **Serialisation** | JSON with explicit `event_version` field; upcast functions for backward compatibility |
| **Snapshot Storage** | PostgreSQL `snapshots` table or Redis for hot aggregates |
| **Event Schema Validation** | JSON Schema or Zod for validating event payloads at write time |

---

## Migration and Scaling Considerations

1. **MVP simplification**: Start with PostgreSQL as both the event store and projection database. Use synchronous in-process projections (no Kafka). This gives event-sourcing benefits with near-zero infrastructure overhead. Add Kafka when you need external subscribers or async projections.

2. **Event store partitioning**: Partition the `event_store` table by `stream_type` or by time range (monthly). This keeps individual partition sizes manageable and allows archiving old partitions to cold storage.

3. **Projection rebuild strategy**: Every projection handler must track its watermark (`last_event_seq`). On deployment of a new projection or after a bug fix, the handler replays from sequence 0 (or from a checkpoint). Design projections to be idempotent.

4. **Snapshotting**: For aggregates with long event histories (e.g. a target with thousands of schema versions), take periodic snapshots to avoid replaying the entire stream on every command. Snapshot every N events (e.g. every 100).

5. **Analytics separation**: Route `UsageBatchIngested` events to a dedicated ClickHouse projection rather than storing high-volume analytics in the PostgreSQL event store. Use Kafka as the bridge.

6. **Event archival**: Implement a retention policy: keep the last 2 years of events in the hot store; archive older events to S3/GCS in Parquet format for ad-hoc analysis. Snapshots ensure aggregates can still be loaded without the archived events.

7. **Multi-region**: The append-only nature of the event store simplifies multi-region replication -- events are immutable, so conflict resolution is limited to ordering. Use Kafka's multi-region replication (MirrorMaker 2) for cross-region event distribution.

8. **Migrating from relational**: If starting with Suggestion 1 (normalised relational) and later migrating to event sourcing, the migration path is: (a) introduce an event store table alongside existing tables, (b) dual-write commands to both the old tables and the event store, (c) build projections from the event store, (d) verify projection consistency, (e) switch reads to projections, (f) stop writing to old tables.

---

## When to Choose This Approach

Choose event sourcing / CQRS when:

- **Audit trail is a hard requirement**: Regulatory compliance, enterprise customers, or the AI-native features demand complete, immutable history of every change and decision.
- **The AI features are a priority**: Training AI models on schema evolution patterns requires rich historical data. Event sourcing provides this by default, with no additional instrumentation.
- **Multiple read models are needed**: The CLI, dashboard, CI/CD integrations, and AI processors all need different views of the same data. CQRS makes this natural.
- **The team has event-sourcing experience**: The complexity tax is only justified if the team can operate and debug an event-sourced system confidently.

Avoid this approach if operational simplicity is the top priority or if the team is unfamiliar with event-sourcing patterns. In that case, start with Suggestion 1 or 3 and add event-sourcing for specific bounded contexts (e.g. the schema check workflow) later.
