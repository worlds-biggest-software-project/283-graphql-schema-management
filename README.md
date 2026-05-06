# GraphQL Schema Management

> Part of the [worlds-biggest-software-project](https://github.com/worlds-biggest-software-project) initiative.
>
> An open, AI-native schema registry and breaking-change detector for teams running GraphQL at scale.

GraphQL Schema Management is a platform for cataloguing GraphQL schemas, detecting breaking changes before they reach production, and governing schema evolution across federated subgraphs. It is built for platform teams, API governance leads, and backend engineers who need Apollo GraphOS-grade safety without enterprise SaaS pricing or vendor lock-in.

---

## Why GraphQL Schema Management?

- Apollo GraphOS is the market leader but charges enterprise-level SaaS pricing and locks teams into its hosted platform; multi-subgraph teams routinely hit paid-tier triggers for schema check history, contracts, and federated subscriptions.
- GraphQL Hive and Wundergraph Cosmo prove open-source registries are viable, but ecosystem coverage is still narrower than Apollo and conditional breaking-change detection is unevenly implemented.
- GraphQL Inspector is lightweight and CI-friendly but offers no hosted registry and no usage analytics.
- Stellate and Grafbase address slices of the problem (edge caching, operation checks) but do not replace a full schema registry.
- Federation v2 is now the architectural default for organisations with more than 3–4 backend teams, and the underserved areas — cross-organisation schema sharing, automatic client migration guides, federation optimisation — are exactly where AI-native tooling can pull ahead.

---

## Key Features

### Schema Registry and Versioning

- Schema registry with version control and history
- Diff visualisation between schema versions
- Schema documentation generation
- GraphQL endpoint testing
- CLI tools for schema management

### Change Safety and Validation

- Breaking change detection
- Query validation against the registered schema
- Basic schema linting
- Deployment safety checks and approvals
- Integration with CI/CD pipelines

### Federation and Governance

- Schema composition for federation
- Custom linting rules
- Schema governance policies
- User management and access control
- Client impact analysis for changes

### Analytics and Operations

- Usage analytics and adoption tracking
- Performance impact prediction
- Schema coverage analysis
- Security vulnerability detection (backlog)
- Cross-organisation schema sharing (backlog)

---

## AI-Native Advantage

By analysing historical operation traffic against proposed schema changes, the platform can automatically classify a theoretically breaking change as low-, medium-, or critical-risk based on actual field usage. When a breaking change is approved, AI generates migration guides and client-update code suggestions, summarises the impact in plain English for non-technical reviewers on a pull request, and detects semantic drift across subgraph schemas — fields modelling equivalent data inconsistently — with normalisation suggestions. AI also recommends schema design improvements (naming, pagination, nullability) learned from the schema corpus.

---

## Tech Stack & Deployment

The platform is designed to be self-hostable and cloud-deployable, mirroring the deployment posture of Hive and Cosmo. It aligns with the **GraphQL Specification**, **Apollo Federation v2** for supergraph composition, **GraphQL over HTTP** for transport, **OpenTelemetry** for resolver tracing and query cost observability, and **SemVer**-style classification of breaking versus non-breaking changes. Integration is via CLI for CI/CD pipelines and a registry API for subgraph publishers.

---

## Market Context

GraphQL schema management sits within the broader API management market, estimated at USD 5.1 billion in 2025 and growing at roughly 25% CAGR (research.md). Apollo GraphQL raised $130M Series D at a $1.5B valuation; Hasura raised $100M Series C; The Guild (Hive) operates as an open-source and consulting company. Primary buyers are platform teams, API governance leads, backend engineers maintaining federated subgraphs, and DevOps engineers wiring schema checks into CI/CD.

---

## Project Status

> This project is in the **research and specification phase**.  
> Contributions, feedback, and domain expertise are welcome.

---

## Contributing

We welcome contributions from developers, domain experts, and potential users.
See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

**Important:** All contributions must be your own original work or clearly attributed
open-source material with a compatible licence. Copyright infringement and licence
violations will not be tolerated and will result in immediate removal of the offending
contribution. If you are unsure whether a piece of code, text, or other material is
safe to contribute, open an issue and ask before submitting.

---

## Licence

Licence to be determined. The GraphQL specification itself is an open standard and Apollo Federation is open-source; no patent encumbrances were identified during research.
