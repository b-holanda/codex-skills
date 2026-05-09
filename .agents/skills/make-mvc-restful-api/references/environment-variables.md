# Environment Variables Guidelines

Environment variables keep configuration outside the codebase. In MVC applications, they are commonly used for database connections, secret keys, external service endpoints, feature flags, ports, and environment names.

## Best Practices

1. **Use Environment Variables for Configuration**: Store deployment-specific values outside source code.
2. **Keep Secrets Out of Version Control**: Never commit real passwords, API keys, private keys, or production tokens.
3. **Provide an Example File**: Commit a `.env.example` file that documents required keys without real secrets.
4. **Validate Required Variables at Startup**: Fail fast when required configuration is missing or malformed.
5. **Use Descriptive Names**: Prefer names like `DATABASE_URL`, `SESSION_SECRET`, and `REDIS_URL` over ambiguous abbreviations.
6. **Use Secret Managers in Production**: Prefer platform secret stores, cloud secret managers, or Vault-like systems for sensitive production values.
7. **Rotate Secrets Deliberately**: Plan how credentials can be rotated without downtime.
8. **Avoid Logging Secrets**: Redact environment-derived secrets in logs, errors, and diagnostics.
9. **Separate Public and Private Variables**: Client-exposed build variables must never contain secrets.
10. **Document Defaults**: Make safe defaults explicit and avoid production-like defaults in development examples.

## Common Variables

1. `APP_ENV` or `NODE_ENV` for environment selection.
2. `PORT` for the HTTP listener port.
3. `DATABASE_URL` or equivalent database connection settings.
4. `SESSION_SECRET`, `JWT_SECRET`, or framework-specific signing keys.
5. External API base URLs and credentials.
6. Cache, queue, object storage, and mail service settings.
7. Feature flags and operational toggles.

## Validation Checklist

1. Required variables are documented.
2. Local example values are safe and non-secret.
3. Startup validation fails clearly when configuration is invalid.
4. Tests use isolated configuration.
5. Client-side bundles do not expose server-only secrets.
6. Logs and error reports redact secret values.

## What to Avoid

- Do not hardcode secrets in source code.
- Do not commit `.env` files with real values.
- Do not rely on missing variables silently falling back to unsafe defaults.
- Do not expose server secrets in browser code.
- Do not store large structured application state in environment variables.
