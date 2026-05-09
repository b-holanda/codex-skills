# API Response Guidelines

JSON responses are the public API contract. Shape them deliberately so clients can rely on status codes, body fields, errors, pagination, and versioning behavior.

## Best Practices

1. **Use Explicit Response DTOs or Resources**: Map domain or persistence objects into response types dedicated to the API contract.
2. **Keep Success Shapes Stable**: Avoid changing field names, types, nesting, or nullability without versioning or migration planning.
3. **Return Appropriate Status Codes**: Use status codes to express create, success, validation failure, unauthorized, forbidden, not found, conflict, rate limit, and server error outcomes.
4. **Standardize Error Bodies**: Use one predictable error shape for validation, business, authorization, and unexpected failures.
5. **Separate Internal and Public Fields**: Never leak passwords, tokens, secrets, internal IDs, audit-only fields, or implementation-specific flags.
6. **Represent Dates and Money Deliberately**: Use documented formats, time zones, precision, and currency handling.
7. **Paginate Collections**: Include pagination metadata or cursor links when endpoints return lists.
8. **Document Optional Fields**: Make nullable, omitted, deprecated, and computed fields explicit in docs and tests.
9. **Use Headers Where They Help**: Use `Location`, `ETag`, cache headers, rate-limit headers, request IDs, and content type headers when relevant.
10. **Version Carefully**: Prefer additive changes when possible, and document breaking changes with a clear versioning policy.

## Common Response Shapes

1. Single resource responses.
2. Collection responses with pagination metadata.
3. Empty success responses.
4. Validation error responses with field-level details.
5. Problem or business error responses with machine-readable codes.
6. Authentication and authorization error responses.

## Validation Checklist

1. Response DTOs/resources do not expose internal persistence fields.
2. Important status codes are covered by tests.
3. Validation errors include enough detail for clients to correct requests.
4. Collection endpoints document pagination, sorting, and filtering.
5. API docs match implemented responses.
6. Breaking response changes are versioned or clearly coordinated.

## What to Avoid

- Do not return framework exception objects directly.
- Do not let JSON serialization decide the public contract by accident.
- Do not mix unrelated response shapes for the same error category.
- Do not return `200 OK` for every outcome.
- Do not expose sensitive or internal-only fields because they exist on the model.
