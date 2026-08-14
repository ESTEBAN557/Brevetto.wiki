[← Back to Sprint 0](Sprint-0)

# Component Diagram & System Workflows

## Purpose

This page describes the main architectural components of the Brevetto platform and the workflows that define how documents are received, processed, classified, stored, and associated with their corresponding digital records.

The diagrams illustrate the interaction between the frontend, backend, asynchronous processing components, persistence services, object storage, and AI services.

---

## System Architecture Diagram

```mermaid
flowchart TD
    subgraph PresentationLayer [Frontend - Next.js]
        Portal[Internal / External Web Portals]
    end

    subgraph BusinessLayer [Backend - Django]
        API[REST API / Controllers]
        Celery[Asynchronous Workers - Background Tasks]
    end

    subgraph PersistenceAndIntegration [Persistence & Integration]
        DB[(PostgreSQL)]
        Redis[(Redis - Message Broker)]
        S3[(AWS S3 / Storage)]
        Gemini[Google Gemini API]
    end

    Portal <--> |1. HTTP Request| API
    API --> |2. Save 'Pending' status| DB
    API --> |3. Push task to queue| Redis
    Redis --> |4. Deliver task| Celery
    Celery <--> |5. Upload file in background| S3
    Celery <--> |6. Analyze with AI| Gemini
    Celery --> |7. Update status to 'Processed'| DB
```

### Architectural Rationale
A **decoupled, service-oriented architecture** is implemented:
- **Frontend/Backend Decoupling**: Next.js communicates with Django via REST APIs. This allows both the external web portal and internal platform to consume identical business logic without code duplication.
- **Asynchronous Processing (Redis + Celery)**: Ensures fast user response times (< 2s) during document filing while heavy S3 uploads and Gemini AI requests execute in the background.
- **AI Offloading to Gemini**: Eliminates the expense and complexity of training custom OCR models from scratch, providing instant multimodal data extraction capabilities.
- **Security & Data Integrity**: PostgreSQL guarantees strict consistency for filing numbers, relational constraints, and audit logs.
- **Containerization**: Docker encapsulates all modules for agile, reproducible deployment.

---

## Document Processing Workflow Diagram

The following workflow represents the processing of a document from reception through classification, human validation, association with the corresponding digital record, and audit registration.

```mermaid
flowchart TD
    A([Document Reception]) --> B{Source?}
    B -- Physical --> C[Scan Document]
    B -- Digital --> D[Upload to Platform]
    C --> D
    D --> E[Auto-generate Unique Filing Number]
    E --> F[API saves initial status & delegates to Worker]
    F --> G[Upload File to Object Storage]
    G --> H[Multimodal AI Processing]
    
    H --> I{Did AI extract readable data?}
    I -- Failure --> J[Route to Fully Manual Classification Queue]
    I -- Success --> K[Generate Suggested Contract & Type]
    
    K --> L[Human Validation in UI]
    L --> M{Is suggestion correct?}
    M -- No --> N[Operator corrects data]
    M -- Yes --> O
    N --> O
    J --> O[Permanently Associate to Digital Record]
    O --> P[Log Audit Entry in Database]
    P --> Q([End of Process])
```
