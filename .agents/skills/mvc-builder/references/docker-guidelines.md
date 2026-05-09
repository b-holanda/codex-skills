# Docker Guidelines

Docker can make MVC applications easier to run consistently across development, testing, and deployment environments. Use it to package the application runtime, supporting services, and repeatable setup steps without hiding configuration or security assumptions.

## Best Practices

1. **Use Official Base Images**: Start from maintained base images and pin versions instead of relying on `latest`.
2. **Use Multi-Stage Builds**: Keep build tools out of runtime images when the language and framework support it.
3. **Minimize the Build Context**: Add a `.dockerignore` file to exclude dependencies, VCS metadata, local artifacts, and secrets.
4. **Optimize Layer Caching**: Copy dependency manifests before source code so dependency installation can be cached.
5. **Run as a Non-Root User**: Use a least-privilege runtime user whenever possible.
6. **Expose Configuration Through Environment Variables**: Do not bake environment-specific settings or secrets into images.
7. **Add Health Checks**: Provide a health endpoint or command so orchestrators can detect unhealthy containers.
8. **Keep Images Small**: Remove package-manager caches and unnecessary build artifacts from runtime images.
9. **Document Runtime Ports and Commands**: Make the expected entrypoint, port, and required variables easy to find.
10. **Scan Images and Dependencies**: Use image scanning in CI or release workflows when possible.

## Docker Compose

1. Use Compose for local development stacks that include databases, queues, caches, or mail testing tools.
2. Keep production-only secrets out of Compose files committed to the repository.
3. Use named volumes for persistent local service data.
4. Use service health checks when one service depends on another being ready.
5. Provide a `.env.example` file for local configuration values.

## MVC-Specific Guidance

1. Keep web, worker, migration, and scheduled-task commands explicit.
2. Run database migrations as a deliberate command or release step, not as a hidden side effect unless the team expects that behavior.
3. Mount source code only in development containers.
4. Keep static asset build steps reproducible in the Docker build or CI pipeline.
5. Make test containers use isolated databases or disposable schemas.

## Validation Checklist

1. The image builds from a clean checkout.
2. Secrets are not copied into the image.
3. The application can start with documented environment variables.
4. Health checks match a real application readiness signal.
5. Compose can start the required local services.
6. Runtime image size and permissions are appropriate for the project.

## What to Avoid

- Do not use `latest` tags for reproducible builds.
- Do not copy `.env`, `.git`, local dependency folders, or build caches into images.
- Do not run production containers as root when the runtime can avoid it.
- Do not make containers depend on undeclared host machine tools.
- Do not hide failing migrations or startup errors behind broad shell scripts.
