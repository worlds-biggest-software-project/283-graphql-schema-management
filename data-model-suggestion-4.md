# Data Model Suggestion 4: Graph-Relational Approach (PostgreSQL + Graph Layer)

> Project: GraphQL Schema Management (Candidate #283)
> Approach: PostgreSQL for transactional data with a graph database (or graph extension) for schema type relationships, dependency tracking, and impact analysis

---

## Summary

A GraphQL schema is fundamentally a graph: types reference other types, fields depend on input types and return output types, interfaces are implemented by objects, unions group types, directives annotate nodes, and in federated architectures, entity keys create cross-subgraph edges. This approach models the schema's type system as a property graph, enabling native graph traversal for the queries that matter most in a schema management platform:

- "Which types and fields are affected if I remove this type?"
- "What is the dependency chain from this field to all its transitive consumers?"
- "Which subgraphs share ownership of this entity?"
- "Show me all fields across all subgraphs that model 'email address' differently" (semantic drift detection)

The transactional layer (organisations, projects, users, tokens) remains in PostgreSQL. The graph layer handles schema topology, dependency analysis, and impact traversal.

---

## Key Entities and Relationships

### Graph Model Overview

```
                    ┌─────────────┐
                    │  Subgraph   │
                    │  (service)  │
                    └──────┬──────┘
                           │ DEFINES
                           ▼
          ┌────────────────────────────────┐
          │         SchemaType             │
          │  (Object, Interface, Union,    │
          │   Input, Enum, Scalar)         │
          └───┬────────┬─────────┬─────────┘
              │        │         │
    IMPLEMENTS│  HAS_FIELD   MEMBER_OF (union)
              │        │         │
              ▼        ▼         │
     ┌────────────┐  ┌─────┐    │
     │  Interface  │  │Field│    │
     └────────────┘  └──┬──┘    │
                        │       │
               RETURNS / ACCEPTS│
                        │       │
                        ▼       ▼
                   ┌──────────────┐
                   │  SchemaType  │  (circular references)
                   └──────────────┘
                        │
                  ENTITY_KEY (@key)
                        │
                        ▼
                   ┌──────────────┐
                   │  Subgraph    │  (federation cross-references)
                   └──────────────┘

Additional edges:
  - DEPRECATED_BY (field -> deprecation reason)
  - USED_BY (field -> operation)
  - SIMILAR_TO (field -> field, weighted by semantic similarity)
  - EXTENDS (type -> type, schema extension)
  - REQUIRES / PROVIDES (federation directive edges)
```

### Graph Database Schema (Neo4j / Memgraph / Apache AGE)

```cypher
// =============================================
// NODE TYPES
// =============================================

// Schema version snapshot -- root node for a point-in-time schema
CREATE CONSTRAINT FOR (sv:SchemaVersion) REQUIRE sv.id IS UNIQUE;
// Properties: id, targetId, versionNumber, createdAt, isComposable

// Type node -- represents a GraphQL type
CREATE CONSTRAINT FOR (t:SchemaType) REQUIRE t.id IS UNIQUE;
// Properties: id, versionId, name, kind (OBJECT|INTERFACE|UNION|INPUT|ENUM|SCALAR),
//             subgraphName, description, isEntity (boolean for federation @key types)

// Field node
CREATE CONSTRAINT FOR (f:Field) REQUIRE f.id IS UNIQUE;
// Properties: id, typeId, name, returnType (string), isNullable, isList,
//             isDeprecated, deprecationReason, description, subgraphName

// Directive usage node
CREATE CONSTRAINT FOR (d:DirectiveUsage) REQUIRE d.id IS UNIQUE;
// Properties: id, directiveName, arguments (JSON string)

// Operation node (registered client operations)
CREATE CONSTRAINT FOR (op:Operation) REQUIRE op.id IS UNIQUE;
// Properties: id, name, operationType, hash, clientName

// Enum value node
CREATE CONSTRAINT FOR (ev:EnumValue) REQUIRE ev.id IS UNIQUE;
// Properties: id, name, description, isDeprecated

// =============================================
// RELATIONSHIP TYPES
// =============================================

// Type -> Field
// (t:SchemaType)-[:HAS_FIELD]->(f:Field)

// Field -> Type (return type)
// (f:Field)-[:RETURNS {isNullable: bool, isList: bool}]->(t:SchemaType)

// Field -> Type (argument type)
// (f:Field)-[:ACCEPTS {argName: string, isNullable: bool}]->(t:SchemaType)

// Type -> Interface (implements)
// (t:SchemaType)-[:IMPLEMENTS]->(i:SchemaType {kind: 'INTERFACE'})

// Union -> Type (member)
// (u:SchemaType {kind: 'UNION'})-[:HAS_MEMBER]->(t:SchemaType)

// Type -> Enum value
// (e:SchemaType {kind: 'ENUM'})-[:HAS_VALUE]->(ev:EnumValue)

// SchemaVersion -> Type (contains)
// (sv:SchemaVersion)-[:CONTAINS]->(t:SchemaType)

// Subgraph -> Type (defines, federation)
// (sg:Subgraph)-[:DEFINES]->(t:SchemaType)

// Federation: entity key relationship
// (t:SchemaType)-[:ENTITY_KEY {fields: ['id']}]->(sg:Subgraph)

// Federation: @requires
// (f:Field)-[:REQUIRES {fields: ['price']}]->(t:SchemaType)

// Federation: @provides
// (f:Field)-[:PROVIDES {fields: ['name']}]->(t:SchemaType)

// Federation: @shareable
// (t:SchemaType)-[:SHARED_WITH]->(sg:Subgraph)

// Directive usage
// (f:Field)-[:HAS_DIRECTIVE]->(d:DirectiveUsage)
// (t:SchemaType)-[:HAS_DIRECTIVE]->(d:DirectiveUsage)

// Operation -> Field (uses)
// (op:Operation)-[:USES_FIELD {selectionDepth: int}]->(f:Field)

// Semantic similarity (AI-detected)
// (f1:Field)-[:SIMILAR_TO {score: 0.92, reason: 'both model email addresses'}]->(f2:Field)
```

### Example Graph Queries (Cypher)

```cypher
// 1. IMPACT ANALYSIS: What operations break if I remove User.email?
MATCH (f:Field {name: 'email'})<-[:HAS_FIELD]-(t:SchemaType {name: 'User'}),
      (op:Operation)-[:USES_FIELD]->(f)
RETURN op.name AS operation, op.clientName AS client, op.operationType AS type
ORDER BY op.clientName;

// 2. DEPENDENCY CHAIN: All types transitively reachable from Query.user
MATCH path = (root:Field {name: 'user'})-[:RETURNS]->
             (t:SchemaType)-[:HAS_FIELD]->(f:Field)-[:RETURNS*0..5]->(dep:SchemaType)
WHERE EXISTS {
    MATCH (q:SchemaType {name: 'Query'})-[:HAS_FIELD]->(root)
}
RETURN DISTINCT dep.name AS dependentType,
       length(path) AS depth
ORDER BY depth;

// 3. FEDERATION ENTITY MAP: Which subgraphs own which entities?
MATCH (sg:Subgraph)-[:DEFINES]->(t:SchemaType)-[:ENTITY_KEY]->(sg2:Subgraph)
RETURN t.name AS entity,
       collect(DISTINCT sg.name) AS defining_subgraphs,
       collect(DISTINCT sg2.name) AS key_resolving_subgraphs;

// 4. SEMANTIC DRIFT: Fields across subgraphs modelling the same concept
MATCH (f1:Field)-[sim:SIMILAR_TO]->(f2:Field)
WHERE sim.score > 0.85
  AND f1.subgraphName <> f2.subgraphName
RETURN f1.subgraphName AS subgraph1, f1.name AS field1,
       f2.subgraphName AS subgraph2, f2.name AS field2,
       sim.score AS similarity, sim.reason
ORDER BY sim.score DESC;

// 5. BREAKING CHANGE BLAST RADIUS: Transitive impact of removing a type
MATCH (target:SchemaType {name: 'Address'})
CALL {
    WITH target
    MATCH path = (f:Field)-[:RETURNS]->(target)
    RETURN f, length(path) AS depth
    UNION
    WITH target
    MATCH path = (t:SchemaType)-[:HAS_FIELD]->(f:Field)-[:RETURNS]->(target)
    RETURN f, length(path) AS depth
}
WITH f, depth
OPTIONAL MATCH (op:Operation)-[:USES_FIELD]->(f)
RETURN f.name AS affected_field, depth,
       count(op) AS operation_count,
       collect(DISTINCT op.clientName) AS affected_clients;

// 6. SCHEMA COVERAGE: Fields never used by any operation
MATCH (t:SchemaType)-[:HAS_FIELD]->(f:Field)
WHERE NOT EXISTS { MATCH (op:Operation)-[:USES_FIELD]->(f) }
  AND t.kind = 'OBJECT'
RETURN t.name AS type, f.name AS unused_field
ORDER BY t.name, f.name;

// 7. CIRCULAR DEPENDENCY DETECTION
MATCH path = (t:SchemaType)-[:HAS_FIELD]->(f:Field)-[:RETURNS]->(t2:SchemaType)-[:HAS_FIELD]->
             (f2:Field)-[:RETURNS*1..5]->(t)
RETURN [node IN nodes(path) WHERE node:SchemaType | node.name] AS cycle
LIMIT 10;
```

### PostgreSQL Schema (Transactional Layer)

The transactional layer uses the same PostgreSQL schema as Suggestion 1 or 3 for organisations, projects, targets, users, tokens, and audit logs. The key difference is that the schema topology (types, fields, relationships) lives in the graph database rather than in relational tables.

```sql
-- PostgreSQL handles:
-- organisations, users, members, projects, targets, services
-- schema_versions (metadata only, no parsed type/field data)
-- schema_documents (SDL text storage)
-- schema_checks, governance_policies, lint_rule_sets
-- api_tokens, audit_log

-- The graph database handles:
-- Type nodes, Field nodes, relationship edges
-- Operation -> Field usage edges
-- Semantic similarity edges
-- Federation entity/key/requires/provides edges
-- Dependency traversal and impact analysis

-- Bridge table: links PostgreSQL schema_versions to graph snapshots
CREATE TABLE schema_graph_snapshots (
    schema_version_id UUID NOT NULL REFERENCES schema_versions(id),
    graph_snapshot_id VARCHAR(255) NOT NULL,    -- graph DB identifier for the versioned subgraph
    node_count        INTEGER NOT NULL,
    edge_count        INTEGER NOT NULL,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (schema_version_id)
);
```

### Alternative: Apache AGE (Graph in PostgreSQL)

For teams that want graph capabilities without a separate database, Apache AGE adds graph query support directly to PostgreSQL:

```sql
-- Create a graph within PostgreSQL using Apache AGE
SELECT create_graph('schema_graph');

-- Add a type node
SELECT * FROM cypher('schema_graph', $$
    CREATE (t:SchemaType {
        id: 'type-uuid-123',
        name: 'User',
        kind: 'OBJECT',
        versionId: 'version-uuid-456',
        subgraphName: 'users-subgraph',
        isEntity: true
    })
    RETURN t
$$) AS (t agtype);

-- Add a field and relationship
SELECT * FROM cypher('schema_graph', $$
    MATCH (t:SchemaType {name: 'User'})
    CREATE (t)-[:HAS_FIELD]->(f:Field {
        id: 'field-uuid-789',
        name: 'email',
        returnType: 'String',
        isNullable: false,
        isDeprecated: false
    })
    RETURN f
$$) AS (f agtype);

-- Run impact analysis using Cypher within PostgreSQL
SELECT * FROM cypher('schema_graph', $$
    MATCH (f:Field {name: 'email'})<-[:HAS_FIELD]-(t:SchemaType {name: 'User'}),
          (op:Operation)-[:USES_FIELD]->(f)
    RETURN op.name AS operation, op.clientName AS client
$$) AS (operation agtype, client agtype);
```

---

## Pros and Cons

### Pros

- **Native impact analysis**: The core value proposition of a schema management platform -- "what breaks if I change this?" -- is a graph traversal problem. Graph databases answer this in milliseconds with a simple Cypher query, whereas relational databases require recursive CTEs or multiple round-trips.
- **Federation topology as a graph**: Federation entities, `@key` relationships, `@requires`/`@provides` dependencies, and cross-subgraph references are inherently graph structures. Modelling them as nodes and edges is semantically exact.
- **Semantic drift detection**: AI-generated `SIMILAR_TO` edges between fields across subgraphs enable powerful queries for detecting inconsistent data modelling -- a key AI-native differentiator.
- **Schema coverage and dead-field analysis**: Finding unused fields (fields with no `USES_FIELD` edge from any operation) is a single graph pattern match. In a relational model, this requires joining schema metadata with usage analytics.
- **Circular dependency detection**: Detecting cycles in type references (which can cause infinite recursion in code generators) is a native graph operation.
- **Visual exploration**: Graph databases come with visualisation tools (Neo4j Browser, Memgraph Lab) that let platform teams explore their schema topology interactively -- a compelling UX feature for the dashboard.

### Cons

- **Operational complexity**: Running a separate graph database (Neo4j, Memgraph) alongside PostgreSQL and potentially ClickHouse adds significant operational burden. Three databases is a lot for a small team.
- **Data synchronisation**: The graph must be rebuilt or updated every time a schema is published. Keeping the graph in sync with the PostgreSQL schema versions requires careful orchestration.
- **Graph database maturity**: While Neo4j is mature, alternatives like Memgraph and Apache AGE are newer. The ecosystem for graph databases in the Node.js/TypeScript world is smaller than for PostgreSQL.
- **Write performance**: Graph databases are optimised for reads (traversals) not writes. Rebuilding the full type graph for a large schema (thousands of types) on every publish takes more time than inserting a row in PostgreSQL.
- **Cost**: Neo4j Enterprise is expensive. The Community edition has limitations (no clustering, no role-based access). Memgraph and Apache AGE are free but have smaller communities.
- **Learning curve**: Cypher is a different query language. The team needs graph modelling expertise in addition to SQL expertise.
- **Limited transactional guarantees**: Cross-database transactions (PostgreSQL + graph DB) are not possible. If a schema publish succeeds in PostgreSQL but the graph update fails, the system is in an inconsistent state until reconciliation runs.

---

## Technology Recommendations

| Component | Recommendation |
|-----------|---------------|
| **Transactional DB** | PostgreSQL 16+ |
| **Graph Layer (Option A)** | Apache AGE extension for PostgreSQL (single database, Cypher queries via SQL) |
| **Graph Layer (Option B)** | Memgraph (open-source, Cypher-compatible, low-latency) |
| **Graph Layer (Option C)** | Neo4j Community (most mature, largest ecosystem, but clustering requires Enterprise) |
| **Analytics DB** | ClickHouse (same as Suggestion 3) |
| **Graph Visualisation** | Custom D3.js / Cytoscape.js component in the dashboard, or embed Memgraph Lab / Neo4j Browser |
| **ORM / Query Builder** | Drizzle ORM (PostgreSQL); neo4j-driver or memgraph (graph); @clickhouse/client (analytics) |

### Recommended: Apache AGE

For this project, Apache AGE is the strongest recommendation because it eliminates the need for a separate graph database. AGE runs as a PostgreSQL extension, so the graph data lives in the same PostgreSQL instance as the transactional data. This means:

- Single database to operate, back up, and monitor
- Transactional consistency between relational and graph data
- No data synchronisation challenges
- Cypher queries embedded in SQL
- The team only needs to learn Cypher, not a new database

The tradeoff is that AGE's performance on very large graphs (>10M nodes) is lower than a dedicated graph database. For a schema registry, even a very large one (1000 subgraphs x 500 types x 50 fields = 25M field nodes across all versions), AGE is sufficient if historical versions are periodically pruned from the graph.

---

## Migration and Scaling Considerations

1. **Start with Apache AGE**: Install AGE as a PostgreSQL extension. Build the type graph within PostgreSQL. This avoids multi-database complexity from day one.

2. **Graph versioning strategy**: Do not store every historical version of the type graph simultaneously. Maintain the current graph (latest published version per target) and archive older versions as serialised snapshots in S3. Rebuild a historical graph on demand for temporal queries.

3. **Incremental graph updates**: When a schema is published, compute the diff between the old and new SDL, then apply incremental graph mutations (add/remove nodes and edges) rather than rebuilding the entire graph. This reduces write latency from seconds to milliseconds.

4. **Operation-field edge population**: Populate `USES_FIELD` edges by parsing registered persisted queries and mapping their selection sets to field nodes. Update these edges when new operations are registered or when the schema changes field paths.

5. **Semantic similarity edges**: Run AI-based semantic comparison (embedding similarity on field names, descriptions, and return types) as a batch job. Store `SIMILAR_TO` edges with a score threshold (e.g. >0.80). Re-run periodically or when new subgraphs are published.

6. **Scaling beyond AGE**: If graph query performance becomes a bottleneck (unlikely for most deployments), migrate the graph layer to a dedicated Memgraph or Neo4j instance. The Cypher queries remain identical; only the connection layer changes.

7. **Graph -> Relational fallback**: If the team decides against graph technology, the most critical graph queries (impact analysis, dependency chain) can be approximated using PostgreSQL recursive CTEs on a relational `type_references` table. This is slower and harder to maintain but eliminates the graph dependency entirely:
   ```sql
   -- Relational approximation of graph traversal
   CREATE TABLE type_references (
       source_type_id  UUID NOT NULL,
       target_type_id  UUID NOT NULL,
       reference_kind  VARCHAR(50) NOT NULL,  -- 'field_return', 'field_argument', 'implements', 'union_member'
       field_name      VARCHAR(255),
       PRIMARY KEY (source_type_id, target_type_id, reference_kind, field_name)
   );

   -- Recursive CTE for transitive dependencies
   WITH RECURSIVE deps AS (
       SELECT target_type_id, 1 AS depth
       FROM type_references
       WHERE source_type_id = 'the-type-to-check'
       UNION ALL
       SELECT tr.target_type_id, d.depth + 1
       FROM type_references tr
       JOIN deps d ON tr.source_type_id = d.target_type_id
       WHERE d.depth < 10
   )
   SELECT DISTINCT target_type_id, min(depth) AS min_depth FROM deps GROUP BY target_type_id;
   ```

8. **Multi-region**: Apache AGE inherits PostgreSQL's replication capabilities. For a dedicated graph database, use the database's native replication (Neo4j causal clustering, Memgraph replication).

---

## When to Choose This Approach

Choose the graph-relational model when:

- **Impact analysis and dependency tracking are core features**: If the platform's primary value is answering "what breaks?" and "what depends on what?", a graph model makes these queries natural and fast.
- **Federation is the primary use case**: Federated architectures with many subgraphs create complex cross-service dependency graphs that are awkward to model relationally.
- **Semantic drift detection is a priority**: The AI-native feature of detecting fields that model the same concept differently across subgraphs is fundamentally a graph similarity problem.
- **Schema visualisation is a key UX feature**: If the dashboard should show an interactive type dependency graph, having the data in graph form eliminates a data transformation step.
- **The team is willing to use Apache AGE**: AGE keeps the graph in PostgreSQL, making this approach viable without adding a separate database.

Avoid this approach if the team has no graph database experience and is unwilling to invest in learning Cypher, or if the platform's primary focus is simple schema storage and diffing rather than deep impact analysis.
