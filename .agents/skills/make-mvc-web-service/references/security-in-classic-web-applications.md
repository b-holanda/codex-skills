# Security Guidelines

Classic MVC web applications need security at every boundary: request input, model binding, database access, session handling, rendered output, and deployment configuration. Use framework security features by default and add explicit checks where the framework does not cover the risk.

## Best Practices

1. **Validate Input Server-Side**: Treat all client input as untrusted, even when client-side validation exists.
2. **Escape Output by Default**: Use framework template escaping to prevent cross-site scripting (XSS).
3. **Use CSRF Protection**: Enable anti-CSRF tokens for state-changing forms and cookie-authenticated requests.
4. **Enforce Access Control Server-Side**: Check authorization for every protected action and object-level access path.
5. **Use Secure Session Settings**: Set secure, HTTP-only, and same-site cookie attributes when supported.
6. **Use Parameterized Queries**: Prevent SQL injection through prepared statements, ORM-safe APIs, or query parameterization.
7. **Protect Sensitive Data**: Encrypt sensitive data in transit and at rest when required by the data type and threat model.
8. **Keep Dependencies Updated**: Patch frameworks, libraries, runtimes, and container base images.
9. **Use Safe File Upload Handling**: Validate file size, type, extension, storage path, and scanning requirements.
10. **Log Security-Relevant Events**: Log authentication failures, access denials, suspicious input, and administrative actions without leaking secrets.

## Common Risks

1. Injection through SQL, shell commands, templates, or interpreters.
2. Broken authentication and weak session management.
3. Broken access control, including insecure direct object references.
4. Cross-site scripting through unescaped user content.
5. Cross-site request forgery in cookie-authenticated flows.
6. Security misconfiguration in framework, server, cloud, or container settings.
7. Sensitive data exposure through logs, responses, repositories, or client bundles.
8. Vulnerable dependencies and unmaintained components.

## Validation Checklist

1. Forms and mutating endpoints include CSRF protection where applicable.
2. User content is escaped or sanitized before rendering.
3. Authorization is checked for protected actions and object ownership.
4. Database calls use safe query APIs.
5. Secrets are externalized and not logged.
6. Dependency and container scans run in development or CI.
7. Error pages do not expose stack traces in production.

## What to Avoid

- Do not trust client-side validation as a security control.
- Do not expose internal exception details to users.
- Do not disable framework security defaults without documenting the replacement.
- Do not store passwords with reversible encryption or weak hashing.
- Do not assume route-level authentication is enough for object-level authorization.
