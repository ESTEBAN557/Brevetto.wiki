[← Back to Sprint 0](Sprint-0)

# Primary Audience

## Purpose

This page identifies the primary users and secondary stakeholders of the Brevetto platform, describing their roles, needs, technical level, and relationship with the system.

Understanding the target audience helps define the system's usability requirements, access levels, and interaction flows.

---

## Primary Users

### Coltebienes Administrative Staff

**Role**

Coltebienes administrative staff are the employees responsible for managing documents associated with contracts and maintaining the corresponding electronic records.

**Responsibilities**

- Receive physical and digital documents.
- Scan physical documents.
- Identify the contract or client associated with each document.
- Classify documents.
- Add documents to the corresponding electronic record.
- Manage and consult contract documentation.

**Needs**

The primary need of administrative staff is to reduce the time spent on repetitive document classification and filing activities.

They also need centralized visibility of the documents and contracts managed through the platform.

**Technical Level**

Users are expected to have basic to intermediate computer skills. They are familiar with administrative processes but may not have experience with advanced digital tools.

**Interaction with Brevetto**

Administrative staff interact directly with the platform to register, process, classify, organize, and consult documents associated with contracts.

---

### Tenant Companies (Coltebienes Clients)

**Role**

Tenant companies or individuals are Coltebienes clients who rent warehouses or commercial spaces and are responsible for submitting and maintaining the documentation required for their contractual relationship.

**Responsibilities**

- Submit required documentation.
- Keep their documentation up to date.
- Renew documents when they expire or require updating.
- Review the status of their submitted documentation.

Examples of required documentation may include identification documents, Tax ID (RUT), Chamber of Commerce registration, and insurance policies.

**Needs**

Tenant companies need to know which documents they are required to submit, which documents have expired or are approaching expiration, and how to upload or renew documentation without having to visit Coltebienes offices in person.

**Technical Level**

Technical proficiency is expected to vary among users. The portal should therefore provide a simple and intuitive interface without assuming advanced technical knowledge.

**Interaction with Brevetto**

Tenant companies interact with the external web portal to submit and update documents associated with their contractual relationship.

---

## Secondary Stakeholders

### Regulatory Entities and Third Parties

**Role**

Regulatory entities and other third parties may send requests, communications, or other documents related to Coltebienes contracts.

**Relationship with Brevetto**

Documents received from these entities may become part of the corresponding electronic record managed by Coltebienes.

**Interaction with the Platform**

These stakeholders do not directly interact with the Brevetto platform. Their documents are received and subsequently managed by Coltebienes administrative staff.

---

## Audience Summary

| Audience | Type | Direct Interaction | Main Need |
|---|---|---|---|
| Coltebienes Administrative Staff | Primary User | Yes | Reduce manual document management and centralize contract documentation |
| Tenant Companies | Primary User | Yes | Submit and maintain required documentation remotely |
| Regulatory Entities and Third Parties | Secondary Stakeholder | No | Submit requests and communications that may become part of an electronic record |

---

## System Context

Brevetto serves two main groups of direct users:

1. **Internal users:** Coltebienes administrative staff who manage and process documents within the platform.
2. **External users:** Tenant companies that submit and maintain their documentation through the web portal.

Regulatory entities and other third parties are external stakeholders whose documents may enter the document management process but who do not directly use the platform.

This distinction is relevant to the definition of user roles, access permissions, and interaction flows within the system.

---

## Context Diagram

```mermaid
flowchart LR

    Admin["Coltebienes Administrative Staff<br/>Internal Users"]
    Client["Tenant Companies<br/>External Users"]

    Brevetto["BREVETTO<br/>Intelligent Document Management Platform"]

    Admin -->|"Register, classify,<br/>manage and consult documents"| Brevetto
    Brevetto -->|"Document information,<br/>classification results and records"| Admin

    Client -->|"Submit and update<br/>contract documents"| Brevetto
    Brevetto -->|"Document status,<br/>details and records"| Client

    ThirdParty["Regulatory Entities and Third Parties<br/>Secondary Stakeholders"]

    ThirdParty -.->|"Documents and communications<br/>may become part of an electronic record"| Admin
