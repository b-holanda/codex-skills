# Controller Guidelines

Controllers receive HTTP input, call application logic, and select the JSON response. A good MVC API controller is thin, explicit, and easy to test because it delegates business decisions to services and domain objects.

## Best Practices

1. **Keep Actions Small**: Each action should handle one route or use-case path. Move workflow logic into a service when the action becomes hard to scan.
2. **Validate Input Before Use**: Bind and validate route params, query params, headers, and JSON bodies before calling application services.
3. **Delegate Business Logic**: Controllers should not calculate domain decisions, enforce complex invariants, or coordinate multi-step workflows directly.
4. **Use Services for Use Cases**: Call a service, command handler, or use-case object to perform the requested action.
5. **Map Results to JSON Responses**: Translate service results into response DTOs/resources, status codes, headers, and error bodies.
6. **Handle Authorization Explicitly**: Check authentication, authorization, and object-level access through the framework's policy, guard, middleware, or service mechanism.
7. **Keep HTTP Concerns in the Controller**: Route parameters, request headers, cookies, bearer tokens, idempotency keys, and response status codes belong at the presentation boundary.
8. **Avoid Duplicate Mapping Code**: Use mapper functions, presenters, resources, serializers, or response DTO factories when endpoints repeat response-shaping logic.
9. **Make Collection Controls Explicit**: Keep pagination, sorting, filtering, sparse fieldsets, and include/expand behavior predictable.
10. **Keep Error Paths Intentional**: Return validation, not-found, forbidden, conflict, rate-limit, and unexpected errors through consistent framework conventions.

## Typical Controller Flow

1. Receive the request through a route.
2. Bind and validate route, query, header, and body data.
3. Resolve the current actor, tenant, locale, request ID, or other request context.
4. Call the appropriate service or use-case handler.
5. Map the result into a response DTO/resource.
6. Return JSON with the expected status code and headers.

## RESTful API Controllers

For JSON API controllers:

1. Use HTTP verbs consistently for resource operations.
2. Return `201 Created` with a `Location` header when creating addressable resources when the framework and API style support it.
3. Return `204 No Content` for successful deletes or updates only when no response body is useful.
4. Use request DTOs for input and response DTOs/resources for output.
5. Keep pagination, sorting, and filtering rules documented and tested.
6. Include correlation IDs or request IDs when the application uses them.
7. Avoid exposing internal domain, ORM, or database objects directly as JSON responses.

## Validation Checklist

1. Routing and status codes are tested for important endpoints.
2. Validation failures and authorization failures are covered.
3. The controller calls the expected service with the expected input.
4. Response DTOs/resources are tested for important success and failure shapes.
5. Critical request flows have integration or end-to-end coverage.

## What to Avoid

- Do not put SQL, ORM queries, or repository-heavy logic directly in controller actions.
- Do not pass raw request objects into domain models.
- Do not let controllers become the place where all business rules collect.
- Do not expose stack traces or internal exception details in JSON responses.
- Do not serialize persistence entities directly when fields, relations, or lazy-loading behavior can leak.
