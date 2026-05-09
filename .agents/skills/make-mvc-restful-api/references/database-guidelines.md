# Database Guidelines

Database code in an MVC RESTful API should protect data integrity, support efficient reads and writes, and stay isolated from controllers through repositories, data mappers, or framework data-access patterns.

## Best Practices

1. **Design the Schema Deliberately**: Use appropriate data types, constraints, indexes, and relationships. Normalize relational data unless a clear read-performance or reporting need justifies denormalization.
2. **Use Parameterized Queries**: Use ORM-safe APIs, prepared statements, or parameterized queries to prevent injection vulnerabilities.
3. **Use Migrations**: Version schema changes with migrations so development, testing, staging, and production environments can evolve predictably.
4. **Use Transactions for Related Writes**: Wrap multi-step changes in transactions so partial updates do not leave data in an inconsistent state.
5. **Use Connection Pooling**: Reuse database connections through framework or driver pooling to avoid unnecessary connection overhead.
6. **Keep Credentials External**: Store database URLs, usernames, passwords, and certificates in environment variables or a secrets manager.
7. **Index for Real Queries**: Add indexes for frequent lookups, joins, filters, and ordering. Verify indexes against actual query plans when performance matters.
8. **Plan for Backup and Recovery**: Back up data regularly and test restoration, not only backup creation.
9. **Avoid Database Access in Response Mapping**: Load required data before mapping responses and pass it through response DTOs/resources.
10. **Monitor Query Performance**: Watch slow queries, lock waits, connection saturation, and cache hit rates in production.

## Relational Databases

1. Use primary keys and foreign keys to enforce identity and referential integrity.
2. Use unique constraints for natural uniqueness such as email, slug, or external identifier when required.
3. Keep transaction isolation levels intentional and documented for high-concurrency workflows.
4. Use optimistic or pessimistic locking when concurrent updates can conflict.
5. Avoid relying only on application checks for invariants the database can enforce safely.

## NoSQL Databases

1. Choose the database type that matches the access pattern: document, key-value, column-family, graph, or search-oriented.
2. Model documents or records around query patterns and consistency needs.
3. Validate data in the application when the database does not enforce a rigid schema.
4. Design partition keys, shard keys, or collection structure before production scale requires them.
5. Document consistency expectations, especially when reads can be eventually consistent.

## Caching and Pagination

1. Use pagination or streaming for large result sets.
2. Prefer cursor-based pagination for frequently changing datasets when the framework supports it.
3. Cache expensive and frequently requested reads when stale data is acceptable.
4. Define cache invalidation rules before adding a cache.
5. Use HTTP caching or CDN caching for static assets and cacheable public responses.

## Validation Checklist

1. Schema migrations are present for database changes.
2. Queries are parameterized or generated through safe ORM APIs.
3. Large lists are paginated.
4. Multi-write use cases are transactional.
5. Database credentials are not committed.
6. Repository or data-access tests cover important queries.

## What to Avoid

- Do not fetch entire tables for endpoints that need only a page of data.
- Do not perform database queries directly in serializers, resources, or response mappers.
- Do not ignore database constraints for critical invariants.
- Do not hardcode database credentials.
- Do not add caching without a clear invalidation strategy.
