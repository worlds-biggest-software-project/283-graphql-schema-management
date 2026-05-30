# GraphQL Schema Management — Phased Development Plan

> Project: 283-graphql-schema-management · Created: 2026-05-30
> Purpose: Provide sufficient detail for Claude Code (Opus) to implement each phase end-to-end.

This plan synthesises `research.md`, `features.md`, `standards.md`, `README.md`, and the four data-model suggestions. It adopts **Data Model Suggestion 3 (Hybrid Relational + JSONB + ClickHouse)** as the primary data architecture — the production-proven pattern used by GraphQL Hive and WunderGraph Cosmo — and incorporates the `type_references` relational-traversal fallback from **Suggestion 4** for impact analysis, deferring a dedicated graph layer.

The product is an open, self-hostable, AI-native GraphQL schema registry and breaking-change detector targeting platform teams, API governance leads, and backend engineers running federated GraphQL at scale — an Apollo GraphOS alternative without enterprise SaaS pricing or vendor lock-in.

---

## Technology Decisions

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Language (backend) | TypeScript (Node.js 22 LTS) | The entire GraphQL tooling ecosystem this project depends on — `graphql-js` (reference parser/validator), `@graphql-inspector/core` (diffing), `@apollo/composition` (Federation v2 composition), `@graphql-tools/*`, `@graphql-codegen/*` — is TypeScript-native. Matches Hive, Cosmo, and Inspector. Avoids cross-language SDL parsing inconsistencies. |
| API framework | Fastify 5 + Mercurius (GraphQL) | Fastify is high-throughput with first-class TypeScript and JSON-Schema validation (RFC 8259 / JSON Schema 2020-12). Mercurius provides the native GraphQL management API; REST control endpoints are documented with OpenAPI 3.1. Mirrors competitors that expose a GraphQL platform API with introspection. |
| Transactional DB | PostgreSQL 16 | ACID core for orgs/projects/targets/versions; JSONB for evolving metadata (lint configs, policy conditions, AI annotations, federation metadata) without DDL churn (Suggestion 3). GIN indexes on JSONB. Content-addressable SDL dedup. |
| Analytics DB | ClickHouse 24+ | High-volume, high-cardinality operation usage analytics that would overwhelm PostgreSQL. Powers conditional breaking-change detection (real-traffic field usage). The path Hive followed. Optional for MVP (Phase 8). |
| ORM / migrations | Drizzle ORM + Drizzle Kit | TypeScript-native schema definition, typed queries, non-blocking additive migrations. `@clickhouse/client` for analytics. |
| Cache / queue | Redis 7 (cache) + BullMQ (jobs) | Hot SDL/token lookups in Redis; async work (composition, AI calls, usage ingestion, webhook delivery) on BullMQ queues backed by Redis. Avoids Kafka complexity at MVP scale. |
| Object storage | S3-compatible (MinIO self-hosted / S3 cloud) | Large SDL artefacts and supergraph documents beyond PostgreSQL inline storage threshold. |
| GraphQL engine | `graphql` (graphql-js) 16+ | Canonical reference implementation of the GraphQL Specification (Oct 2021) for SDL parsing, AST, validation. |
| Schema diffing | `@graphql-inspector/core` | Proven breaking/dangerous/safe change classification; extended with conditional (usage-aware) reclassification. |
| Federation | `@apollo/composition` + `@apollo/federation-internals` | Open-source Federation v2 supergraph composition (`@key`, `@shareable`, `@requires`, `@provides`, `@external`, `@link`). |
| Linting | `@graphql-eslint/eslint-plugin` rule set, wrapped | Existing GraphQL lint rules; custom rules layered on top, configured via JSONB rule sets. |
| LLM integration | Provider-abstracted client (OpenAI / Anthropic / local via env) | AI risk classification, migration guides, plain-English PR summaries, design suggestions, semantic-drift detection. Pluggable so self-hosters choose their provider. |
| AuthN/AuthZ | OAuth 2.1 (PKCE) + OIDC for SSO; hashed API tokens | Standards-aligned (standards.md): CLI/CI auth via API tokens (argon2-hashed), dashboard SSO via OIDC. RBAC via roles + JSONB permission overrides. |
| Frontend | Next.js 15 (App Router) + React + Tailwind + shadcn/ui | Server-rendered dashboard: schema explorer, diff viewer, check results, usage analytics, governance. Cytoscape.js for dependency/impact graph visualisation. |
| CLI | `gqlsm` — Node CLI built with `clipanion` | Schema publish/check/fetch, operations registration, CI integration. Mirrors Rover/`hive`/`wgc` ergonomics. |
| MCP server | `@modelcontextprotocol/sdk` | First-class MCP server (standards.md) so AI agents can introspect the registry, query field usage, and assess breaking-change risk during development. |
| Output formats | SARIF 2.1.0 (check findings for CI), JUnit XML | SARIF for GitHub code-scanning ingestion of schema-check findings; JUnit for generic CI test reporters. |
| Observability | OpenTelemetry SDK | OTel semantic conventions for GraphQL (`graphql.operation.name`, `graphql.operation.type`); resolver tracing, schema-version correlation. |
| Testing | Vitest (unit/integration) + Playwright (dashboard e2e) | Fast TS-native test runner; Testcontainers for real Postgres/ClickHouse/Redis integration tests. |
| Quality tools | ESLint + Prettier + `tsc --noEmit` | Lint, format, strict type-check gates. |
| Packaging | pnpm workspaces (monorepo) | Shared `core` package across API, CLI, MCP server, and dashboard. |
| Containerisation | Docker + docker-compose | Self-hostable per README deployment posture; compose bundles Postgres, Redis, ClickHouse, MinIO, API, dashboard. |

### Project Structure

```
graphql-schema-management/
├── package.json                 # pnpm workspace root
├── pnpm-workspace.yaml
├── tsconfig.base.json
├── docker-compose.yml           # postgres, redis, clickhouse, minio, api, dashboard
├── Dockerfile.api
├── Dockerfile.dashboard
├── .env.example
├── packages/
│   ├── core/                    # framework-agnostic domain logic (no HTTP)
│   │   ├── src/
│   │   │   ├── sdl/             # parse, normalise, hash, coordinate extraction
│   │   │   ├── diff/            # change detection, severity classification
│   │   │   ├── conditional/    # usage-aware reclassification
│   │   │   ├── compose/         # federation v2 composition wrapper
│   │   │   ├── lint/            # lint engine + built-in rules
│   │   │   ├── impact/          # type_references graph + traversal
│   │   │   ├── ai/              # LLM client + prompt templates
│   │   │   ├── sarif/           # SARIF 2.1.0 emitter
│   │   │   └── types.ts
│   │   └── tests/
│   ├── db/                      # Drizzle schema, migrations, repositories
│   │   ├── src/
│   │   │   ├── schema/          # pg tables (Drizzle)
│   │   │   ├── clickhouse/      # CH table DDL + client
│   │   │   ├── repositories/
│   │   │   └── migrate.ts
│   │   └── drizzle/             # generated migrations
│   ├── api/                     # Fastify + Mercurius server
│   │   ├── src/
│   │   │   ├── graphql/         # schema (SDL), resolvers
│   │   │   ├── rest/            # OpenAPI control endpoints (publish/check)
│   │   │   ├── auth/            # OAuth2.1/OIDC, token middleware, RBAC
│   │   │   ├── jobs/            # BullMQ workers
│   │   │   ├── webhooks/        # CI/Slack delivery
│   │   │   ├── otel.ts
│   │   │   └── server.ts
│   │   └── tests/
│   ├── cli/                     # gqlsm CLI
│   │   ├── src/commands/
│   │   └── tests/
│   ├── mcp/                     # MCP server exposing registry tools
│   │   └── src/
│   └── dashboard/               # Next.js app
│       ├── app/
│       ├── components/
│       └── tests/
└── docs/
    ├── openapi.yaml             # generated OpenAPI 3.1 control API spec
    └── conditional-breaking-change-spec.md
```

The `core` package is pure logic with no I/O, so every algorithm (diffing, composition, linting, impact) is unit-testable in isolation and reused across API, CLI, and MCP.

---

## Phase 1: Foundation & SDL Core

### Purpose
Establish the monorepo, tooling, and the foundational SDL primitives every other phase depends on: parsing GraphQL SDL against the specification, normalising it, computing a content-addressable hash, and extracting schema coordinates. Nothing downstream (diffing, linting, composition, usage mapping) works without these. This phase ships no user-facing surface but produces a fully tested `core` SDL module.

### Tasks

#### 1.1 — Monorepo & tooling scaffold

**What**: Create the pnpm workspace with `core`, `db`, `api`, `cli`, `mcp`, `dashboard` packages, shared `tsconfig.base.json`, ESLint/Prettier, Vitest, and a base `docker-compose.yml` with Postgres/Redis.

**Design**:
- `pnpm-workspace.yaml` lists `packages/*`.
- Root scripts: `build` (tsc project refs), `test` (vitest run), `lint` (eslint), `typecheck` (tsc --noEmit), `format`.
- `tsconfig.base.json`: `"strict": true`, `"target": "ES2022"`, `"module": "NodeNext"`, `"composite": true`.
- `.env.example` enumerates every env var with defaults:
  ```
  PORT=4000
  DATABASE_URL=postgres://gqlsm:gqlsm@localhost:5432/gqlsm
  REDIS_URL=redis://localhost:6379
  CLICKHOUSE_URL=http://localhost:8123          # optional, Phase 8
  S3_ENDPOINT=http://localhost:9000             # optional
  S3_BUCKET=gqlsm
  JWT_SECRET=change-me
  OIDC_ISSUER=                                  # optional SSO
  AI_PROVIDER=disabled                          # disabled|openai|anthropic
  AI_API_KEY=
  AI_MODEL=
  SDL_INLINE_MAX_BYTES=262144                   # >this goes to S3
  ```
- `docker-compose.yml` services: `postgres:16`, `redis:7`, with healthchecks and named volumes.

**Testing**:
- `Unit: pnpm typecheck` exits 0 on a clean checkout.
- `Unit: pnpm lint` exits 0.
- `Integration: docker compose up postgres redis` → both containers reach healthy state (CI smoke test).

#### 1.2 — SDL parse, normalise, and hash

**What**: A `core/sdl` module that parses SDL into a `GraphQLSchema`/AST, normalises it deterministically, and produces a stable SHA-256 hash for deduplication.

**Design**:
```typescript
import { DocumentNode } from 'graphql';

export interface ParsedSDL {
  ast: DocumentNode;            // from graphql parse()
  normalisedSDL: string;       // canonical print: sorted types/fields, stripped comments
  sdlHash: string;             // 'sha256:' + hex over normalisedSDL
  sizeBytes: number;
}

export class SDLParseError extends Error {
  constructor(message: string, public locations?: { line: number; column: number }[]) { super(message); }
}

// Parses, validates it is a valid type system document, normalises, hashes.
export function parseSDL(sdl: string): ParsedSDL;

// Deterministic canonicalisation: parse → build schema → sort type/field/arg
// definitions alphabetically → printSchema → strip blank lines.
export function normaliseSDL(sdl: string): string;
```
Normalisation rules: alphabetical ordering of type definitions, fields within a type, arguments within a field, and enum values; preserve descriptions; preserve directive order (directives are semantically ordered); strip leading/trailing whitespace. The hash is computed over the normalised form so cosmetic reformatting does not create new versions.

**Testing**:
- `Unit: valid SDL → ParsedSDL with non-empty hash, sizeBytes matches byte length`.
- `Unit: two SDLs differing only in field order / whitespace → identical sdlHash`.
- `Unit: syntactically invalid SDL → SDLParseError with line/column`.
- `Unit: SDL with a Federation @key directive → parses without error` (directive definitions auto-injected).
- `Unit: empty string → SDLParseError`.

#### 1.3 — Schema coordinate extraction

**What**: Extract the full set of GraphQL schema coordinates (`Type`, `Type.field`, `Type.field(arg:)`, enum values) from a parsed schema, used by usage analytics and conditional breaking-change detection.

**Design**:
```typescript
export type Coordinate = string; // e.g. 'User', 'User.email', 'Query.user(id:)', 'Role.ADMIN'

export interface CoordinateInfo {
  coordinate: Coordinate;
  kind: 'TYPE' | 'FIELD' | 'ARGUMENT' | 'ENUM_VALUE' | 'INPUT_FIELD';
  typeName: string;
  isDeprecated: boolean;
}

export function extractCoordinates(sdl: string | ParsedSDL): CoordinateInfo[];

// Maps a parsed client operation document to the coordinates it touches,
// resolving the selection set against the schema.
export function coordinatesForOperation(operationDoc: string, schemaSDL: string): Coordinate[];
```

**Testing**:
- `Unit: schema with type User { id email } → coordinates include User, User.id, User.email`.
- `Unit: field with arguments Query.user(id: ID!) → includes Query.user and Query.user(id:)`.
- `Unit: enum Role { ADMIN USER } → includes Role.ADMIN, Role.USER`.
- `Unit: operation { user(id:"1"){ email } } against schema → coordinates [Query.user, Query.user(id:), User.email]`.
- `Unit: operation referencing a field absent from schema → throws / reports unknown coordinate`.

---

## Phase 2: Persistence Layer

### Purpose
Implement the PostgreSQL data model (Suggestion 3 hybrid relational + JSONB) and the repository layer that all services use. This phase makes schemas, versions, checks, orgs, and tokens durable. It includes content-addressable SDL storage with deduplication and the `type_references` table that powers impact analysis (Suggestion 4 fallback). After this phase, the domain entities exist and are queryable.

### Tasks

#### 2.1 — Core relational + JSONB schema (Drizzle)

**What**: Define all PostgreSQL tables from Suggestion 3 in Drizzle and generate the initial migration.

**Design**: Tables (Drizzle definitions mirroring the SQL DDL in `data-model-suggestion-3.md`): `organisations`, `users`, `members`, `projects`, `targets`, `services`, `schema_documents` (content-addressable, PK `sdl_hash`), `schema_versions` (FK → `schema_documents.sdl_hash`, `federation_meta` JSONB, `ai_annotations` JSONB), `schema_checks` (`change_summary`, `ai_migration_guide`, `lint_results` JSONB), `governance_policies`, `lint_rule_sets`, `clients`, `persisted_queries` (`coordinates` JSONB + GIN), `api_tokens` (argon2 `token_hash`, `scopes` JSONB), `audit_log` (append-only).

Add the impact-analysis support table from Suggestion 4:
```sql
CREATE TABLE type_references (
  schema_version_id UUID NOT NULL REFERENCES schema_versions(id) ON DELETE CASCADE,
  source_type       VARCHAR(255) NOT NULL,
  target_type       VARCHAR(255) NOT NULL,
  reference_kind    VARCHAR(50)  NOT NULL,  -- 'field_return','field_argument','implements','union_member','input_field'
  field_name        VARCHAR(255),
  PRIMARY KEY (schema_version_id, source_type, target_type, reference_kind, field_name)
);
CREATE INDEX idx_type_references_source ON type_references(schema_version_id, source_type);
CREATE INDEX idx_type_references_target ON type_references(schema_version_id, target_type);
```
Enums encoded as `varchar` + Drizzle TS union types. GIN indexes on `schema_checks.change_summary`, `persisted_queries.coordinates`, `schema_versions.federation_meta`.

**Testing**:
- `Integration (Testcontainers Postgres): run migration → all tables present, FKs enforced`.
- `Integration: insert schema_version referencing non-existent sdl_hash → FK violation`.
- `Integration: duplicate (org_id, slug) project → unique violation`.

#### 2.2 — SDL storage with deduplication

**What**: A repository that stores SDL by content hash, inlining small documents and offloading large ones to S3.

**Design**:
```typescript
export interface SDLStore {
  // Idempotent: if hash exists, returns existing reference without re-writing.
  put(normalisedSDL: string): Promise<{ sdlHash: string; storage: 'inline' | 's3' }>;
  get(sdlHash: string): Promise<string>;            // throws NotFound if absent
}
```
Documents ≤ `SDL_INLINE_MAX_BYTES` are stored in `schema_documents.sdl`; larger ones store an S3 key in a `s3_key` column with `sdl` NULL. `get` transparently fetches from S3 and caches in Redis (`sdl:{hash}`, TTL 1h).

**Testing**:
- `Integration: put same SDL twice → single row, second call returns same hash, no duplicate insert`.
- `Integration: put 300KB SDL with inline max 256KB → stored in S3 (MinIO container), get returns identical bytes`.
- `Unit (mocked S3+Redis): get caches result, second get does not hit S3`.

#### 2.3 — Repository layer & audit logging

**What**: Typed repositories for each aggregate (`OrgRepo`, `ProjectRepo`, `TargetRepo`, `SchemaVersionRepo`, `CheckRepo`, `TokenRepo`) plus an `AuditLogger` that records every state change.

**Design**:
```typescript
export interface SchemaVersionRepo {
  create(input: NewSchemaVersion): Promise<SchemaVersion>;       // assigns next version_number per (target, service)
  latest(targetId: string, serviceId?: string): Promise<SchemaVersion | null>;
  byVersion(targetId: string, n: number): Promise<SchemaVersion | null>;
  history(targetId: string, opts: { limit: number; cursor?: string }): Promise<Page<SchemaVersion>>;
}
export interface AuditLogger {
  record(e: { orgId: string; targetId?: string; actorId?: string; action: string;
              resourceType: string; resourceId?: string; detail?: object; ip?: string }): Promise<void>;
}
```
`version_number` is allocated transactionally (`SELECT max ... FOR UPDATE` or a per-target sequence) to prevent races between concurrent publishes.

**Testing**:
- `Integration: two concurrent create() on same target → version numbers 1 and 2, no collision`.
- `Integration: history() paginates with stable cursor ordering (version_number DESC)`.
- `Integration: every repo write produces a corresponding audit_log row`.

---

## Phase 3: Schema Diffing & Breaking-Change Detection

### Purpose
This is the heart of the product. Implement structural diffing of two SDLs, classify each change as breaking / dangerous / safe (mapping to SemVer major/minor per standards.md), and emit findings in a structured form and as SARIF 2.1.0 for CI ingestion. After this phase, the core safety guarantee — "this change will break clients" — exists and is testable independently of any registry or transport.

### Tasks

#### 3.1 — Structural schema diff

**What**: Compute the set of changes between a base SDL and a proposed SDL.

**Design**: Wrap `@graphql-inspector/core` `diff()` and normalise its output into a stable internal type:
```typescript
export type ChangeSeverity = 'BREAKING' | 'DANGEROUS' | 'SAFE';
export type ChangeType =
  | 'FIELD_REMOVED' | 'FIELD_ADDED' | 'FIELD_TYPE_CHANGED'
  | 'TYPE_REMOVED' | 'TYPE_ADDED' | 'TYPE_KIND_CHANGED'
  | 'ARG_REMOVED' | 'ARG_ADDED' | 'ARG_TYPE_CHANGED' | 'ARG_DEFAULT_CHANGED'
  | 'ENUM_VALUE_REMOVED' | 'ENUM_VALUE_ADDED'
  | 'FIELD_DEPRECATED' | 'NULLABILITY_CHANGED' | 'DIRECTIVE_REMOVED' /* ... */;

export interface SchemaChange {
  type: ChangeType;
  severity: ChangeSeverity;       // criticality before usage-aware reclassification
  path: Coordinate;               // e.g. 'User.email'
  message: string;
  meta?: Record<string, unknown>; // old/new type, default values, etc.
}

export interface DiffResult {
  changes: SchemaChange[];
  counts: { breaking: number; dangerous: number; safe: number };
  isBreaking: boolean;
}

export function diffSchemas(baseSDL: string, proposedSDL: string): DiffResult;
```
Default severity mapping follows the GraphQL spec's breaking-change semantics: removing/renaming a field or type, making an output field nullable→non-null on input, narrowing a type, removing an enum value = BREAKING; adding a non-null argument without default, deprecations = DANGEROUS; additive changes = SAFE.

**Testing**:
- `Unit: remove field User.email → FIELD_REMOVED, BREAKING, path 'User.email'`.
- `Unit: add field User.phone → FIELD_ADDED, SAFE`.
- `Unit: change User.age Int → String → FIELD_TYPE_CHANGED, BREAKING`.
- `Unit: add non-null arg without default → DANGEROUS`.
- `Unit: identical schemas → empty changes, isBreaking false`.
- `Fixture: base/proposed SDL pair files → DiffResult matches committed snapshot`.

#### 3.2 — SARIF 2.1.0 and JUnit emitters

**What**: Render a `DiffResult` (and lint results, Phase 6) as SARIF 2.1.0 and JUnit XML for CI consumption.

**Design**:
```typescript
export function toSarif(result: DiffResult, ctx: { schemaUri: string }): SarifLog;  // SARIF 2.1.0
export function toJUnit(result: DiffResult): string;                                 // JUnit XML
```
Each `SchemaChange` becomes a SARIF `result` with `ruleId` = `ChangeType`, `level` mapped (BREAKING→`error`, DANGEROUS→`warning`, SAFE→`note`), `locations[].physicalLocation.artifactLocation.uri` = schema URI, and the coordinate in `message`. The SARIF `tool.driver` reports `gqlsm`.

**Testing**:
- `Unit: DiffResult with 1 breaking change → SARIF validates against the SARIF 2.1.0 JSON Schema, level 'error'`.
- `Unit: empty DiffResult → valid SARIF with zero results`.
- `Unit: JUnit output → one <testcase> per change, <failure> for BREAKING`.

#### 3.3 — Impact (type_references) builder & traversal

**What**: On schema parse, populate `type_references` edges; provide transitive-impact traversal answering "what depends on this type/field?".

**Design**:
```typescript
export interface TypeReference { sourceType: string; targetType: string;
  referenceKind: 'field_return'|'field_argument'|'implements'|'union_member'|'input_field'; fieldName?: string; }

export function extractTypeReferences(sdl: string): TypeReference[];

// Recursive-CTE backed (Suggestion 4 fallback) — runs in Postgres.
export interface ImpactRepo {
  transitiveDependents(schemaVersionId: string, typeName: string, maxDepth: number)
    : Promise<{ typeName: string; minDepth: number }[]>;
}
```

**Testing**:
- `Unit: type Order { items: [Product] } → reference Order→Product, kind field_return`.
- `Integration: persist refs for a 3-level schema → transitiveDependents(Address) returns User and Query at correct depths`.
- `Integration: maxDepth caps recursion (no infinite loop on circular refs)`.

---

## Phase 4: Registry API & CLI

### Purpose
Expose the registry over the network and give engineers a CLI for CI/CD. Implement schema publish (creating versions, running composition for federation), schema check (diff against the latest published version, return findings + exit code), and fetch. Authentication via hashed API tokens. After this phase the product is usable end-to-end from a terminal and pipeline — the MVP backbone.

### Tasks

#### 4.1 — Auth: API tokens & RBAC middleware

**What**: Token issuance/verification and a permission guard for the API.

**Design**:
```typescript
// Token format: 'gqlsm_' + base64url(32 random bytes). Stored argon2id-hashed.
export interface TokenService {
  issue(input: { orgId: string; targetId?: string; name: string; scopes: Scope[]; expiresAt?: Date })
    : Promise<{ token: string; id: string }>;     // plaintext returned once
  verify(token: string): Promise<AuthContext | null>;   // checks hash, expiry, updates last_used_at
}
export type Scope = 'schema:publish' | 'schema:check' | 'schema:read'
  | 'usage:write' | 'usage:read' | 'admin';
export interface AuthContext { orgId: string; targetId?: string; scopes: Scope[]; tokenId: string; }
```
Fastify `preHandler` reads `Authorization: Bearer <token>`, verifies, attaches `AuthContext`, and a `requireScope(scope)` guard rejects with 403 if absent.

**Testing**:
- `Unit: issue → verify round-trip returns matching AuthContext; plaintext never stored`.
- `Unit (mocked clock): expired token → verify returns null`.
- `Integration: request to publish without schema:publish scope → 403`.
- `Integration: invalid bearer token → 401`.

#### 4.2 — REST control API (publish / check / fetch)

**What**: OpenAPI 3.1 REST endpoints used by the CLI and CI, documented with JSON Schema 2020-12 payloads.

**Design**:
```
POST /v1/targets/:targetId/schema/publish
  body: { sdl: string, service?: string, commitSha?: string, url?: string }
  → 200 { versionNumber, sdlHash, isComposable, compositionErrors?: [] }
  Auth: schema:publish

POST /v1/targets/:targetId/schema/check
  body: { sdl: string, service?: string, commitSha?: string, pullRequest?: string }
  → 200 { checkId, status: 'passed'|'failed', isBreaking, changeSummary, sarifUrl }
  Auth: schema:check

GET  /v1/targets/:targetId/schema/latest?service=...
  → 200 { versionNumber, sdl, sdlHash, supergraphSdl? }
  Auth: schema:read
```
Publish flow: parse → normalise → `SDLStore.put` → allocate version → if `project_type='federation'`, enqueue composition job (Phase 5) and return provisional, else mark composable. Check flow: parse proposed → load latest published as base → `diffSchemas` → store `schema_checks` row with `change_summary` JSONB → generate SARIF, store in S3, return URL → status `failed` if any BREAKING change remains after conditional reclassification (Phase 8; until then, breaking = failed unless overridden by policy).

**Testing**:
- `Integration (real Postgres): publish then latest → returns published SDL and version 1`.
- `Integration: check proposing a field removal vs published base → isBreaking true, status failed, SARIF URL returned`.
- `Integration: check with only additive change → status passed`.
- `Integration: publish with malformed SDL → 400 with parse error location`.
- `Integration: republish identical SDL → same sdlHash, version still increments only if content differs (dedup)`.

#### 4.3 — `gqlsm` CLI

**What**: A CLI wrapping the control API for CI/CD, with machine-readable output.

**Design**: Commands (clipanion):
```
gqlsm login                         # device-code OAuth 2.1 (PKCE) or --token
gqlsm schema publish <file> --target <id> [--service <name>] [--commit <sha>]
gqlsm schema check   <file> --target <id> [--service <name>] [--format sarif|junit|text]
gqlsm schema fetch   --target <id> [--service <name>] [--output <file>]
gqlsm operations push <glob> --target <id>     # register client operations (Phase 8)
```
Config resolution order: CLI flag → env (`GQLSM_TOKEN`, `GQLSM_ENDPOINT`) → `~/.gqlsm/config.json`. `check` exit codes: `0` pass, `1` breaking changes, `2` usage/transport error. `--format sarif` writes SARIF to stdout/file for `github/codeql-action/upload-sarif`.

**Testing**:
- `Integration (mocked API): check returning breaking → exit code 1, findings printed`.
- `Integration (mocked API): check passing → exit code 0`.
- `Unit: config resolution prefers flag over env over file`.
- `E2E (real API container): publish a fixture schema then fetch → output equals input (normalised)`.

---

## Phase 5: Federation Composition & Async Jobs

### Purpose
Support federated supergraphs — the architectural default for orgs with >3–4 teams (research.md). Add Federation v2 composition of subgraphs into a supergraph, run it asynchronously via BullMQ, and surface composition errors on publish and check. After this phase the platform handles both monolithic and federated projects.

### Tasks

#### 5.1 — Federation v2 composition wrapper

**What**: Compose all active subgraph SDLs of a target into a supergraph, returning the supergraph SDL or composition errors.

**Design**:
```typescript
export interface SubgraphInput { name: string; sdl: string; url?: string; }
export interface CompositionResult {
  success: boolean;
  supergraphSdl?: string;
  apiSchemaSdl?: string;            // client-facing schema (directives stripped)
  errors: { code: string; message: string; subgraph?: string }[];
  hints: { code: string; message: string }[];
}
export function composeSupergraph(subgraphs: SubgraphInput[]): CompositionResult;
```
Wraps `@apollo/composition` `composeServices`. Records `federation_meta` (federation version, directives used, entity types) on the supergraph version.

**Testing**:
- `Unit: two valid subgraphs sharing a @key entity → success, supergraphSdl contains both`.
- `Unit: conflicting field types across subgraphs → success false, error with subgraph names`.
- `Unit: missing @key on referenced entity → composition error code surfaced`.
- `Fixture: known-good federation example → matches snapshot supergraph`.

#### 5.2 — BullMQ job infrastructure

**What**: A queue/worker framework for composition, AI calls, usage ingestion, and webhook delivery.

**Design**:
```typescript
export type JobType = 'compose' | 'ai-assess' | 'usage-ingest' | 'webhook-deliver';
export interface ComposeJob { targetId: string; triggeredByVersionId: string; }
// Workers register handlers; jobs retried with exponential backoff (max 5),
// dead-lettered after exhaustion. Job status persisted so API can poll.
export function enqueue<T>(type: JobType, payload: T, opts?: { jobId?: string }): Promise<string>;
```
Composition job: load active subgraphs → `composeSupergraph` → on success store supergraph as a `schema_version` with `service_id NULL` and `supergraph_hash`; on failure mark the triggering version `is_composable=false` and emit a `composition.failed` audit event + webhook.

**Testing**:
- `Integration (real Redis): enqueue compose → worker processes, supergraph version created`.
- `Integration: failing job retries then dead-letters; status reflects 'failed'`.
- `Integration: composition failure marks triggering version is_composable=false`.

#### 5.3 — Federated publish & check integration

**What**: Wire federation into publish/check so a subgraph publish triggers re-composition and a subgraph check validates composition against the rest of the graph.

**Design**: On federated publish, after storing the subgraph version, enqueue a `compose` job and return `{ composing: true, jobId }`; the CLI polls `GET /v1/jobs/:id` until terminal. On federated check, compose the proposed subgraph against the *currently published* other subgraphs and include composition errors in the check result (a composition failure makes the check fail regardless of diff severity).

**Testing**:
- `Integration: publish subgraph A then B → supergraph composes, GET latest supergraph returns composed SDL`.
- `Integration: check a subgraph change that breaks composition → status failed with composition errors`.
- `Integration: check a valid subgraph addition → passed, supergraph preview returned`.

---

## Phase 6: Linting & Governance

### Purpose
Add schema quality enforcement (linting with custom rules) and governance (approval policies, deployment safety gates). These convert the registry from a passive recorder into an active gatekeeper that enforces standards and human approval on risky changes. After this phase, organisations can codify and automate their API governance.

### Tasks

#### 6.1 — Lint engine with built-in & custom rules

**What**: A configurable linter that runs rule sets (stored as JSONB) over a schema and produces findings.

**Design**:
```typescript
export interface LintRuleConfig { name: string; severity: 'error'|'warning'|'info'; config?: Record<string, unknown>; }
export interface LintFinding { rule: string; severity: string; path: Coordinate; message: string; }
export function lintSchema(sdl: string, rules: LintRuleConfig[]): LintFinding[];
```
Built-in rules: `require-description` (types/fields), `naming-convention` (types PascalCase, fields camelCase, enums UPPER_SNAKE), `no-unused-deprecated`, `pagination-style` (connections follow cursor spec), `id-field-type` (`id` must be `ID!`), `no-trailing-deprecation-without-reason`. Custom rules registered via a `RuleRegistry`; configs come from `lint_rule_sets.rules` JSONB. Findings feed into `schema_checks.lint_results` and the SARIF emitter (Phase 3.2).

**Testing**:
- `Unit: type without description + require-description error → finding at type path, severity error`.
- `Unit: field named UserName with camelCase rule → naming finding`.
- `Unit: disabled rule → no finding`.
- `Unit: lint findings render into SARIF alongside diff results`.

#### 6.2 — Governance policies & approval gates

**What**: Evaluate governance policies against a check result to decide block / require-approval / notify.

**Design**:
```typescript
// policy.conditions JSONB, e.g. {"when":"breaking_change","severity":["BREAKING"],"requireApprovals":2}
export interface PolicyDecision { action: 'allow'|'block'|'require_approval'; requiredApprovals: number;
  reasons: string[]; notify: { channel: string; target: string }[]; }
export function evaluatePolicies(policies: GovernancePolicy[], check: CheckContext): PolicyDecision;
```
A check whose decision is `require_approval` enters `status='pending'` and cannot be the basis of a publish until approved by the required number of members with `admin`/`approve` permission. Endpoint:
```
POST /v1/checks/:checkId/approve   Auth: admin/approve scope
  → 200 { approvals: n, required: m, status }
```

**Testing**:
- `Unit: breaking change + policy requireApprovals:2 → action require_approval, requiredApprovals 2`.
- `Unit: safe change + same policy → allow`.
- `Integration: approve endpoint reaching required count → check status becomes approved`.
- `Integration: approve by user lacking permission → 403`.

#### 6.3 — Webhook & Slack notifications

**What**: Deliver governance/check/composition events to configured endpoints (CI status, Slack).

**Design**: `webhook-deliver` BullMQ job posts a signed JSON payload (HMAC-SHA256 in `X-GQLSM-Signature`) to subscriber URLs; a Slack formatter renders check results into Block Kit. Subscriptions stored in `governance_policies.actions` JSONB.

**Testing**:
- `Integration (mock HTTP sink): breaking check → webhook delivered with valid HMAC signature`.
- `Unit: Slack formatter renders breaking-change summary into Block Kit JSON`.
- `Integration: delivery failure retried via job backoff`.

---

## Phase 7: Dashboard

### Purpose
Provide the web UI for humans: schema explorer with documentation, visual diff viewer, check history, governance review, and an interactive dependency/impact graph. This is the surface that differentiates a registry from a CLI tool and serves non-engineer reviewers (API governance leads). After this phase, the platform is fully usable by all personas.

### Tasks

#### 7.1 — Auth, org/project/target navigation, schema explorer

**What**: Next.js app with OIDC login, org/project/target navigation, and a documentation-style schema explorer.

**Design**: App Router routes: `/login`, `/(app)/[org]/[project]/[target]/schema`, `/.../checks`, `/.../usage`, `/.../governance`, `/.../settings/tokens`. Server Components fetch via the GraphQL management API. Explorer renders types/fields with descriptions, deprecation badges, and links to usage. shadcn/ui components; Tailwind.

**Testing**:
- `E2E (Playwright, seeded data): log in → navigate to target → schema explorer lists types and fields`.
- `E2E: deprecated field shows deprecation badge and reason`.
- `Component: explorer renders an empty-state when no schema published`.

#### 7.2 — Diff viewer & check history

**What**: Visual side-by-side SDL diff and a check-results timeline with severity breakdown.

**Design**: Diff view consumes `DiffResult` and renders additions/removals colour-coded with severity chips (BREAKING red, DANGEROUS amber, SAFE green). Check list shows status, commit, PR link, counts; clicking a check opens its findings, lint results, and (Phase 9) AI migration guide.

**Testing**:
- `E2E: open a check with a removed field → diff highlights removal in red, severity chip 'BREAKING'`.
- `E2E: check list filters by status (failed/passed/pending)`.
- `Component: counts summary matches change_summary`.

#### 7.3 — Dependency/impact graph visualisation

**What**: Interactive graph of type dependencies for a schema version, highlighting blast radius of a selected type.

**Design**: Cytoscape.js graph built from `type_references` for the version; selecting a node calls `transitiveDependents` and highlights affected nodes/edges. Read-only; layout cached client-side.

**Testing**:
- `E2E: select Address node → User and Query nodes highlighted as dependents`.
- `Component: graph renders nodes/edges from a fixture type_references set`.

---

## Phase 8: Usage Analytics & Conditional Breaking-Change Detection

### Purpose
Implement the key competitive differentiator (research.md, standards.md): ingest real client operation traffic into ClickHouse, then reclassify theoretically-breaking changes as safe when no active client uses the affected field. This makes the safety checks accurate rather than conservative and underpins the AI risk model in Phase 9.

### Tasks

#### 8.1 — Usage ingestion API & ClickHouse store

**What**: An endpoint that accepts batched operation-usage reports and writes them to ClickHouse, plus the analytics schema.

**Design**: ClickHouse `operations` table + `field_usage_daily` materialised view per `data-model-suggestion-3.md` (MergeTree, partition by month, 90-day TTL). Ingestion:
```
POST /v1/targets/:targetId/usage    Auth: usage:write
  body: { operations: [{ hash, name, type, clientName, clientVersion, coordinates: string[], durationMs, hasErrors }] }
  → 202 (enqueues usage-ingest job)
```
The `usage-ingest` worker batches inserts into ClickHouse. The client reporter (`@gqlsm/usage`) and the `gqlsm operations push` command register persisted queries and their extracted coordinates.

**Testing**:
- `Integration (Testcontainers ClickHouse): ingest batch → field_usage_daily aggregates correct per-coordinate counts`.
- `Integration: usage:write scope enforced; usage:read required to query`.
- `Unit: coordinates extracted from a registered operation match Phase 1.3 output`.

#### 8.2 — Conditional reclassification

**What**: Downgrade a BREAKING change to SAFE/DANGEROUS when the affected coordinate has zero (or below-threshold) usage in a configurable window across active clients.

**Design**:
```typescript
export interface UsageWindow { days: number; minRequests: number; } // default {30, 1}
export interface ConditionalResult extends SchemaChange {
  effectiveSeverity: ChangeSeverity;  // possibly downgraded
  usageCount: number;
  affectedClients: string[];
  reclassified: boolean;
}
export function applyConditional(changes: SchemaChange[], usage: UsageLookup, window: UsageWindow)
  : ConditionalResult[];
```
For each BREAKING change on a coordinate, query ClickHouse usage in the window; if `usageCount < minRequests`, set `effectiveSeverity='SAFE'` and `reclassified=true`, recording the affected clients (empty). Check status uses `effectiveSeverity`. This is documented as a draft shared spec in `docs/conditional-breaking-change-spec.md` (standards.md notes no formal standard exists yet).

**Testing**:
- `Integration: removed field with zero usage in window → reclassified SAFE, check passes`.
- `Integration: removed field with 10k requests from web-app → stays BREAKING, affectedClients ['web-app']`.
- `Unit: window threshold boundary (exactly minRequests) → not reclassified`.

#### 8.3 — Usage dashboard & coverage

**What**: Dashboard views for field-level usage, client adoption, and schema coverage (unused fields).

**Design**: Usage page queries `field_usage_daily` for top/bottom coordinates, client breakdown, and time series. Coverage view lists object fields with zero `USES_FIELD`/usage in the window (Suggestion 4 query 6 semantics, computed from coordinates set minus used coordinates).

**Testing**:
- `E2E: usage page renders top-used coordinates from seeded ClickHouse`.
- `E2E: coverage view lists fields with no usage`.
- `Integration: coverage excludes fields with usage above zero`.

---

## Phase 9: AI-Native Features

### Purpose
Deliver the AI-native advantages that differentiate this platform from incumbents (README, research.md): AI risk classification grounded in real usage, auto-generated migration guides and client-update suggestions, plain-English PR impact summaries, schema-design recommendations, and semantic-drift detection across subgraphs. After this phase the product fulfils its core positioning.

### Tasks

#### 9.1 — LLM client abstraction & prompt templates

**What**: A provider-agnostic LLM client and versioned prompt templates, gated by `AI_PROVIDER`.

**Design**:
```typescript
export interface LLMClient { complete(req: { system: string; user: string; json?: boolean; maxTokens?: number })
  : Promise<{ text: string; json?: unknown }>; }
export function getLLMClient(): LLMClient | null;  // null when AI_PROVIDER=disabled
```
Prompts stored as templates with explicit input slots, e.g. risk-assessment system prompt:
```
You are a GraphQL schema-evolution risk analyst. Given a breaking change, its schema
coordinate, the affected operations, and field usage counts over the last {window} days,
classify the risk as one of: low, medium, critical. Respond as JSON:
{"risk":"low|medium|critical","rationale":"...","confidence":0.0-1.0}
Do not invent usage numbers; use only the provided data.
```
All AI features degrade gracefully to "AI disabled" when no provider is configured.

**Testing**:
- `Unit (mocked provider): complete returns parsed JSON for json:true`.
- `Unit: getLLMClient returns null when disabled; AI endpoints return 'ai_disabled' status`.

#### 9.2 — AI risk assessment & migration guides

**What**: An `ai-assess` job that, for a check with breaking changes, produces a risk level (grounded in Phase 8 usage), a migration guide, and per-client code-update suggestions.

**Design**: After a check completes, enqueue `ai-assess` with the change set + usage + affected operations. Store results in `schema_checks.ai_migration_guide` JSONB:
```jsonc
{ "summary": "Removes User.email used by 2 clients...",
  "riskLevel": "critical",
  "clientUpdates": [{ "client": "web-app", "operation": "GetUserProfile", "suggestedDiff": "..." }],
  "recommendedAction": "Deprecate first; remove after web-app migrates." }
```

**Testing**:
- `Integration (mocked LLM): breaking check with usage → ai_migration_guide populated, riskLevel present`.
- `Unit: risk prompt includes real usage counts (no fabrication path)`.
- `Integration: AI disabled → guide field stays null, check still completes`.

#### 9.3 — PR impact summaries, design suggestions & semantic-drift detection

**What**: Plain-English PR summaries for non-technical reviewers; schema-design recommendations stored in `ai_annotations`; semantic-drift detection across subgraphs via embedding similarity.

**Design**:
- PR summary: posted back to the linked PR (via Phase 6 webhook) as a comment summarising impact, risk, and recommended action in prose.
- Design suggestions: a job scores a published schema (naming, pagination, nullability) into `schema_versions.ai_annotations`.
- Semantic drift: compute embeddings of field name+description+return type across subgraphs; for cross-subgraph pairs with cosine similarity > 0.85 and differing definitions, emit a `SIMILAR_TO` finding (Suggestion 4 query 4 semantics) stored against the supergraph version.

**Testing**:
- `Integration (mocked LLM): linked PR → summary comment delivered via webhook`.
- `Unit (mocked embeddings): two subgraphs with emailAddress vs email modelling the same data → drift pair above threshold`.
- `Unit: dissimilar fields → no drift finding`.

---

## Phase 10: MCP Server, Packaging & Release

### Purpose
Ship the AI-agent integration surface (MCP server) and make the platform deployable: containerised self-host bundle, generated OpenAPI spec, OpenTelemetry wiring, and release artefacts. After this phase the platform is installable, observable, and consumable by AI coding assistants — completing the open, AI-native positioning.

### Tasks

#### 10.1 — MCP server

**What**: An MCP server exposing registry tools so AI assistants can fetch live schema context, query field usage, and assess change risk.

**Design**: `@modelcontextprotocol/sdk` server with tools:
```
get_schema(target, service?)            → latest SDL
search_schema(target, query)            → matching types/fields
get_field_usage(target, coordinate)     → usage counts (Phase 8)
assess_change(target, proposedSdl)      → diff + conditional severity + AI risk
```
Authenticates with a `schema:read`/`usage:read` token. Mirrors the `mcp-graphql-schema` capability surface noted in standards.md but backed by the live registry.

**Testing**:
- `Integration (MCP test client): get_schema returns published SDL`.
- `Integration: assess_change with a removed field → returns BREAKING with usage context`.
- `Unit: tool rejects calls lacking required scope`.

#### 10.2 — OpenAPI spec, OTel & GraphQL-over-HTTP conformance

**What**: Generate the OpenAPI 3.1 control-API spec, wire OpenTelemetry, and ensure the management GraphQL API conforms to GraphQL-over-HTTP.

**Design**: Emit `docs/openapi.yaml` from Fastify route schemas (JSON Schema 2020-12). Instrument with OTel SDK using GraphQL semantic conventions (`graphql.operation.name`, `graphql.operation.type`); export OTLP. Ensure the GraphQL endpoint honours `application/graphql-response+json`, GET/POST per the GraphQL-over-HTTP draft, and RFC 9110 status semantics.

**Testing**:
- `Unit: generated openapi.yaml validates against OpenAPI 3.1 meta-schema`.
- `Integration: GraphQL POST with valid query → application/graphql-response+json, 200`.
- `Integration: GET introspection query → 200; malformed query → 400 per spec`.
- `Integration: OTel spans emitted for a GraphQL operation with correct attributes`.

#### 10.3 — Docker bundle, seed & release

**What**: Production `docker-compose.yml`, multi-stage Dockerfiles, DB migration/seed entrypoints, and a release workflow.

**Design**: Compose bundles `postgres`, `redis`, `clickhouse`, `minio`, `api`, `dashboard`, running migrations on start and seeding a demo org/project/target. Multi-stage Dockerfiles (build → slim runtime). GitHub Actions: lint → typecheck → test (with service containers) → build images → publish on tag; CLI published to npm as `gqlsm`.

**Testing**:
- `Integration: docker compose up → API healthcheck green, dashboard reachable, migrations applied`.
- `E2E (against compose): CLI publish + check + dashboard shows the check — full happy path`.
- `CI: pipeline fails build if lint/typecheck/tests fail`.

---

## Phase Summary & Dependencies

```
Phase 1: Foundation & SDL Core        ─── required by everything
    │
Phase 2: Persistence Layer            ─── requires Phase 1
    │
Phase 3: Diffing & Breaking-Change    ─── requires Phase 1 (uses Phase 2 to persist)
    │
Phase 4: Registry API & CLI           ─── requires Phases 2, 3
    ├── Phase 5: Federation & Jobs     ─── requires Phase 4
    └── Phase 6: Linting & Governance  ─── requires Phase 4 (can parallel Phase 5)
         │
Phase 7: Dashboard                     ─── requires Phase 4 (richer with 5, 6)
    │
Phase 8: Usage & Conditional Detection ─── requires Phase 4 (enhances Phase 3 classification)
    │
Phase 9: AI-Native Features            ─── requires Phases 3, 8 (usage grounds AI risk)
    │
Phase 10: MCP, Packaging & Release     ─── requires all prior phases
```

**Parallelism opportunities:**
- After Phase 4, **Phase 5 (Federation)** and **Phase 6 (Linting/Governance)** can be built concurrently — they touch different modules.
- **Phase 7 (Dashboard)** can begin against the Phase 4 API and absorb Phase 5/6/8/9 outputs as they land — front-end work parallels later back-end phases.
- Within Phase 8, the **ingestion path (8.1)** and **dashboard usage views (8.3)** can be split once the ClickHouse schema exists.

**MVP boundary (per features.md "Must-have"):** Phases 1–4 plus linting (6.1) and the dashboard explorer/diff (7.1–7.2) constitute the shippable MVP — registry, versioning, breaking-change detection, query validation, docs/diff viewing, basic linting, tokens/RBAC, and CLI. Phases 5, 6.2–6.3, 8 are the v1.1 "Should-have" set (federation, governance, usage analytics, CI/CD safety). Phase 9 AI features and 10's MCP server are the differentiating/backlog tier.

---

## Definition of Done (per phase)

A phase is complete only when all of the following hold:

1. All tasks in the phase are implemented.
2. All unit and integration tests pass (`pnpm test`), including Testcontainers-backed integration tests for any phase touching Postgres/ClickHouse/Redis.
3. ESLint and Prettier pass with zero errors (`pnpm lint`).
4. `tsc --noEmit` type-checks the whole workspace with no errors (`pnpm typecheck`).
5. Docker image(s) for affected packages build successfully.
6. The phase's headline capability works end-to-end (demonstrated by at least one e2e or integration test exercising the real path).
7. New configuration options are added to `.env.example` and documented.
8. New REST endpoints appear in the generated `docs/openapi.yaml`; new GraphQL fields appear in the published management schema and pass introspection.
9. Drizzle migrations are generated, committed, and apply cleanly from an empty database; ClickHouse DDL (where applicable) applies cleanly.
10. Any standards-relevant output (SARIF 2.1.0, OpenAPI 3.1, GraphQL-over-HTTP responses) validates against its official schema/spec.
```
