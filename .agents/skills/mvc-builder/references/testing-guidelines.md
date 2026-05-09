# Testing Guidelines

Testing an MVC application means checking behavior at several levels: domain logic, services, repositories, controllers, views, and full user flows. The goal is confidence in the application, not a test for every implementation detail.

## Best Practices

1. **Test Business Rules Close to the Model**: Unit test entities, value objects, policies, and domain services where business rules live.
2. **Test Services as Use Cases**: Verify orchestration, transaction behavior, authorization decisions, and error handling in service tests.
3. **Test Repositories with Real Persistence When Practical**: Integration test important queries and mappings against the actual database engine or a close substitute.
4. **Test Controllers at the Boundary**: Verify routing, binding, validation failures, authorization failures, redirects, response codes, and response shapes.
5. **Test Views for Critical Rendering**: Check important templates, forms, escaped content, empty states, and permission-based controls.
6. **Use End-to-End Tests for Critical Paths**: Cover login, checkout, registration, admin approval, or other high-value user journeys.
7. **Keep Test Data Intentional**: Use factories, fixtures, builders, or seeds that make the scenario clear.
8. **Make Tests Deterministic**: Control time, random values, external services, and background jobs in tests.
9. **Run Tests in CI**: Keep the main test suite automated and fast enough to run on every change.
10. **Add Regression Tests for Bugs**: When fixing a bug, add a test that would have failed before the fix.

## Test Types

1. **Unit Tests**: Fast tests for isolated functions, models, validators, and services.
2. **Integration Tests**: Tests that verify collaboration with the database, framework, file system, queue, or external adapter.
3. **Controller Tests**: Tests focused on request and response behavior.
4. **View Tests**: Tests focused on rendered templates or components.
5. **End-to-End Tests**: Browser or HTTP-level tests that exercise complete user flows.
6. **Performance Tests**: Load, stress, or profiling tests for critical paths.
7. **Security Tests**: Checks for access control, injection, CSRF, XSS, dependency vulnerabilities, and configuration risks.

## Validation Checklist

1. Core business rules have unit tests.
2. Important service workflows have success and failure tests.
3. Critical queries and mappings have integration coverage.
4. Controllers test validation, authorization, and response behavior.
5. Critical user journeys have end-to-end coverage.
6. Test data is isolated and repeatable.
7. CI runs the expected test suite.

## What to Avoid

- Do not rely only on end-to-end tests for business rules.
- Do not mock the code under test so heavily that behavior is no longer verified.
- Do not share mutable test data across unrelated tests.
- Do not ignore failure paths such as invalid input, not-found records, forbidden access, and conflicts.
- Do not let slow or flaky tests become the normal development experience.
