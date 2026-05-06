# Standards & API Reference

> Project: GraphQL Schema Management · Generated: 2026-05-03

## Industry Standards & Specifications

### GraphQL Language Specifications

**GraphQL Specification (June 2018 / October 2021 / Draft)**
- Official URL: https://spec.graphql.org/ (versioned releases); https://spec.graphql.org/draft/ (working draft)
- The canonical language specification for the GraphQL query language, type system, schema definition language (SDL), validation rules, and execution semantics. Maintained by the GraphQL Foundation (a Linux Foundation project) via the GraphQL Working Group on GitHub at https://github.com/graphql/graphql-spec. Any schema registry or management tool must parse and validate schemas against this specification.

**GraphQL Schema Definition Language (SDL)**
- Official URL: https://graphql.org/learn/schema/
- The human-readable syntax for defining GraphQL types (Object, Interface, Union, Scalar, Enum, Input, Extend). Schemas in a registry are stored and exchanged as SDL strings. The SDL is defined as part of the core GraphQL specification but is commonly referenced independently in tooling.

**Apollo Federation Subgraph Specification (v2)**
- Official URL: https://www.apollographql.com/docs/graphos/schema-design/federated-schemas/reference/subgraph-spec
- The de facto industry standard for composing multiple independently deployed subgraph schemas into a unified supergraph. Adopted beyond Apollo by GraphQL Hive, WunderGraph Cosmo, and Grafbase. Defines directives including `@key`, `@link`, `@shareable`, `@requires`, `@provides`, and `@external`. A schema registry targeting federated architectures must be able to validate composition against this specification.

### W3C & IETF Standards

**GraphQL over HTTP (Working Draft)**
- Official URL: https://graphql.github.io/graphql-over-http/draft/
- Specifies how GraphQL requests and responses are transported over HTTP: supported HTTP methods (GET/POST), required content types (`application/json`, `application/graphql-response+json`), and UTF-8 encoding requirements. This is a GraphQL Foundation working draft, not yet an approved IETF RFC, but is the reference document for transport-layer interoperability between clients and servers.

**RFC 9110 — HTTP Semantics**
- Official URL: https://www.rfc-editor.org/rfc/rfc9110
- The foundational IETF standard defining HTTP request methods, status codes, and header fields. GraphQL over HTTP builds on top of this specification; a schema management API must conform to its semantics for request/response handling, caching, and error reporting.

**RFC 2119 — Key words for use in RFCs**
- Official URL: https://www.rfc-editor.org/rfc/rfc2119
- Defines normative requirement-level keywords (MUST, SHOULD, MAY, etc.) used throughout the GraphQL specification and GraphQL over HTTP specification.

**RFC 8288 — Web Linking**
- Official URL: https://www.rfc-editor.org/rfc/rfc8288
- Relevant for pagination patterns in GraphQL APIs (cursor-based pagination, link headers) and for schema registry APIs that expose versioned schema artefacts via linked resources.

### Data Model & API Specifications

**JSON Schema (Draft 2020-12)**
- Official URL: https://json-schema.org/draft/2020-12
- The current stable JSON Schema specification, used for validating API request/response payloads, configuration files, and metadata objects within schema management systems. Also used by OpenAPI for data model definition. A schema registry's own API should document its payloads using JSON Schema or OpenAPI.

**OpenAPI Specification 3.1**
- Official URL: https://spec.openapis.org/oas/v3.1.0
- Industry standard for describing REST APIs. Relevant to schema registry products that expose REST management APIs alongside their native GraphQL API. OpenAPI 3.1 aligns with JSON Schema 2020-12, removing previous inconsistencies.

**Semantic Versioning 2.0.0 (SemVer)**
- Official URL: https://semver.org/
- The widely adopted MAJOR.MINOR.PATCH versioning convention. GraphQL schema evolution maps onto SemVer concepts: breaking field removals or type changes correspond to MAJOR increments; additive changes (new fields, new types) correspond to MINOR. Schema registries use breaking-change detection to determine whether a proposed schema change requires a major version bump.

**OpenTelemetry Semantic Conventions — GraphQL**
- Official URL: https://opentelemetry.io/docs/specs/semconv/registry/attributes/graphql/
- Defines standard attribute names for GraphQL telemetry: `graphql.document`, `graphql.operation.name`, `graphql.operation.type`. Schema management platforms use OpenTelemetry to instrument field-level resolver tracing and correlate schema versions with performance regressions.

### Security & Authentication Standards

**OAuth 2.1 (IETF Draft)**
- Official URL: https://datatracker.ietf.org/doc/html/draft-ietf-oauth-v2-1
- The successor to OAuth 2.0, mandating PKCE for all client types and removing the implicit grant. Schema registry platforms use OAuth 2.1 (or OAuth 2.0 with PKCE) for authenticating CLI tools (Rover, Hive CLI, wgc) and CI/CD integrations against the registry API.

**OpenID Connect 1.0**
- Official URL: https://openid.net/specs/openid-connect-core-1_0.html
- Identity layer on top of OAuth 2.0; used by schema registry SaaS platforms for SSO integration and organisation-level access management.

**OWASP GraphQL Cheat Sheet**
- Official URL: https://cheatsheetseries.owasp.org/cheatsheets/GraphQL_Cheat_Sheet.html
- OWASP guidance specific to GraphQL security: introspection restrictions in production, query depth and complexity limits, batching attack prevention, field-level authorisation, and rate limiting. A schema management tool that performs security auditing or governs schema exposure should reference this document.

**OWASP API Security Top 10 (2023)**
- Official URL: https://owasp.org/API-Security/editions/2023/en/
- The reference framework for API security risks. GraphQL APIs are specifically vulnerable to Broken Object Level Authorization (BOLA) and Broken Function Level Authorization given their single-endpoint structure. Schema registry tooling that performs security checks on proposed schemas should map findings to this taxonomy.

### Model Context Protocol (MCP)

**Model Context Protocol Specification (2025-11-25)**
- Official URL: https://modelcontextprotocol.io/specification/2025-11-25
- The protocol for exposing tools and context to LLMs. Directly relevant as a schema registry could expose an MCP server allowing AI agents to introspect the schema, query field usage, and assess breaking change risk. Existing MCP server implementations for GraphQL schema exploration already exist (e.g., `mcp-graphql-schema` at https://github.com/hannesj/mcp-graphql-schema).

---

## Similar Products — Developer Documentation & APIs

### Apollo GraphOS

- **Description:** The market-leading GraphQL platform offering a hosted schema registry, federation composition, schema checks, contracts, and observability. Used by enterprises building federated supergraphs.
- **API Documentation:** https://www.apollographql.com/docs/graphos/platform/platform-api (GraphOS Platform API — GraphQL API for programmatic schema publishing, check triggering, and proposal management)
- **CLI (Rover):** https://www.apollographql.com/docs/rover — Rust-based CLI for schema publish, check, fetch, and subgraph operations
- **Developer Guide:** https://www.apollographql.com/docs/graphos/
- **Standards:** GraphQL over HTTP; Apollo Federation v2 Subgraph Specification; OAuth 2.0 (API key auth via `APOLLO_KEY`)
- **Authentication:** API key (passed as `APOLLO_KEY` env var); organization SSO via OpenID Connect

### GraphQL Hive (The Guild)

- **Description:** Fully open-source schema registry, observability platform, and federation gateway. Supports single-schema and federated graphs; offers conditional breaking-change detection based on real client operation traffic.
- **API Documentation:** https://graphql.hive.com (hosted GraphQL API with introspection enabled); reference at https://the-guild.dev/graphql/hive/docs/schema-registry
- **SDKs/Libraries:** `@graphql-hive/cli` (npm); `@graphql-hive/client` for usage reporting; `hive` CLI binary
- **Developer Guide:** https://the-guild.dev/graphql/hive/docs
- **Standards:** GraphQL over HTTP; Apollo Federation v2; OpenTelemetry for usage analytics
- **Authentication:** Access tokens per target; organisation-level permissions

### WunderGraph Cosmo

- **Description:** Open-source all-in-one federated GraphQL platform (schema registry, router, analytics) positioned as the Apollo GraphOS alternative. Control plane comprises a Platform API and Node API.
- **API Documentation:** https://cosmo-docs.wundergraph.com/ (Cosmo docs); Terraform provider at https://registry.terraform.io/providers/wundergraph/cosmo/latest/docs
- **CLI:** `wgc` (WunderGraph Cosmo CLI) — npm package for subgraph publish, check, and federated graph management
- **Developer Guide:** https://cosmo-docs.wundergraph.com/
- **Standards:** Apollo Federation v2 Subgraph Specification; GraphQL over HTTP; OpenTelemetry
- **Authentication:** Router tokens and API keys; OIDC for Studio login

### Grafbase

- **Description:** Managed GraphQL federation platform with a schema registry that tracks published subgraphs and runs schema checks on composition. Targets teams wanting a simpler alternative to Apollo.
- **API Documentation:** https://grafbase.com/docs/platform/api (Grafbase GraphQL API with introspection enabled); https://grafbase.com/docs/platform/schema-registry
- **CLI:** `grafbase` CLI for schema publish and check operations
- **Developer Guide:** https://grafbase.com/docs
- **Standards:** Apollo Federation v2; GraphQL over HTTP
- **Authentication:** API keys; dashboard SSO

### GraphQL Inspector (The Guild)

- **Description:** Open-source CLI and programmatic API for schema diffing, breaking-change detection, document validation, and schema coverage. Integrates with GitHub Actions and CI/CD pipelines.
- **API Documentation:** https://the-guild.dev/graphql/inspector/docs (CLI reference); programmatic API documented inline with npm package `@graphql-inspector/core`
- **SDKs/Libraries:** `@graphql-inspector/cli`, `@graphql-inspector/core`, `@graphql-inspector/github-action`; GitHub App available at https://github.com/marketplace/graphql-inspector
- **Developer Guide:** https://the-guild.dev/graphql/inspector/docs/installation
- **Standards:** GraphQL Specification (SDL parsing and validation); no HTTP transport of its own
- **Authentication:** GitHub App OAuth for the hosted GitHub integration

### AWS AppSync

- **Description:** AWS managed GraphQL service that auto-generates a GraphQL API from data sources (DynamoDB, Lambda, RDS, HTTP). Schema management is done via the AWS console, CLI, CDK, or REST API.
- **API Documentation:** https://docs.aws.amazon.com/appsync/latest/devguide/ (Developer Guide); AWS SDK references for all supported languages
- **SDKs/Libraries:** AWS SDKs (JavaScript/TypeScript, Python, Java, Go, .NET, etc.); `aws-cdk-lib/aws-appsync` for infrastructure-as-code schema management
- **Developer Guide:** https://docs.aws.amazon.com/appsync/latest/devguide/designing-your-schema.html
- **Standards:** GraphQL Specification; AWS Signature Version 4 for API authentication; JSON Schema for resolver mapping templates
- **Authentication:** AWS IAM; Cognito User Pools; API keys; Lambda authorisers; OpenID Connect

### Hasura

- **Description:** Auto-generates a GraphQL API from PostgreSQL and other databases. Exposes a Schema API for programmatic schema management and a Metadata API for configuration. Now also offers PromptQL for AI-native data access.
- **API Documentation:** https://hasura.io/docs/2.0/api-reference/schema-api/index/ (Schema API); https://hasura.io/docs/2.0/api-reference/general-info/
- **SDKs/Libraries:** Hasura CLI; REST-based admin API; `hasura-cli` npm package
- **Developer Guide:** https://hasura.io/docs/2.0/schema/overview/
- **Standards:** GraphQL Specification; JSON Schema for metadata; OpenID Connect; JWT for role-based access
- **Authentication:** Admin secret; JWT claims for role-based authorisation; webhook authorisation

### GraphQL Code Generator (The Guild)

- **Description:** Plugin-based code generation tool that produces TypeScript types, React hooks, resolvers, and full client SDKs from a GraphQL schema and operations. Closely coupled to the schema lifecycle — regeneration is triggered on schema publish.
- **API Documentation:** https://the-guild.dev/graphql/codegen/docs/getting-started
- **SDKs/Libraries:** `@graphql-codegen/cli`, `@graphql-codegen/typescript`, `@graphql-codegen/typescript-operations`, `@graphql-codegen/typescript-resolvers`, `@graphql-codegen/typescript-react-apollo`, `@graphql-codegen/typescript-react-query`
- **Developer Guide:** https://the-guild.dev/graphql/codegen
- **Standards:** GraphQL Specification (SDL parsing); TypeScript type system
- **Authentication:** N/A (local tool); may authenticate against a schema registry endpoint to fetch the latest schema

### Escape (GraphQL Security)

- **Description:** AI-powered offensive security platform with native GraphQL support. Detects OWASP Top 10 vulnerabilities, GraphQL-specific attacks (aliasing, batching, introspection abuse), and access-control issues within federated and monolithic GraphQL APIs.
- **API Documentation:** https://escape.tech/graphql-security
- **Developer Guide:** https://escape.tech/graphql-security-testing
- **Standards:** OWASP API Security Top 10; OWASP GraphQL Cheat Sheet
- **Authentication:** API key

### GraphQL Mesh (The Guild / ardatan)

- **Description:** Schema stitching and federation framework that unifies GraphQL, REST, gRPC, OpenAPI, SOAP, and other API types into a single composed GraphQL schema. Relevant to schema management tools that must handle heterogeneous schema sources.
- **API Documentation:** https://the-guild.dev/graphql/mesh (documentation site); https://github.com/ardatan/graphql-mesh (GitHub)
- **SDKs/Libraries:** `@graphql-mesh/cli`, handler packages per source type (`@graphql-mesh/openapi`, `@graphql-mesh/grpc`, etc.)
- **Developer Guide:** https://the-guild.dev/graphql/mesh
- **Standards:** Apollo Federation v2 Subgraph Specification; OpenAPI 3.x; GraphQL Specification
- **Authentication:** Delegated to underlying source APIs

---

## Notes

**Emerging: MCP Servers for Schema Introspection**
There is a nascent ecosystem of MCP servers that expose GraphQL schema information to LLMs. `mcp-graphql-schema` (https://github.com/hannesj/mcp-graphql-schema) provides tools for an LLM to list query fields, retrieve type definitions, and search schema elements by name. An AI-native schema registry is a natural candidate to ship a first-class MCP server, allowing AI coding assistants to query the registry for live schema context during development.

**Conditional Breaking-Change Detection (No Formal Standard)**
The concept of marking a theoretically breaking change as safe when no active client operation references the affected field is a key competitive differentiator in this space. As of May 2026, there is no formal standard covering this capability; it is implemented as product-specific logic by Apollo GraphOS, GraphQL Hive, and WunderGraph Cosmo. This represents an opportunity for the open-source community to define a shared specification.

**OpenTelemetry Semantic Conventions for GraphQL are Still Maturing**
The official OpenTelemetry semantic conventions for GraphQL attributes (https://opentelemetry.io/docs/specs/semconv/registry/attributes/graphql/) define basic operation-level attributes but do not yet cover field-level resolver tracing or schema-version correlation. Schema management platforms are building on top of these conventions with vendor-specific extensions.
