# Domain Model

## Purpose

The domain model defines the main business entities involved in the Brevetto platform and the relationships between them.

These entities represent the core concepts required to manage users, clients, contracts, document records, documents, document types, filing information, and audit history.

---

## Core Business Entities
- **User**: Manages access, permissions, and roles.
- **Client**: Natural person or corporate entity owner of the contract.
- **Contract**: Core business entity; links a client to a document file record.
- **Record (Expediente)**: Logical grouping of documentation related to a contract.
- **Document**: Stores metadata of the digital/physical file (filename, status, storage location).
- **DocumentType**: Categorization of documents (Invoice, Official Letter, ID, Minutes, etc.).
- **Filing (Radicado)**: Auto-generated and immutable unique identifier for incoming documents.
- **Audit**: Historical log of events and system transactions.

## Class Diagram

```mermaid
classDiagram
    %% DATA MODELS (Entities)
    class Client {
        +UUID id
        +String name
        +String identification
    }
    class Contract {
        +UUID id
        +String contract_number
        +String status
    }
    class Record {
        +UUID id
        +Date creation_date
    }
    class Document {
        +UUID id
        +String file_name
        +String storage_url
        +String validation_status
    }
    class DocumentType {
        +UUID id
        +String name
    }
    class Filing {
        +String filing_number
        +DateTime date_time
    }
    class Audit {
        +UUID id
        +DateTime date_time
        +String action
    }

    %% SERVICES (Business Logic)
    class DocumentManagementService {
        <<Service>>
        +uploadNewDocument(file: File, user: User) Document
        +approveManualClassification(docId: UUID, typeId: UUID) Boolean
        +searchDocumentsByContract(contractId: UUID) List~Document~
    }
    class AIAnalysisService {
        <<Service>>
        +analyzeMetadata(file: File) JSON
        +suggestTypeAndContract(extractedText: String) JSON
    }
    class StorageService {
        <<Service>>
        +uploadFileToS3(file: File) String
        +generateSecureDownloadUrl(path: String) String
    }

    %% DATA RELATIONSHIPS
    Client "1" -- "*" Contract : owns
    Contract "1" -- "1" Record : holds
    Record "1" -- "*" Document : contains
    Document "*" -- "1" DocumentType : classified as
    Document "1" -- "1" Filing : generates
    Document "1" -- "*" Audit : logs

    %% SERVICE DEPENDENCIES
    DocumentManagementService ..> AIAnalysisService : uses for classification
    DocumentManagementService ..> StorageService : uses for storage
    DocumentManagementService ..> Document : manages
```
