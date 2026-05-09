# Testing Guidelines

Testing an MVC RESTful API means checking behavior at several levels: domain logic, services, repositories, controllers, JSON contracts, and full HTTP flows. The goal is confidence in the API behavior, not a test for every implementation detail.

## Best Practices

1. **Test Business Rules Close to the Model**: Unit test entities, value objects, policies, and domain services where business rules live.
2. **Test Services as Use Cases**: Verify orchestration, transaction behavior, authorization decisions, idempotency, and error handling in service tests.
3. **Test Repositories with Real Persistence When Practical**: Integration test important queries and mappings against the actual database engine or a close substitute.
4. **Test Controllers at the Boundary**: Verify routing, binding, validation failures, authorization failures, status codes, headers, and JSON response shapes.
5. **Test DTO and Resource Mapping**: Check that response DTOs/resources expose the intended fields and hide internal fields.
6. **Use End-to-End HTTP Tests for Critical Paths**: Cover registration, login, checkout, admin approval, webhook handling, or other high-value API flows.
7. **Keep Test Data Intentional**: Use factories, fixtures, builders, or seeds that make the scenario clear.
8. **Make Tests Deterministic**: Control time, random values, external services, generated IDs, and background jobs in tests.
9. **Run Tests in CI**: Keep the main test suite automated and fast enough to run on every change.
10. **Add Regression Tests for Bugs**: When fixing a bug, add a test that would have failed before the fix.

## Test Types

1. **Unit Tests**: Fast tests for isolated functions, models, validators, mappers, and services.
2. **Integration Tests**: Tests that verify collaboration with the database, framework, file system, queue, or external adapter.
3. **Controller Tests**: Tests focused on request and response behavior.
4. **Contract Tests**: Tests focused on JSON response shapes, error bodies, and API documentation alignment.
5. **End-to-End Tests**: HTTP-level tests that exercise complete API flows.
6. **Performance Tests**: Load, stress, or profiling tests for critical endpoints.
7. **Security Tests**: Checks for access control, injection, CSRF where applicable, CORS, rate limiting, dependency vulnerabilities, and configuration risks.

## Validation Checklist

1. Core business rules have unit tests.
2. Important service workflows have success and failure tests.
3. Critical queries and mappings have integration coverage.
4. Controllers test validation, authorization, status codes, headers, and JSON bodies.
5. Critical API flows have end-to-end coverage.
6. Test data is isolated and repeatable.
7. CI runs the expected test suite.

## What to Avoid

- Do not rely only on end-to-end tests for business rules.
- Do not mock the code under test so heavily that behavior is no longer verified.
- Do not share mutable test data across unrelated tests.
- Do not ignore failure paths such as invalid input, not-found records, forbidden access, conflicts, and rate limits.
- Do not let slow or flaky tests become the normal development experience.
