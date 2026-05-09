# Service Layer Guidelines

The service layer coordinates application use cases. In an MVC application, services keep controllers thin by handling business workflows, transaction boundaries, authorization checks, and collaboration between repositories, domain models, and external integrations.

## Best Practices

1. **Represent Use Cases Clearly**: Name services and methods after application actions, such as `CreateOrderService`, `RegisterUser`, or `approveInvoice`.
2. **Keep Controllers Thin**: Controllers should parse the request, call the service, and select the response. Business workflows belong in services or domain models.
3. **Keep Services Framework-Light**: Avoid coupling services to HTTP request objects, JSON serializers, cookies, sessions, or controller base classes.
4. **Use DTOs, Commands, or Input Objects**: Accept structured input that describes the use case. Do not pass loosely typed request dictionaries deep into the application.
5. **Coordinate Transactions**: A service is often the right place to start and commit a transaction when a use case changes multiple records.
6. **Delegate Domain Rules to Models**: Services should orchestrate. Entity methods, value objects, policies, or domain services should enforce domain rules when those rules belong to the domain.
7. **Centralize Authorization for Use Cases**: Check whether the current actor can perform the action before making state changes.
8. **Return Explicit Results**: Return a result object, DTO, or domain object that the controller can map to a response. Avoid returning framework-specific response objects from the service layer.
9. **Make Side Effects Obvious**: Email, queues, webhooks, file storage, and audit logs should be injected dependencies with clear names.
10. **Keep Services Small Enough to Test**: Split services when one class starts coordinating unrelated use cases or many unrelated dependencies.

## Responsibilities

The service layer commonly handles:

1. Use-case orchestration.
2. Transaction boundaries.
3. Repository coordination.
4. Authorization and policy checks.
5. Idempotency and duplicate request protection.
6. Calling external services through gateway interfaces.
7. Scheduling side effects after successful persistence.
8. Mapping domain errors to application-level results.

The service layer should not handle:

1. JSON rendering or response serialization.
2. Route parsing.
3. Raw request body parsing.
4. Database-specific query syntax when a repository can own it.
5. Detailed API response formatting.

## Error Handling

1. Use domain or application errors that describe the failure clearly.
2. Let controllers translate service errors into HTTP status codes, headers, and JSON API responses.
3. Do not swallow persistence or integration errors silently.
4. Keep validation errors separate from authorization errors, conflict errors, and unexpected failures.
5. Use retries only for operations that are safe to retry or protected by idempotency.

## Transaction Flow

1. Validate the service input at the application boundary or trust an already validated command.
2. Load required entities through repositories.
3. Check authorization and business preconditions.
4. Apply domain operations.
5. Persist changes in one transaction.
6. Commit the transaction.
7. Trigger post-commit side effects such as notifications, events, or background jobs.

## Validation Checklist

1. Services can be unit tested with fake or mocked repositories and gateways.
2. Successful use-case flows and important branch conditions are covered.
3. Validation, authorization, conflict, and not-found scenarios are tested.
4. Multi-step workflows do not persist partial state when one step fails.
5. Integration tests cover transaction behavior, ORM mapping, or external adapters when those are important to the use case.

## What to Avoid

- Do not put business workflows in controllers just because the controller receives the request first.
- Do not make services return JSON strings or framework response objects.
- Do not inject every repository into one large service class.
- Do not let services mutate data without clear transaction boundaries.
- Do not hide external side effects inside helper methods with vague names.
