[← Back to Sprint 1](Sprint-1)


# Security Analysis

## Purpose

This page defines the security analysis and security practices adopted by the Brevetto project.

The objective is to reduce security risks in a platform that handles documents, personal data, authentication, uploaded files, and external services.

Security is treated as part of the development process rather than as an activity performed only before deployment.

The controls defined on this page apply to application code, dependencies, configuration, containers, infrastructure, and security incidents.

---

## Security Strategy

The Brevetto security strategy is based on preventive controls that are applied throughout the software development lifecycle.

The main areas covered are:

1. Dependency security.
2. Application code and configuration.
3. File and document security.
4. Authentication and authorization.
5. Container security.
6. Secret management.
7. Security incident response.

Security checks should be automated whenever practical and should complement manual code review and functional testing.

---

# 1. Dependency Security

Third-party dependencies must be checked periodically and through the CI pipeline when the corresponding automation is available.

The project uses:

- `pip-audit` for Python dependencies.
- `npm audit` for frontend dependencies.

### Python Dependencies

The Python dependency audit can be executed with:

```powershell
python -m pip install pip-audit
pip-audit -r apps/api/requirements.txt
```

This check identifies known vulnerabilities associated with the Python dependencies declared by the backend.

When worker-specific dependencies are introduced, the corresponding dependency set should also be included in the audit.

### Frontend Dependencies

Frontend dependencies can be audited with:

```bash
npm audit --prefix apps/web
```

The audit should be performed against the dependency tree used by the application.

### Vulnerability Handling

Identified vulnerabilities must be:

- updated when a secure version is available;
- mitigated when an immediate update is not possible; or
- documented with a justification and review date when the vulnerability cannot immediately be resolved.

Security warnings must not be ignored solely to keep the CI pipeline green.

Exceptions should identify:

- the affected dependency;
- the vulnerability;
- the reason the vulnerability cannot currently be resolved;
- the mitigation being applied;
- the date for reassessment.

---

# 2. Application Code and Configuration

Security controls must be implemented at the application level and must not depend exclusively on frontend behavior.

### Input Validation

The backend should use Django's validation mechanisms, ORM, and serializers when processing application data.

Raw SQL constructed through string concatenation should be avoided. For example, database operations should use the Django ORM rather than constructing queries from untrusted input.

Application inputs should be validated according to their expected:

- type;
- format;
- length;
- allowed values;
- relationships with other data.

### Authentication and Credentials

Authentication credentials and security-sensitive configuration must not be committed to the repository.

The following values must remain outside version-controlled source code:

- JWT secrets
- Passwords
- API keys
- Database credentials
- S3 credentials
- Private keys
- External service credentials

Secrets should be provided through environment variables or an appropriate secret-management mechanism.

Compromised credentials must be revoked or rotated as part of the incident response process.

### Django Configuration

Shared and production environments must not run with debugging enabled.

The project should use:

```env
DJANGO_DEBUG=false
```

in shared or production environments.

Django `ALLOWED_HOSTS` must be restricted to the hosts required by the application.

CORS configuration must also be restricted to the origins required by the system rather than allowing unrestricted origins.

### Authorization

Authorization must be enforced by the backend API. Permissions should be evaluated according to the authenticated user's role and the operation being requested.

Frontend controls such as hiding a button are not considered a security control.

For example:

```text
Frontend
    |
    | request
    v
API
    |
    +--> Authentication
    |
    +--> Authorization
    |
    v
Resource
```

An API endpoint must independently verify whether the authenticated user is authorized to perform the requested operation.

---

# 3. File and Document Security

Brevetto handles uploaded documents, so file processing requires additional security controls.

Every uploaded file should be validated according to:

- file extension;
- MIME type;
- file size;
- expected content;
- applicable business rules.

Validation must be performed by the backend rather than relying exclusively on client-side validation. Client-side restrictions improve user experience but must not be considered a security boundary.

### Document Storage

Documents should be stored in the project's configured object storage, such as S3 or MinIO. Documents should not be committed to the source repository.

The application should also avoid storing complete document binaries directly inside the relational database unless there is an explicit architectural decision that justifies this approach.

The storage strategy should define appropriate access controls and credentials for the services that interact with stored documents.

### Logging

Application logs must not expose sensitive information.

The following information must not be written to logs:

- Authentication tokens
- API keys
- Passwords
- Private credentials
- Complete documents
- Unnecessary personal data

Logs should contain enough information to diagnose application behavior while minimizing exposure of confidential or personal information.

When a document or user must be referenced in a log, a non-sensitive identifier should be preferred over the complete content.

---

# 4. Container Security

Container security applies to Docker images, Dockerfiles, and the runtime configuration used by the project.

### Image Scanning

When deployment images are available, they should be scanned using a tool such as Trivy or an equivalent vulnerability scanner.

The objective is to identify known vulnerabilities in:

- operating system packages;
- application dependencies;
- installed binaries;
- container configuration.

Image scanning should become part of the CI/CD process when deployment images are introduced.

### Base Images

Docker images should use small and maintained base images when compatible with the application.

Base images should be kept updated and should use explicit versions or controlled tags whenever practical. This reduces unnecessary packages and helps maintain reproducible builds.

### Container User

Application processes should run as a non-root user when compatible with the application and its required operations.

Running containers without unnecessary root privileges reduces the potential impact of a container compromise.

### Docker Build Context

Sensitive files must not be included in the Docker build context.

The following files must not be copied into deployment images:

- `.env`
- Private keys
- Developer credentials
- Local secrets
- User-uploaded documents

The project's `.dockerignore` configuration should be maintained to prevent unnecessary or sensitive files from entering the build context.

### Network Exposure

Services should expose only the ports required for the intended environment.

During local development, services such as PostgreSQL and Redis may be accessible according to the development configuration.

For shared or production environments, unnecessary service ports should not be publicly exposed. Services should communicate through the internal container network whenever possible.

---

# 5. Security in External Services

Brevetto may interact with external services such as Gemini and S3-compatible storage.

Credentials for these services must be provided through secure configuration mechanisms.

External service credentials must:

- never be committed to the repository;
- not be written directly into source code;
- not be included in Docker images;
- not be exposed through application logs.

CI environments must use dedicated credentials and test resources when external services are required for automated validation. Developer credentials must not be reused as CI credentials.

---

# 6. Security Analysis in CI

Security checks should be integrated into Continuous Integration as the project matures.

The expected security checks include:

```text
Pull Request
    |
    +--> Python dependency audit
    |
    +--> Frontend dependency audit
    |
    +--> Static code analysis
    |
    +--> Container image scanning
    |
    v
Security validation
```

The initial dependency checks are:

```bash
pip-audit -r apps/api/requirements.txt

npm audit --prefix apps/web
```

Container scanning will be incorporated when deployment images are available.

Security analysis complements the checks defined in the Static Code Analysis and Continuous Integration pages.

---

# 7. Security Incident Response

Security vulnerabilities must be handled through a controlled process.

The expected incident workflow is:

1. Report the vulnerability without publishing secrets or sensitive data.
2. Evaluate the potential impact and affected components.
3. Revoke or rotate compromised credentials when applicable.
4. Correct the vulnerability or update the affected dependency.
5. Add a preventive test or security check when appropriate.
6. Document the resolution.
7. Run the relevant security checks again to verify the correction.

The incident report should contain enough information to reproduce and resolve the issue without exposing sensitive information.

### Credential Compromise

If a credential is suspected to be compromised, it must not simply be removed from the repository and considered resolved.

The affected credential should be:

1. Revoked or disabled.
2. Replaced with a new credential.
3. Updated in the appropriate secure configuration.
4. Removed from logs or other exposed locations when possible.
5. Verified through the relevant security checks.

Historical credentials should not be reused after confirmed compromise.

---

# 8. Security Review Checklist

The following checklist can be used during Pull Request review.

### Dependencies
- [ ] Dependencies have been checked for known vulnerabilities.
- [ ] New dependencies have a justified purpose.
- [ ] Critical vulnerabilities are not being ignored without documentation.

### Application
- [ ] Inputs are validated by the backend.
- [ ] Database access uses safe query mechanisms.
- [ ] Authentication is enforced where required.
- [ ] Authorization is enforced by the API.
- [ ] Debug mode is disabled in shared or production environments.
- [ ] `ALLOWED_HOSTS` and CORS are appropriately restricted.

### Files
- [ ] File extension is validated.
- [ ] MIME type is validated.
- [ ] File size is restricted.
- [ ] File content is validated where applicable.
- [ ] Documents are stored using the configured storage system.
- [ ] Sensitive document contents are not written to logs.

### Secrets
- [ ] No `.env` files have been committed.
- [ ] No API keys or tokens have been committed.
- [ ] No database credentials have been committed.
- [ ] No S3 credentials have been committed.
- [ ] No private keys have been committed.

### Containers
- [ ] Docker build context does not contain sensitive files.
- [ ] Base images are maintained.
- [ ] Containers use non-root users where applicable.
- [ ] Unnecessary ports are not exposed.
- [ ] Deployment images are scanned when available.

---

# 9. Current Status

The repository currently contains example environment variables and the base application dependencies.

The following security controls still need to be automated or expanded:

- `pip-audit` execution.
- `npm audit` execution.
- Automated security analysis in CI.
- Static security analysis of application code where applicable.
- Container image vulnerability scanning.
- Extended security validation for external services.

Until these controls are fully automated, the practices defined on this page represent the expected security controls for the corresponding backlog tasks.

---

# 10. Definition of Done

A security-related task is ready for integration when:

1. Applicable security checks pass.
2. Relevant dependencies have been reviewed for known vulnerabilities.
3. Sensitive configuration is not committed to the repository.
4. Appropriate validation and authorization controls are implemented.
5. New security-sensitive behavior includes preventive tests when applicable.
6. Required documentation has been updated.
7. Any accepted security exception is documented with its justification and review date.

For changes involving files, authentication, authorization, external services, or personal data, the corresponding security considerations must be explicitly reviewed before integration.

---

## References

The security practices described on this page are based on official documentation and recognized security guidance.

- **OWASP Top 10**: Recognized community guidance describing common categories of web application security risks.
- **Django Security**: Official Django documentation covering security considerations for Django applications.
- **Django Deployment Checklist**: Official Django checklist for reviewing security and deployment settings.
- **pip-audit Documentation**: Documentation for auditing Python environments and dependency requirements against known vulnerabilities.
- **npm Audit Documentation**: Official npm documentation for identifying known vulnerabilities in project dependencies.
- **Trivy Documentation**: Documentation for vulnerability and security scanning of container images, filesystems, repositories, and related artifacts.
- **OWASP File Upload Cheat Sheet**: Security guidance for safely handling file uploads, including validation and storage considerations.
- **OWASP Logging Cheat Sheet**: Security guidance for application logging and avoiding inappropriate exposure of sensitive information.

The specific tools, thresholds, workflow, and Definition of Done described in this document are project conventions adopted by Brevetto. The referenced standards provide the technical and security guidance on which those conventions are based.