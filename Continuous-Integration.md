[← Back to Sprint 1](Sprint-1)

# Continuous Integration

## Purpose

This page defines the Continuous Integration (CI) strategy for the Brevetto project.

The objective is to automate the validation of every Pull Request so that the `main` branch remains executable and verifiable.

The CI pipeline must reflect the monorepo architecture and validate each application and infrastructure component according to its applicable checks.

---

## Continuous Integration Strategy

Continuous Integration is performed through the Pull Request workflow.

Every Pull Request targeting `main` must trigger the applicable validation jobs before the change can be integrated.

The CI process is organized according to the main components of the repository:

```text
Continuous Integration
│
├── Frontend
│   ├── Install dependencies
│   ├── Lint
│   ├── Type checking
│   └── Build
│
├── Backend and Worker
│   ├── Install dependencies
│   ├── Django system checks
│   ├── Backend tests
│   ├── Ruff
│   ├── mypy
│   └── pytest
│
└── Infrastructure
    └── Docker Compose validation
```

The checks that are already available in the project and the checks planned for future phases are identified separately in this document.

The repository is a monorepo with `frontend/` and `backend/` at the root. The
Docker Compose definition is stored in `docker-compose.yml` at the repository
root.

---

## 1. Frontend

The frontend is located in:

```text
frontend
```

The minimum CI pipeline for the frontend is:

```bash
npm ci
npm run lint
npm exec tsc -- --noEmit
npm run build
```

### Dependency Installation

Dependencies must be installed using:

```bash
npm ci
```

This command uses the project's lock file to install the declared dependency versions in a reproducible way.

### Linting

The frontend linting script must be executed with:

```bash
npm run lint
```

Linting errors must cause the corresponding CI job to fail.

### Type Checking

TypeScript type checking is performed without generating output:

```bash
npm exec tsc -- --noEmit
```

Type errors must cause the CI job to fail.

### Build

The frontend must be compiled using:

```bash
npm run build
```

A build failure must cause the CI job to fail.

---

## 2. Backend and Worker

The backend and worker are Python components of the monorepo.

The backend is located in `backend/`. The initial validation can be executed
from the repository root with:

```bash
python -m pip install -r backend/requirements.txt
python backend/manage.py check
```

### Django System Checks

Django configuration and application consistency are validated with:

```bash
python backend/manage.py check
```

This check must complete successfully before the Pull Request can be integrated.

### Backend Tests

Backend tests are executed with `pytest`, using the repository configuration in
`backend/pytest.ini`. For the current US-001 integration setup, PostgreSQL,
Redis, and MinIO are started by Docker Compose and pytest runs in the backend
container:

```bash
cp .env.example .env
docker compose up -d db redis minio
docker compose run --rm --entrypoint pytest backend -q
```

For a focused user-story run:

```bash
docker compose run --rm --entrypoint pytest backend apps/documents/tests/test_filing_sequence.py -q
```

The tests validate the behavior of the backend application and its database
integration.

### Future Python Checks

When the corresponding tools are incorporated into the project, CI must also execute:
- **Ruff**
- **mypy**

These checks should cover the applicable Python code under:

```text
backend
```

The implementation of these checks must follow the standards defined in the Static Code Analysis documentation.

---

## 3. Infrastructure

Infrastructure configuration is validated from:

```text
docker-compose.yml
```

The minimum infrastructure validation is:

```bash
cp .env.example .env
docker compose config
```

This verifies that the Docker Compose configuration is valid and can be resolved successfully. An invalid Compose configuration must cause the CI job to fail.

### Integration Validation

As the CI pipeline evolves, integration validation should verify that the services required by the application can communicate correctly.

The integration environment should include the services required by the architecture, including:
- API
- PostgreSQL
- Redis
- Worker

The integration validation should verify the communication between the services that participate in the corresponding workflow.

Tests that require external services such as Gemini or S3 must use dedicated CI credentials and test services. Developer credentials must never be used in CI.

---

## 4. Pull Request Rules

CI is executed for every Pull Request targeting:

```text
main
```

The Pull Request must not be merged when a required CI check fails. The CI process therefore acts as a required validation gate between a working branch and the main branch.

The expected workflow is:

```text
Working Branch
      |
      v
Pull Request
      |
      v
   CI Pipeline
      |
      +--> Frontend checks
      |
      +--> Backend checks
      |
      +--> Infrastructure checks
      |
      v
 Required checks pass
      |
      v
   Code Review
      |
      v
     main
```

---

## 5. Secrets and Sensitive Configuration

Secrets required by CI must be stored using:
- **GitHub Actions Secrets**; or
- The equivalent secure secret-management mechanism provided by the CI platform.

The following values must not be committed to the repository:
- `.env`
- Gemini API keys
- PostgreSQL credentials
- S3 credentials
- Access tokens
- Other application secrets

CI jobs must obtain sensitive values from the configured secret-management mechanism rather than from files committed to the repository. Developer-specific credentials must never be used as CI secrets.

---

## 6. Reproducibility

CI jobs should produce reproducible results. The project should:
- Use lock files when available;
- Fix dependency versions when appropriate;
- Avoid relying on undeclared local dependencies;
- Use consistent versions of the tools required by the pipeline;
- Avoid depending on the developer's local environment.

For frontend dependencies, `npm ci` should be preferred because it installs dependencies according to the project's lock file. Python and infrastructure dependencies should follow the same principle as the project's dependency configuration evolves.

---

## 7. CI Pipeline Evolution

The CI strategy will evolve as additional project capabilities are implemented.

### Phase 1 — Initial Validation
The initial CI pipeline includes:

```text
Frontend
├── Lint
├── Type checking
└── Build

Backend
├── manage.py check
└── Focused pytest execution

Infrastructure
└── docker compose config
```

### Phase 2 — API Validation
The CI pipeline will be extended with:

```text
Backend
├── Full pytest execution
└── Test migration application
```

This phase strengthens validation of backend behavior and database changes.

### Phase 3 — Extended Application Validation
The CI pipeline will incorporate validation for:

```text
Backend and Worker
├── Celery
├── Storage
├── Audit functionality
└── Additional application states and workflows
```

The corresponding automated tests should be added as these capabilities are implemented.

### Phase 4 — Deployment Validation
The deployment-oriented pipeline will include:
- Docker image scanning
- Integration tests
- Ephemeral integration services

This phase extends CI beyond source-code validation and verifies the behavior of deployable system components.

---

## 8. Definition of Done

A backlog task is ready for integration when:
- The applicable CI checks pass.
- The new or modified behavior includes appropriate tests.
- Required configuration changes are included.
- Required migrations are included and validated when applicable.
- Documentation is updated when the change modifies a contract, workflow, or architectural decision.
- No developer secrets or sensitive configuration have been committed.

The Definition of Done applies to the scope of the individual backlog task and therefore only requires the CI checks relevant to the components affected by the change.

---

## 9. CI Responsibilities

The CI pipeline is responsible for automatically verifying the technical conditions required before integration.

The **developer** is responsible for:
- Implementing the change;
- Running applicable checks locally;
- Adding or updating tests;
- Addressing CI failures;
- Updating required documentation.

The **Pull Request reviewer** is responsible for reviewing the implementation, scope, and evidence provided by the developer.

CI does not replace code review or functional validation. It provides an automated verification layer that complements these activities.

---

## 10. Current and Planned Checks

| Component | Check | Status |
|---|---|---|
| Frontend | `npm ci` | Initial |
| Frontend | `npm run lint` | Initial |
| Frontend | `npm exec tsc -- --noEmit` | Initial |
| Frontend | `npm run build` | Initial |
| Backend | `python backend/manage.py check` | Initial |
| Backend | Focused `pytest` for the active story | Initial |
| Backend | Full `pytest` suite | Planned |
| Backend | Test migration application | Planned |
| Backend | Ruff | Planned |
| Backend | mypy | Planned |
| Infrastructure | `docker compose config` | Initial |
| Integration | API + PostgreSQL + Redis + Worker | Planned |
| Deployment | Docker image scanning | Planned |
| Deployment | Ephemeral integration tests | Planned |

---

## References

The Continuous Integration strategy is based on the development workflow and tooling documented for the project:

- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [npm CI Documentation](https://docs.npmjs.com/cli/v10/commands/npm-ci)
- [Django Testing Documentation](https://docs.djangoproject.com/en/5.0/topics/testing/)
- [Django System Check Framework](https://docs.djangoproject.com/en/5.0/ref/checks/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)

The specific pipeline stages, required checks, failure conditions, secrets policy, and phased implementation described in this document are project conventions adopted by Brevetto.