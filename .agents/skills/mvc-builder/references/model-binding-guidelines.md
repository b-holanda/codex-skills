# Model Binding Guidelines

Model binding is the process of converting incoming request data into typed parameters, DTOs, command objects, or model objects that the controller can use. Good model binding keeps controllers simple while still protecting the application from malformed or unexpected input.

## Best Practices

1. **Bind to DTOs or Input Models**: Prefer request-specific DTOs or input models over binding directly to persistence entities. This prevents over-posting and keeps transport concerns separate from domain state.
2. **Validate at the Boundary**: Validate bound data before it reaches business logic. Use framework validators, annotations, schemas, or explicit validation classes depending on the stack.
3. **Use Explicit Field Lists**: Bind only the fields that the use case accepts. Avoid automatic binding of every property on a domain object or ORM entity.
4. **Normalize Simple Values Early**: Trim strings, normalize casing where appropriate, parse dates consistently, and convert primitive values before passing data deeper into the application.
5. **Return Clear Validation Errors**: When binding or validation fails, return structured errors that identify the invalid field and the rule that failed. Avoid leaking internal exception details.
6. **Keep Binding Framework-Specific**: Model binding code belongs near the controller or presentation adapter. Domain models and services should not depend on HTTP request objects, form fields, cookies, or route binding APIs.
7. **Handle Missing and Optional Values Deliberately**: Distinguish between missing, null, empty, and default values. This matters especially for partial updates and boolean fields.
8. **Use Strong Types for Identifiers**: Convert route and query identifiers into the expected type before calling the service layer. Reject invalid IDs at the boundary.
9. **Protect Against Over-Posting**: Never allow clients to set server-owned fields such as `id`, `createdAt`, `updatedAt`, `role`, `ownerId`, or approval status unless the use case explicitly allows it.
10. **Keep File Binding Separate**: Treat uploaded files as a special input path. Validate size, content type, extension, storage destination, and antivirus or scanning requirements before processing.

## Request Sources

Model binding often combines data from multiple sources. Keep the source rules explicit:

1. **Route Parameters**: Use route parameters for resource identity, such as `/users/{userId}`. Validate the parameter format before using it.
2. **Query Parameters**: Use query parameters for filters, sorting, pagination, and optional flags. Apply default values in one place.
3. **Request Body**: Use the request body for create, replace, or command-style operations. Match the DTO to the operation rather than reusing a large generic model.
4. **Headers**: Use headers for protocol metadata, idempotency keys, content negotiation, authentication context, or correlation IDs.
5. **Session and Claims**: Treat authenticated identity as server-side context, not user-submitted request data.

## Validation Flow

1. Bind raw request values to a DTO or input model.
2. Validate shape, required fields, primitive formats, and length limits.
3. Normalize simple values when the normalization is transport-related.
4. Convert the DTO into a command, query, or service input.
5. Let the service layer enforce business rules and cross-record invariants.
6. Return a structured response for binding, validation, or business errors.

## Partial Updates

Partial updates require extra care because missing values and explicit null values can mean different things.

1. **Represent Presence Explicitly**: Use patch objects, optional wrappers, or operation lists to know whether a field was omitted or intentionally set to null.
2. **Avoid Blind Merge**: Do not merge request bodies directly into entities. Apply only approved changes through methods or service operations.
3. **Validate Changed Fields**: Validate each provided field and validate the final aggregate when multiple fields interact.
4. **Preserve Server-Owned Fields**: Ignore or reject attempts to modify identity, audit, ownership, or authorization fields.

## Validation Checklist

1. Successful binding is tested for representative valid requests.
2. Invalid primitive formats, missing required values, and malformed JSON or form data are rejected clearly.
3. Over-posting attempts against server-owned fields are rejected or ignored intentionally.
4. Query defaults, pagination limits, and sorting allow-lists are covered.
5. Route parameter parsing is tested separately from business behavior when the framework makes that practical.

## What to Avoid

- Do not bind request bodies directly to ORM entities.
- Do not trust client-provided values for authorization, ownership, audit fields, or workflow status.
- Do not let model binding exceptions become generic 500 responses.
- Do not duplicate complex business validation in controllers; keep boundary validation and business rules separate.
- Do not use permissive catch-all binding for public endpoints.
