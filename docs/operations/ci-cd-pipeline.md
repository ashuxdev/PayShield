# PayShield — Advanced CI/CD Pipeline Guide

PayShield uses a multi-stage GitHub Actions pipeline defined in [.github/workflows/ci-cd.yml](file:///s:/PayShield/PayShield/.github/workflows/ci-cd.yml) paired with multi-stage non-root Dockerfiles ([backend/Dockerfile](file:///s:/PayShield/PayShield/backend/Dockerfile), [frontend/Dockerfile](file:///s:/PayShield/PayShield/frontend/Dockerfile)).

## Pipeline Stages

```mermaid
flowchart LR
    PR["Push / PR"] --> Backend["backend-ci\n(Java 21, mvn test, ArchUnit)"]
    PR --> Frontend["frontend-ci\n(Node 20, Vitest, Vite Build)"]
    PR --> Sec["security-scan\n(Gitleaks + Trivy SARIF)"]

    Backend --> E2E["postgres-e2e-and-k6\n(PostgreSQL 16 + Flyway + Playwright + k6)"]
    Frontend --> E2E

    E2E --> Images["build-and-push-images\n(GHCR Buildx + GHA Cache)"]
    Sec --> Images

    Images --> Staging["deploy-staging\n(Protected Environment Gate)"]
```

## Quality & Security Gates
1. **`backend-ci`**: Executes all JUnit 5, Spring Boot integration, security hardening, and ArchUnit boundary tests (`mvn -B test`).
2. **`frontend-ci`**: Runs Vitest (`npm test`), TypeScript typechecking (`tsc -b`), and Vite production bundling.
3. **`postgres-e2e-and-k6`**: Spins up `postgres:16-alpine`, validates Flyway `V1`–`V5` migrations, waits for `/actuator/health/readiness`, executes Playwright browser E2E tests, and runs `k6` `baseline` and `concurrent_idempotency` profiles.
4. **`security-scan`**: Runs Gitleaks secret detection and Trivy `CRITICAL`/`HIGH` vulnerability scanning with SARIF upload to GitHub Security.
5. **`build-and-push-images`**: Builds and pushes immutable SHA-tagged images to `ghcr.io` on `main`/`master` or `v*` tags.
6. **`deploy-staging`**: Gated by GitHub `staging` environment approvals/secrets.
