# Controller Guidelines

Controllers receive user input, call the application logic, and select the response. A good MVC controller is thin, explicit, and easy to test because it delegates business decisions to services and domain objects.

## Best Practices

1. **Keep Actions Small**: Each controller action should handle one route or use case path. If an action becomes hard to scan, move workflow logic into a service.
2. **Validate Input Before Use**: Use model binding and validation before calling application services. Return clear validation feedback for invalid requests.
3. **Delegate Business Logic**: Controllers should not calculate domain decisions, enforce complex invariants, or coordinate multi-step workflows directly.
4. **Use Services for Use Cases**: Call a service, command handler, or application use-case object to perform the requested action.
5. **Map Results to Responses**: Translate service results into views, redirects, API responses, status codes, flash messages, or errors.
6. **Handle Authorization Explicitly**: Check authentication and authorization using the framework's policy, guard, middleware, or service mechanism.
7. **Keep HTTP Concerns in the Controller**: Route parameters, request headers, cookies, sessions, and response status codes should stay at the presentation boundary.
8. **Avoid Duplicate Mapping Code**: Use mapper functions, presenters, or view-model factories when many actions repeat the same response-shaping logic.
9. **Use Redirect After Post**: For classic server-rendered forms, redirect after successful mutating POST requests to avoid duplicate submissions.
10. **Keep Error Paths Intentional**: Return not-found, forbidden, conflict, validation, and unexpected errors through consistent framework conventions.

## Typical Controller Flow

1. Receive the request through a route.
2. Bind and validate route, query, form, or body data.
3. Resolve the current actor or request context.
4. Call the appropriate service or use-case handler.
5. Map the result into a view model or response DTO.
6. Render a view, redirect, or return an API response.

## Server-Rendered MVC

For server-rendered applications:

1. Build a view model that contains only the data needed by the template.
2. Use redirects after successful create, update, or delete operations.
3. Use flash messages or model-state errors for user feedback.
4. Keep template selection in the controller, not in the service layer.
5. Avoid database calls from templates or view helpers.

## API Controllers

For JSON or API-style controllers:

1. Return consistent status codes and response shapes.
2. Use request DTOs for input and response DTOs for output.
3. Keep pagination, sorting, and filtering rules explicit.
4. Include correlation IDs or request IDs when the application uses them.
5. Avoid exposing internal domain or database objects directly as API responses.

## Validation Checklist

1. Routing and status codes are tested for important endpoints.
2. Validation failures and authorization failures are covered.
3. The controller calls the expected service with the expected input.
4. Redirects, rendered view names, response DTOs, and flash/model-state behavior are tested where applicable.
5. Critical request flows have integration coverage.

## What to Avoid

- Do not put SQL, ORM queries, or repository-heavy logic directly in controller actions.
- Do not pass raw request objects into domain models.
- Do not let controllers become the place where all business rules collect.
- Do not expose stack traces or internal exception details to users.
- Do not make views depend on controller-local variables that are hard to trace.
