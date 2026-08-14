[← Back to Sprint 0](Sprint-0)

# Architecture Components & Stack

## Purpose

This page defines the main architectural components of the Brevetto platform, the technologies selected for each component, and their intended purpose within the system.

---


- **Frontend (Internal Web & Portal)**:
  - *Technology*: Next.js with TypeScript and React.
  - *Purpose*: Provides reactive user interfaces, type safety, and optimized routing for both internal management and the public filing portal.
- **Backend (REST API / GraphQL)**:
  - *Technology*: Python using Django (Django REST Framework) + Celery.
  - *Purpose*: Enables rapid relational domain modeling, API exposure, and background execution of heavy computational tasks.
- **Relational Database**:
  - *Technology*: PostgreSQL.
  - *Purpose*: Guarantees referential integrity for complex domain relationships, filing sequence generation, and immutable audit trails.
- **Message Broker & Task Queue**:
  - *Technology*: Redis.
  - *Purpose*: Manages asynchronous task distribution by queuing heavy processing workloads to Celery Workers.
- **Object Storage**:
  - *Technology*: AWS S3 (or MinIO for local/private environments).
  - *Purpose*: Secure, scalable, and independent storage for heavy files (PDFs and images) without bottlenecking web and DB servers.
- **Extraction & AI Engine**:
  - *Technology*: Google Gemini API (Google AI Studio).
  - *Purpose*: Multimodal processing, advanced OCR, and intelligent free-text categorization.
- **Infrastructure & Containerization**:
  - *Technology*: Docker & Docker Compose.
  - *Purpose*: Containerizes frontend, backend, database, Redis, and workers, ensuring environment parity between development and production.


## Architecture Stack Summary

| Component | Technology | Main Purpose |
|---|---|---|
| Frontend | Next.js, TypeScript, React | Internal management and public filing interfaces |
| Backend | Python, Django, Django REST Framework, Celery | API, domain modeling, and background processing |
| Relational Database | PostgreSQL | Relational data integrity, filing sequences, and audit trails |
| Message Broker & Task Queue | Redis | Asynchronous task distribution |
| Object Storage | AWS S3 / MinIO | Scalable storage for PDFs and images |
| Extraction & AI Engine | Google Gemini API (Google AI Studio) | Multimodal processing, OCR, and categorization |
| Infrastructure & Containerization | Docker & Docker Compose | Environment consistency and service containerization |
