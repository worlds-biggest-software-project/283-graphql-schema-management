# Data Model Suggestion 3: Hybrid Relational + JSONB / Document Approach

> Project: GraphQL Schema Management (Candidate #283)
> Approach: PostgreSQL with strategic JSONB columns for flexible metadata, plus ClickHouse for analytics

---

## Summary

This approach uses PostgreSQL as the primary store but strategically applies JSONB columns for semi-structured and rapidly evolving data -- lint rule configurations, governance policy conditions, breaking-change details, AI-generated annotations, federation directives, and client metadata. Structured relational columns handle the stable, frequently queried dimensions (organisations, projects, targets, versions), while JSONB absorbs the variability that would otherwise require constant DDL migrations.

This is the architecture closest to what GraphQL Hive and WunderGraph Cosmo use in production: PostgreSQL for the transactional core, JSONB for flexible metadata, and ClickHouse for high-volume usage analytics. It balances data integrity with schema flexibility and is the most pragmatic choice for a platform that must evolve rapidly while handling diverse schema metadata.

---

## Key Entities and Relationships

### Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                    PostgreSQL                            │
│                                                          │
│  ┌──────────────────┐  ┌──────────────────┐              │
│  │ Relational Core  │  │ JSONB Flexibility │             │
│  │                  │  │                   │             │
│  │ organisations    │  │ lint configs      │             │
│  │ projects         │  │ policy conditions │             │
│  │ targets          │  │ federation meta   │             │
│  │ services         │  │ AI annotations    │             │
│  │ schema_versions  │  │ check details     │             │
│  │ users / members  │  │ client attributes │             │
│  └──────────────────┘  └──────────────────┘              │
│                                                          │
│  ┌──────────────────────────────────────────┐            │
│  │ S3-Compatible Object Store               │            │
│  │ (SDL documents, supergraph artefacts)    │            │
│  └──────────────────────────────────────────┘            │
└─────────────────────────────────────────────────────────┘
                          │
                    Kafka / NATS
                          │
┌─────────────────────────────────────────────────────────┐
│                    ClickHouse                            │
│                                                          │
│  ┌──────────────────────────────────────────┐            │
│  │ operations (raw request log)             │            │
│  │ operations_hourly (materialised view)    │            │
│  │ operations_daily (materialised view)     │            │
│  │ field_usage (coordinate-level analytics) │            │
│  └──────────────────────────────────────────┘            │
└─────────────────────────────────────────────────────────┘
```

### PostgreSQL Schema (Relational + JSONB Hybrid)

```sql
-- =============================================
-- MULTI-TENANCY & ACCESS CONTROL
-- =============================================

CREATE TABLE organisations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(128) NOT NULL UNIQUE,
    plan            VARCHAR(50) NOT NULL DEFAULT 'free',
    settings        JSONB NOT NULL DEFAULT '{}',   -- org-level preferences, SSO config, etc.
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           VARCHAR(320) NOT NULL UNIQUE,
    display_name    VARCHAR(255),
    oidc_subject    VARCHAR(512),
    preferences     JSONB NOT NULL DEFAULT '{}',   -- UI preferences, notification settings
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE members (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    user_id         UUID NOT NULL REFERENCES users(id),
    role            VARCHAR(50) NOT NULL DEFAULT 'viewer',
    permissions     JSONB NOT NULL DEFAULT '[]',   -- fine-grained permission overrides
    invited_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (org_id, user_id)
);

-- =============================================
-- PROJECT & TARGET HIERARCHY
-- =============================================

CREATE TABLE projects (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(128) NOT NULL,
    project_type    VARCHAR(50) NOT NULL DEFAULT 'single',
    settings        JSONB NOT NULL DEFAULT '{}',   -- project-level config (default linters, etc.)
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (org_id, slug)
);

CREATE TABLE targets (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(128) NOT NULL,
    base_schema     TEXT,
    settings        JSONB NOT NULL DEFAULT '{}',   -- target-specific overrides
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (project_id, slug)
);

-- =============================================
-- SCHEMA REGISTRY & VERSIONING
-- =============================================

CREATE TABLE services (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    target_id       UUID NOT NULL REFERENCES targets(id),
    name            VARCHAR(255) NOT NULL,
    url             VARCHAR(2048),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    metadata        JSONB NOT NULL DEFAULT '{}',   -- subgraph owner, team, contact info
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (target_id, name)
);

-- Content-addressable SDL storage (deduplication)
CREATE TABLE schema_documents (
    sdl_hash        VARCHAR(64) PRIMARY KEY,       -- SHA-256 of the normalised SDL
    sdl             TEXT NOT NULL,
    size_bytes      INTEGER NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE schema_versions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    target_id       UUID NOT NULL REFERENCES targets(id),
    service_id      UUID REFERENCES services(id),
    version_number  INTEGER NOT NULL,
    sdl_hash        VARCHAR(64) NOT NULL REFERENCES schema_documents(sdl_hash),
    supergraph_hash VARCHAR(64) REFERENCES schema_documents(sdl_hash),
    is_composable   BOOLEAN NOT NULL DEFAULT true,
    commit_sha      VARCHAR(40),
    published_by    UUID REFERENCES users(id),

    -- JSONB: federation-specific metadata that varies by federation version
    federation_meta JSONB NOT NULL DEFAULT '{}',
    -- Example: {"federation_version": "2.7", "directives_used": ["@key","@shareable"],
    --           "entity_types": ["User","Product"], "composition_hints": [...]}

    -- JSONB: AI-generated annotations
    ai_annotations  JSONB NOT NULL DEFAULT '{}',
    -- Example: {"design_score": 0.82, "naming_issues": [...],
    --           "pagination_suggestions": [...], "nullability_warnings": [...]}

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_schema_versions_target
    ON schema_versions(target_id, version_number DESC);

CREATE INDEX idx_schema_versions_federation
    ON schema_versions USING GIN (federation_meta jsonb_path_ops);

-- =============================================
-- CHANGE DETECTION & VALIDATION
-- =============================================

CREATE TABLE schema_checks (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    target_id       UUID NOT NULL REFERENCES targets(id),
    service_id      UUID REFERENCES services(id),
    proposed_sdl_hash VARCHAR(64) NOT NULL REFERENCES schema_documents(sdl_hash),
    base_version_id UUID REFERENCES schema_versions(id),
    status          VARCHAR(20) NOT NULL DEFAULT 'pending',
    is_breaking     BOOLEAN NOT NULL DEFAULT false,

    -- JSONB: structured change summary
    change_summary  JSONB NOT NULL DEFAULT '{}',
    -- Example: {"total_changes": 12, "breaking": 2, "dangerous": 3, "safe": 7,
    --           "changes": [
    --               {"type": "FIELD_REMOVED", "path": "User.email", "severity": "breaking",
    --                "usage_count": 145832, "affected_clients": ["web-app","mobile-ios"],
    --                "ai_risk": "critical", "ai_explanation": "..."},
    --               {"type": "FIELD_ADDED", "path": "User.phone", "severity": "safe"}
    --           ]}

    -- JSONB: AI-generated migration guide
    ai_migration_guide JSONB,
    -- Example: {"summary": "This change removes User.email...",
    --           "client_updates": [{"client": "web-app", "code_diff": "..."}],
    --           "risk_level": "critical", "recommended_action": "..."}

    -- JSONB: lint results
    lint_results    JSONB NOT NULL DEFAULT '[]',
    -- Example: [{"rule": "require-description", "severity": "warning",
    --            "path": "User.phone", "message": "Missing description"}]

    commit_sha      VARCHAR(40),
    pull_request    VARCHAR(2048),
    triggered_by    UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at    TIMESTAMPTZ
);

CREATE INDEX idx_schema_checks_target
    ON schema_checks(target_id, created_at DESC);

CREATE INDEX idx_schema_checks_status
    ON schema_checks(status) WHERE status IN ('pending', 'failed');

-- GIN index for querying change details
CREATE INDEX idx_schema_checks_changes
    ON schema_checks USING GIN (change_summary jsonb_path_ops);

-- =============================================
-- GOVERNANCE & POLICIES
-- =============================================

CREATE TABLE governance_policies (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id),
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    policy_type     VARCHAR(50) NOT NULL,
    is_enabled      BOOLEAN NOT NULL DEFAULT true,

    -- JSONB: flexible policy conditions
    conditions      JSONB NOT NULL DEFAULT '{}',
    -- Example: {"when": "breaking_change", "severity": ["critical"],
    --           "require_approvals": 2, "notify_channels": ["#api-team"],
    --           "exempt_services": ["internal-admin"]}

    -- JSONB: flexible actions
    actions         JSONB NOT NULL DEFAULT '[]',
    -- Example: [{"type": "block_publish"}, {"type": "notify", "channel": "slack", "webhook": "..."}]

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE lint_rule_sets (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id),
    name            VARCHAR(255) NOT NULL,

    -- JSONB: complete lint configuration
    rules           JSONB NOT NULL DEFAULT '[]',
    -- Example: [
    --   {"name": "require-description", "severity": "warning", "config": {"types": true, "fields": true}},
    --   {"name": "naming-convention", "severity": "error", "config": {"types": "PascalCase", "fields": "camelCase"}},
    --   {"name": "no-deprecated-usage", "severity": "info"}
    -- ]

    is_default      BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (project_id, name)
);

-- =============================================
-- PERSISTED QUERIES & CLIENTS
-- =============================================

CREATE TABLE clients (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    target_id       UUID NOT NULL REFERENCES targets(id),
    name            VARCHAR(255) NOT NULL,
    metadata        JSONB NOT NULL DEFAULT '{}',   -- team, repo, contact, framework
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (target_id, name)
);

CREATE TABLE persisted_queries (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    target_id       UUID NOT NULL REFERENCES targets(id),
    client_id       UUID REFERENCES clients(id),
    query_hash      VARCHAR(64) NOT NULL,
    query_body      TEXT NOT NULL,
    operation_name  VARCHAR(255),
    operation_type  VARCHAR(20),
    -- JSONB: parsed field coordinates used by this query
    coordinates     JSONB NOT NULL DEFAULT '[]',   -- ["User.email", "User.name", "Query.user"]
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (target_id, query_hash)
);

CREATE INDEX idx_persisted_queries_coordinates
    ON persisted_queries USING GIN (coordinates jsonb_path_ops);

-- =============================================
-- API TOKENS
-- =============================================

CREATE TABLE api_tokens (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    target_id       UUID REFERENCES targets(id),
    name            VARCHAR(255) NOT NULL,
    token_hash      VARCHAR(128) NOT NULL UNIQUE,
    scopes          JSONB NOT NULL DEFAULT '[]',   -- ["schema:publish", "schema:check"]
    last_used_at    TIMESTAMPTZ,
    expires_at      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- =============================================
-- AUDIT LOG (append-only)
-- =============================================

CREATE TABLE audit_log (
    id              BIGSERIAL PRIMARY KEY,
    org_id          UUID NOT NULL,
    target_id       UUID,
    actor_id        UUID,
    action          VARCHAR(100) NOT NULL,         -- 'schema.published', 'check.approved', etc.
    resource_type   VARCHAR(50) NOT NULL,
    resource_id     UUID,
    detail          JSONB NOT NULL DEFAULT '{}',   -- action-specific details
    ip_address      INET,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_audit_log_org
    ON audit_log(org_id, created_at DESC);
```

### ClickHouse Schema (Analytics)

```sql
-- =============================================
-- RAW OPERATIONS TABLE (MergeTree)
-- =============================================

CREATE TABLE operations (
    timestamp       DateTime64(3),
    target_id       UUID,
    operation_hash  String,
    operation_name  String,
    operation_type  Enum8('query' = 1, 'mutation' = 2, 'subscription' = 3),
    client_name     LowCardinality(String),
    client_version  LowCardinality(String),
    duration_ms     UInt32,
    has_errors      UInt8,
    -- Coordinates (fields) accessed by this operation
    coordinates     Array(String)
)
ENGINE = MergeTree()
PARTITION BY toYYYYMM(timestamp)
ORDER BY (target_id, timestamp, operation_hash)
TTL timestamp + INTERVAL 90 DAY;

-- =============================================
-- HOURLY AGGREGATION (Materialised View)
-- =============================================

CREATE MATERIALIZED VIEW operations_hourly
ENGINE = SummingMergeTree()
PARTITION BY toYYYYMM(timestamp)
ORDER BY (target_id, timestamp, operation_hash, client_name)
AS SELECT
    toStartOfHour(timestamp) AS timestamp,
    target_id,
    operation_hash,
    client_name,
    count() AS total_requests,
    sum(has_errors) AS error_count,
    avg(duration_ms) AS avg_duration_ms,
    max(duration_ms) AS max_duration_ms
FROM operations
GROUP BY timestamp, target_id, operation_hash, client_name;

-- =============================================
-- DAILY FIELD USAGE (Materialised View)
-- =============================================

CREATE MATERIALIZED VIEW field_usage_daily
ENGINE = SummingMergeTree()
PARTITION BY toYYYYMM(timestamp)
ORDER BY (target_id, coordinate, timestamp, client_name)
AS SELECT
    toStartOfDay(timestamp) AS timestamp,
    target_id,
    arrayJoin(coordinates) AS coordinate,
    client_name,
    count() AS usage_count
FROM operations
GROUP BY timestamp, target_id, coordinate, client_name;
```

---

## Pros and Cons

### Pros

- **Production-proven architecture**: This is essentially the architecture used by GraphQL Hive (PostgreSQL + ClickHouse + S3 + Kafka) and WunderGraph Cosmo. It is validated at scale handling billions of operations per month.
- **Schema flexibility where it matters**: JSONB columns for lint configs, policy conditions, federation metadata, and AI annotations mean new features can be shipped without DDL migrations. Adding a new lint rule type or AI annotation field requires only application code changes.
- **Data integrity where it matters**: Core relationships (org -> project -> target -> version) are enforced by foreign keys. The hybrid approach gives you the best of both worlds.
- **Analytics at scale**: ClickHouse handles the high-volume, high-cardinality usage analytics that would overwhelm PostgreSQL. Materialised views provide pre-aggregated data for dashboard queries.
- **SDL deduplication**: The `schema_documents` table with content-addressable storage (keyed by SDL hash) eliminates duplicate SDL storage across versions.
- **GIN indexing on JSONB**: PostgreSQL GIN indexes enable efficient querying within JSONB columns -- for example, finding all checks where a specific field was in the breaking changes, or all services using a particular federation directive.
- **Audit trail**: The append-only `audit_log` table provides governance-grade auditing without the full complexity of event sourcing.

### Cons

- **Multi-database operations**: Running PostgreSQL and ClickHouse means two databases to manage, monitor, back up, and upgrade. Data consistency between them is eventual (via Kafka).
- **JSONB query performance ceiling**: While GIN indexes help, deeply nested JSONB queries are slower than equivalent relational joins. If a JSONB field is queried intensively, it should be promoted to a relational column.
- **JSONB schema drift**: Without application-layer validation, JSONB columns can accumulate inconsistent data over time. Different schema check records might have differently structured `change_summary` payloads if validation is not enforced.
- **Kafka operational overhead**: Kafka (or NATS) as the bridge between PostgreSQL and ClickHouse adds infrastructure complexity. For small deployments, this can be avoided by using direct ClickHouse inserts, but that sacrifices durability guarantees.
- **Testing complexity**: Integration tests must cover both PostgreSQL and ClickHouse query paths, and test fixtures must populate both databases.

---

## Technology Recommendations

| Component | Recommendation |
|-----------|---------------|
| **Transactional DB** | PostgreSQL 16+ |
| **Analytics DB** | ClickHouse (self-hosted or ClickHouse Cloud) |
| **Object Storage** | S3-compatible (MinIO for self-hosted, AWS S3 / GCS for cloud) |
| **Message Broker** | Kafka (for production) or NATS JetStream (for simpler deployments) |
| **ORM / Query Builder** | Drizzle ORM (PostgreSQL); @clickhouse/client (ClickHouse) |
| **JSONB Validation** | Zod schemas in the application layer, enforced on write |
| **Caching** | Redis for hot schema lookups (CDN access token -> SDL) |
| **Search** | PostgreSQL tsvector + GIN for schema documentation; ClickHouse for analytics exploration |

---

## Migration and Scaling Considerations

1. **Start with PostgreSQL only**: For the MVP, store everything in PostgreSQL including basic usage analytics in the `audit_log` or a simple `usage_daily` table. Add ClickHouse when analytics volume justifies the operational cost (typically >10M operations/month).

2. **JSONB to relational promotion**: Monitor which JSONB fields are queried most frequently. If a field like `change_summary.breaking` is in every dashboard query, promote it to a dedicated relational column with a NOT NULL constraint. The JSONB column retains the full detail.

3. **JSONB schema versioning**: Include a `_schema_version` key in JSONB payloads to track structural changes. Application code can handle multiple versions gracefully:
   ```json
   {"_schema_version": 2, "total_changes": 12, "breaking": 2, ...}
   ```

4. **ClickHouse scaling**: ClickHouse scales horizontally via sharding. Partition by `toYYYYMM(timestamp)` to enable efficient time-range queries and TTL-based data expiration.

5. **SDL storage tier**: For very large registries (>100K schema versions), move the `schema_documents.sdl` content to S3 and store only the hash and S3 key in PostgreSQL. The SDL is fetched from S3 on demand and cached in Redis.

6. **Multi-tenant partitioning**: Use PostgreSQL declarative partitioning on `org_id` for the `audit_log` and `schema_checks` tables if a single organisation generates disproportionate volume.

7. **Zero-downtime migrations**: JSONB columns allow additive changes without DDL locks. For relational column additions, use `ALTER TABLE ... ADD COLUMN ... DEFAULT ...` (non-blocking in PostgreSQL 11+).

8. **Backup strategy**: PostgreSQL WAL archiving + pg_basebackup for PITR; ClickHouse backup to S3 with `BACKUP TABLE ... TO S3(...)` syntax; separate backup schedules for each database.

---

## When to Choose This Approach

Choose the hybrid relational + JSONB + ClickHouse model when:

- You want a **production-proven architecture** that mirrors what the market leaders use
- Your platform must handle **both transactional schema management and high-volume analytics**
- You need **schema flexibility** for rapidly evolving features (AI annotations, custom lint rules, federation metadata) without constant migrations
- You want to **start simple** (PostgreSQL only) with a **clear scale-out path** (add ClickHouse later)
- The team is comfortable operating **multiple data stores** or plans to use managed services

This is the **recommended approach** for a production-grade GraphQL schema management platform. It balances pragmatism, proven patterns, and scalability.
