# API Security Guidelines

MVC RESTful APIs need security at every boundary: request input, model binding, database access, authentication, authorization, JSON responses, integration points, and deployment configuration. Use framework security features by default and add explicit checks where the framework does not cover the risk.

## Best Practices

1. **Validate Input Server-Side**: Treat all client input as untrusted, including route params, query params, headers, and JSON bodies.
2. **Enforce Authentication and Authorization**: Check both route-level access and object-level ownership or permissions.
3. **Use Safe Token and Session Handling**: Protect bearer tokens, refresh tokens, cookies, API keys, and session settings according to the auth model.
4. **Configure CORS Deliberately**: Allow only required origins, methods, headers, and credentials behavior.
5. **Use CSRF Protection Where Applicable**: Enable CSRF defenses for cookie-authenticated browser clients and state-changing requests.
6. **Use Parameterized Queries**: Prevent SQL injection through prepared statements, ORM-safe APIs, or query parameterization.
7. **Protect Sensitive Data**: Encrypt sensitive data in transit and at rest when required by the data type and threat model.
8. **Rate Limit Sensitive Endpoints**: Protect login, password reset, token refresh, signup, search, and expensive endpoints when appropriate.
9. **Keep Dependencies Updated**: Patch frameworks, libraries, runtimes, and container base images.
10. **Log Security-Relevant Events**: Log authentication failures, access denials, suspicious input, and administrative actions without leaking secrets or tokens.

## Common Risks

1. Injection through SQL, shell commands, templates, deserializers, or interpreters.
2. Broken authentication, weak token handling, and insecure refresh flows.
3. Broken access control, including insecure direct object references.
4. Sensitive data exposure through logs, responses, repositories, or client-visible error bodies.
5. CORS misconfiguration.
6. CSRF in cookie-authenticated browser-facing APIs.
7. Security misconfiguration in framework, server, cloud, or container settings.
8. Vulnerable dependencies and unmaintained components.

## Validation Checklist

1. Mutating endpoints include CSRF protection where applicable.
2. Authorization is checked for protected actions and object ownership.
3. Database calls use safe query APIs.
4. JSON responses and errors do not expose stack traces, tokens, secrets, or internal details.
5. Secrets are externalized and not logged.
6. CORS, rate limits, auth middleware, and security headers are configured intentionally.
7. Dependency and container scans run in development or CI when available.

## What to Avoid

- Do not trust client-side validation as a security control.
- Do not expose internal exception details in API responses.
- Do not disable framework security defaults without documenting the replacement.
- Do not store passwords with reversible encryption or weak hashing.
- Do not assume route-level authentication is enough for object-level authorization.
