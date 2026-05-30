# Data Model Suggestion 1: Normalized Relational (PostgreSQL)

> Project: GraphQL Schema Management (Candidate #283)
> Approach: Traditional normalized relational database with PostgreSQL

---

## Summary

This approach uses a fully normalized relational schema in PostgreSQL, modelling every entity -- organisations, projects, subgraphs, schema versions, breaking-change checks, usage analytics, governance policies, and user access -- as discrete tables with foreign-key relationships. This is the proven pattern used by production schema registries such as the open-source `graphql-schema-registry` (Pipedrive/tot-ra) and the core transactional layer of GraphQL Hive. It prioritises data integrity, ACID guarantees, and straightforward querying over flexibility.

---

## Key Entities and Relationships

### Entity-Relationship Overview

```
Organisation ──< Project ──< Target ──< SchemaVersion
                    │            │            │
                    │            │            ├──< SchemaCheck
                    │            │            │        └──< BreakingChange
                    │            │            │
                    │            │            └──< SchemaComposition
                    │            │
                    │            └──< OperationCollection
                    │                      └──< Operation
                    │
                    └──< Member ──> User
                           └──> Role
```

### Core Tables

```sql
-- =============================================
-- MULTI-TENANCY & ACCESS CONTROL
-- =============================================

CREATE TABLE organisations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(128) NOT NULL UNIQUE,
    plan            VARCHAR(50) NOT NULL DEFAULT 'free',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           VARCHAR(320) NOT NULL UNIQUE,
    display_name    VARCHAR(255),
    oidc_subject    VARCHAR(512),          -- OpenID Connect subject claim
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE roles (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    name            VARCHAR(100) NOT NULL, -- e.g. 'admin', 'developer', 'viewer'
    permissions     TEXT[] NOT NULL DEFAULT '{}',
    UNIQUE (org_id, name)
);

CREATE TABLE members (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    user_id         UUID NOT NULL REFERENCES users(id),
    role_id         UUID NOT NULL REFERENCES roles(id),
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
    project_type    VARCHAR(50) NOT NULL DEFAULT 'single',  -- 'single', 'federation', 'stitching'
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (org_id, slug)
);

CREATE TABLE targets (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id),
    name            VARCHAR(255) NOT NULL,        -- e.g. 'production', 'staging', 'development'
    slug            VARCHAR(128) NOT NULL,
    base_schema     TEXT,                          -- optional base SDL for extending
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (project_id, slug)
);

-- =============================================
-- SCHEMA REGISTRY & VERSIONING
-- =============================================

CREATE TABLE services (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    target_id       UUID NOT NULL REFERENCES targets(id),
    name            VARCHAR(255) NOT NULL,         -- subgraph service name
    url             VARCHAR(2048),                 -- subgraph routing URL
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (target_id, name)
);

CREATE TABLE schema_versions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    target_id       UUID NOT NULL REFERENCES targets(id),
    service_id      UUID REFERENCES services(id),  -- NULL for monolithic schemas
    version_number  INTEGER NOT NULL,
    sdl             TEXT NOT NULL,                  -- the GraphQL SDL text
    sdl_hash        VARCHAR(64) NOT NULL,           -- SHA-256 of the SDL for dedup
    supergraph_sdl  TEXT,                            -- composed supergraph (federation only)
    is_composable   BOOLEAN NOT NULL DEFAULT true,
    commit_sha      VARCHAR(40),                    -- git commit that triggered this publish
    published_by    UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_schema_versions_target
    ON schema_versions(target_id, version_number DESC);

CREATE INDEX idx_schema_versions_hash
    ON schema_versions(sdl_hash);

-- =============================================
-- CHANGE DETECTION & VALIDATION
-- =============================================

CREATE TABLE schema_checks (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    target_id       UUID NOT NULL REFERENCES targets(id),
    service_id      UUID REFERENCES services(id),
    proposed_sdl    TEXT NOT NULL,
    base_version_id UUID REFERENCES schema_versions(id),
    status          VARCHAR(20) NOT NULL DEFAULT 'pending',  -- 'pending','passed','failed','approved'
    is_breaking     BOOLEAN NOT NULL DEFAULT false,
    commit_sha      VARCHAR(40),
    pull_request    VARCHAR(2048),              -- PR URL for linking
    triggered_by    UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at    TIMESTAMPTZ
);

CREATE TABLE breaking_changes (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    check_id        UUID NOT NULL REFERENCES schema_checks(id) ON DELETE CASCADE,
    change_type     VARCHAR(50) NOT NULL,       -- 'FIELD_REMOVED', 'TYPE_CHANGED', etc.
    severity        VARCHAR(20) NOT NULL DEFAULT 'breaking', -- 'breaking','dangerous','safe'
    path            VARCHAR(1024) NOT NULL,     -- e.g. 'Query.user.email'
    message         TEXT NOT NULL,
    is_safe_override BOOLEAN NOT NULL DEFAULT false,
    usage_count     BIGINT DEFAULT 0,           -- operations using this field in the window
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_breaking_changes_check
    ON breaking_changes(check_id);

-- =============================================
-- GOVERNANCE & LINTING
-- =============================================

CREATE TABLE lint_rules (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id),
    rule_name       VARCHAR(255) NOT NULL,       -- e.g. 'require-description', 'naming-convention'
    severity        VARCHAR(20) NOT NULL DEFAULT 'warning',
    config          JSONB NOT NULL DEFAULT '{}',
    is_enabled      BOOLEAN NOT NULL DEFAULT true,
    UNIQUE (project_id, rule_name)
);

CREATE TABLE governance_policies (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id),
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    policy_type     VARCHAR(50) NOT NULL,        -- 'approval_required', 'auto_reject', 'notify'
    conditions      JSONB NOT NULL DEFAULT '{}', -- conditions under which the policy triggers
    is_enabled      BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- =============================================
-- USAGE ANALYTICS (RELATIONAL APPROACH)
-- =============================================

CREATE TABLE operation_collections (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    target_id       UUID NOT NULL REFERENCES targets(id),
    name            VARCHAR(255),
    hash            VARCHAR(64) NOT NULL,        -- hash of the operation body
    body            TEXT NOT NULL,                -- the GraphQL operation document
    operation_type  VARCHAR(20) NOT NULL,         -- 'query', 'mutation', 'subscription'
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (target_id, hash)
);

CREATE TABLE schema_usage_daily (
    id              BIGSERIAL PRIMARY KEY,
    target_id       UUID NOT NULL REFERENCES targets(id),
    coordinate      VARCHAR(1024) NOT NULL,      -- schema coordinate e.g. 'User.email'
    client_name     VARCHAR(255),
    client_version  VARCHAR(128),
    date            DATE NOT NULL,
    total_requests  BIGINT NOT NULL DEFAULT 0,
    UNIQUE (target_id, coordinate, client_name, client_version, date)
);

CREATE INDEX idx_schema_usage_daily_lookup
    ON schema_usage_daily(target_id, coordinate, date);

-- =============================================
-- PERSISTED QUERIES / APQ
-- =============================================

CREATE TABLE persisted_queries (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    target_id       UUID NOT NULL REFERENCES targets(id),
    query_hash      VARCHAR(64) NOT NULL,
    query_body      TEXT NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (target_id, query_hash)
);

-- =============================================
-- API TOKENS
-- =============================================

CREATE TABLE api_tokens (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    target_id       UUID REFERENCES targets(id),   -- NULL = org-scoped
    name            VARCHAR(255) NOT NULL,
    token_hash      VARCHAR(128) NOT NULL UNIQUE,   -- bcrypt/argon2 hash of token
    scopes          TEXT[] NOT NULL DEFAULT '{}',    -- e.g. '{schema:publish,schema:check}'
    last_used_at    TIMESTAMPTZ,
    expires_at      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Pros and Cons

### Pros

- **Data integrity**: Foreign keys, unique constraints, and ACID transactions guarantee consistency across all entities. A schema check always references a valid target and version.
- **Mature tooling**: PostgreSQL has decades of operational tooling, monitoring (pg_stat_statements, pgBouncer), backup, and replication solutions. Knex, Prisma, Drizzle, and TypeORM all support it natively.
- **Query flexibility**: Complex joins across organisations, projects, schemas, checks, and usage data can be expressed in standard SQL without requiring specialised query languages.
- **Proven at scale**: GraphQL Hive uses PostgreSQL for its entire transactional layer; the `graphql-schema-registry` project demonstrates this pattern in production for federated gateways.
- **Schema migration ecosystem**: Tools like Knex migrations, Flyway, and Liquibase provide reliable schema evolution with rollback support.
- **Strong indexing**: B-tree, GIN, and partial indexes support efficient lookups on schema hashes, coordinates, and time-range queries.

### Cons

- **Analytics bottleneck**: High-volume usage analytics (billions of operations per month, as GraphQL Hive reports) will strain PostgreSQL. Aggregation queries on `schema_usage_daily` become slow at scale. GraphQL Hive moved this workload to ClickHouse for exactly this reason.
- **Schema rigidity**: Adding new entity types or metadata fields requires DDL migrations and deployments. For example, adding AI-generated migration guides to breaking changes means altering the `breaking_changes` table.
- **SDL storage inefficiency**: Storing full SDL text in every `schema_versions` row leads to significant duplication. Content-addressable storage (by hash) with deduplication would reduce this but adds complexity.
- **Graph traversal cost**: Querying "which types reference this type?" or "what is the dependency chain of this field?" requires recursive CTEs or multiple joins, which are expensive compared to native graph queries.
- **Horizontal scaling limits**: PostgreSQL scales vertically well but horizontal sharding (e.g. by organisation) requires Citus or manual partitioning, adding operational burden.

---

## Technology Recommendations

| Component | Recommendation |
|-----------|---------------|
| **Database** | PostgreSQL 16+ (for improved JSON performance and logical replication) |
| **ORM / Query Builder** | Drizzle ORM or Knex.js (TypeScript-native, migration support) |
| **Connection pooling** | PgBouncer or Supavisor |
| **Migrations** | Drizzle Kit or Knex migrations |
| **Full-text search** | PostgreSQL tsvector for schema documentation search |
| **Backup** | pg_basebackup + WAL archiving for PITR |
| **Monitoring** | pg_stat_statements + Prometheus exporter |

---

## Migration and Scaling Considerations

1. **Initial deployment**: A single PostgreSQL instance handles all workloads comfortably up to ~100 organisations and ~10,000 schema versions. This is sufficient for early adoption.

2. **Read replicas**: As query volume grows, add streaming read replicas for the dashboard and analytics queries while keeping writes on the primary.

3. **Analytics offload**: Once usage analytics exceed what PostgreSQL handles efficiently (typically >100M rows in `schema_usage_daily`), migrate the analytics tables to ClickHouse or TimescaleDB. This is the exact path GraphQL Hive followed.

4. **Partitioning**: Partition `schema_usage_daily` by month and `schema_checks` by quarter using PostgreSQL declarative partitioning to keep query performance stable as data accumulates.

5. **Multi-tenant isolation**: Use Row-Level Security (RLS) policies keyed on `org_id` for tenant isolation without separate databases.

6. **SDL deduplication**: Introduce a content-addressable `schema_documents` table keyed by `sdl_hash`, with `schema_versions` referencing it by hash rather than storing inline SDL. This reduces storage by 60-80% in registries with frequent minor edits.

7. **Connection management**: At >500 concurrent connections, deploy PgBouncer in transaction pooling mode to avoid PostgreSQL's per-connection memory overhead.

---

## When to Choose This Approach

Choose the normalized relational model when:

- You want the simplest, most well-understood data layer with minimal operational overhead
- Your team has strong PostgreSQL expertise
- Usage analytics volumes are moderate (< 100M operations/month)
- You plan to add a dedicated analytics store (ClickHouse) later as a targeted optimisation
- You value data integrity and ACID guarantees above all else

This is the recommended starting point for an MVP, with a clear upgrade path to a hybrid model (Suggestion 3) or analytics offload as the platform scales.
