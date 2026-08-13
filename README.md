# Used Car Platform API Contracts

Contract definitions — REST (OpenAPI) and async (event catalog + AsyncAPI) —
plus shared schemas and examples, for the Used Car Platform microservices.

## Structure

- `common/` — shared OpenAPI components reused across services (error model,
  pagination, security schemes, common schemas, event envelope)
- `dealer-service/` — Dealer Service REST API contract (OpenAPI)
- `vehicle-service/` — Vehicle Service REST API contract (OpenAPI)
- `search-service/` — Search Service REST API contract (OpenAPI)
- `events/` — plain event catalogs per producing service (`dealer-events.yaml`,
  `vehicle-events.yaml`)
- `asyncapi/` — formal AsyncAPI spec for cross-service event contracts
  (`platform-events-asyncapi.yaml`)
- `generated/` — generated client/server artifacts (Postman collections,
  Spring stubs, TypeScript types) for both the REST and async contracts above

REST and async contracts live in this one repo rather than split further,
per `cs-architecture/decisions/adr-008-consolidate-event-contracts.md` — they
share the same three service boundaries, the same contributors, and usually
change together (a new event often accompanies an API change in the same PR).

Architecture decisions, principles, and reference docs live in the separate
`cs-architecture` repo — see `cs-architecture/decisions/adr-006-monorepo-vs-split-repo.md`
for why contracts and architecture docs are split, and `adr-008` for why
REST and async contracts are *not* split from each other.
