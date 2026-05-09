# Repository Pattern Guidelines

The repository pattern provides a collection-like abstraction over data access. In MVC applications, repositories help isolate persistence details from controllers and services, making business code easier to test and less dependent on a specific database or ORM.

## Best Practices

1. **Keep Repositories Focused on Persistence**: Repositories should load, save, update, delete, and query persisted data. They should not contain presentation logic or full business workflows.
2. **Expose Intent-Revealing Methods**: Prefer methods such as `findActiveByEmail`, `existsBySku`, or `findPageByCustomerId` over leaking arbitrary query builder code to callers.
3. **Return Domain Objects or Read Models Deliberately**: For write use cases, return domain entities or aggregates. For read-heavy screens, a repository may return read models when that matches the architecture.
4. **Keep Transactions Outside or Clearly Scoped**: In many MVC applications, services or unit-of-work components coordinate transactions. If repositories manage transactions, make that responsibility explicit and consistent.
5. **Hide ORM Details**: Avoid exposing ORM sessions, entity managers, query builders, lazy-loading behavior, or database-specific objects through repository interfaces.
6. **Use Pagination for Collections**: Any method that can return many rows should support pagination, limits, or streaming.
7. **Use Specifications or Criteria for Complex Queries**: When query combinations grow, use specification, criteria, or query-object patterns instead of creating many nearly identical methods.
8. **Preserve Domain Invariants**: Repositories should not bypass aggregate construction rules. Rehydrate data using the domain's supported restore or factory pattern when one exists.
9. **Handle Not Found Consistently**: Choose a consistent convention: return nullable/optional values, or throw a specific not-found error. Do not mix conventions randomly.
10. **Keep Infrastructure Replaceable**: Repository interfaces should live where the application or domain can depend on them; concrete implementations should live in the infrastructure or data access layer.

## Repository Interface Design

1. **Write Repositories**: Keep methods aligned to aggregate roots and use-case needs: `getById`, `save`, `delete`, `exists`, and focused lookup methods.
2. **Read Repositories**: For list screens, reports, dashboards, or search endpoints, use read repositories that return DTOs or projections optimized for display.
3. **Avoid Generic Repository Abuse**: A generic CRUD repository can be useful for simple scaffolds, but complex domains usually need explicit repository contracts.
4. **Use Stable Return Types**: Return application-owned types instead of raw database rows or framework-specific objects.

## Transactions and Unit of Work

1. Start transactions in the service layer, application layer, or a unit-of-work abstraction when a use case changes multiple records.
2. Keep all repository calls for the same use case inside the same transaction boundary.
3. Commit only after business rules, persistence operations, and side-effect scheduling have succeeded.
4. Roll back on persistence failures or business-rule failures that occur during the transaction.
5. Publish external side effects after commit, or use an outbox pattern when delivery must be reliable.

## Query Guidelines

1. Parameterize queries and use ORM-safe APIs to avoid injection vulnerabilities.
2. Index columns used for frequent lookup, filtering, sorting, and joins.
3. Avoid N+1 query patterns by using eager loading, joins, batching, or projections where appropriate.
4. Keep sorting fields allow-listed when they come from user input.
5. Use database constraints for uniqueness and referential integrity in addition to application checks.

## Validation Checklist

1. Services can be unit tested with repository interfaces mocked or faked.
2. Repository implementations have integration tests against the real database engine when possible.
3. Query behavior, pagination, ordering, not-found handling, and constraint violations are covered.
4. Multi-write transaction behavior is tested at the service or integration level.
5. Repository interfaces do not expose ORM-specific objects to callers.

## What to Avoid

- Do not call repositories directly from serializers or response mappers.
- Do not put HTTP request handling, status-code decisions, or response-shape decisions in repositories.
- Do not expose ORM query builders to controllers just to save time.
- Do not use repositories as a dumping ground for unrelated business workflows.
- Do not fetch entire tables when the endpoint needs only one page or projection.
