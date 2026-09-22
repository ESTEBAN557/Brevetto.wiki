# Product or Service Description

## Overview

**Brevetto** is an **Intelligent Document Management System** developed for
**Coltebienes S.A.**, a company that manages hundreds of commercial and warehouse
lease contracts. The platform automates the **ingestion, extraction,
classification, and filing** of the documents attached to those contracts
(letters, requests, utility bills, invoices, signed policies, and notifications).

---

## Key Features and Functionalities

### 1. Filing with Unique, Atomic Registration Numbers
Every document receives a filing number in the format `RAD-YYYYMMDD-XXXXXX`,
generated **atomically** (database transaction + row lock via `SELECT ... FOR
UPDATE`). This guarantees the number is **never repeated**, even when many users
file documents at the same time.

### 2. AI-Assisted Extraction and Classification (Google Gemini)
A multimodal engine reads each document (OCR + classification), suggests the
document type, and **automatically resolves the contract in two steps**: first by
exact contract number, and if that fails, by the client's identification number
linked to a single active contract.

### 3. Human-in-the-Loop (HITL) with Clear Criteria
A document is archived automatically **only when the AI confidence is ≥ 0.85 AND
the contract was resolved without ambiguity**. In any other case it is sent to
manual review, stating the exact reason: low confidence, ambiguous contract, or
contract not found.

### 4. Asynchronous Processing
Uploading, scanning, and AI analysis run in the background (Celery + Redis),
keeping API responses under **2 seconds**. The pipeline retries on failure and
re-queues stalled documents.

### 5. Reinforced Immutable Audit Trail
Every action (upload, classification, validation, view, download) is recorded in
an **append-only** `AuditLog` ledger, protected on three layers: at the
application level, at the bulk-query level, and with **PostgreSQL triggers**. Each
entry stores the user, IP address, browser, timestamp, and details.

### 6. Dual Access Portals
- **Administrative Portal:** real-time ingestion inbox, split-screen validation,
  digital contract file explorer, and audit inspector.
- **Public Tenant Portal:** with **reinforced security** — signed session tokens
  with expiration, protection against contract enumeration, and a **digitally
  signed, verifiable filing receipt**.

### 7. Expiration Alerts
The system identifies expired or soon-to-expire documents (e.g. insurance
policies), directly supporting contract management.

---

## How It Solves the Client's Problem

Currently at Coltebienes, handling attachments is **100% manual**: documents are
printed, scanned, manually reviewed to guess the client/contract, copied to a
digital folder, and physically archived. This creates three concrete pains:

| Identified Pain (Current Situation)              | How Brevetto Solves It                                                                          |
| :----------------------------------------------- | :---------------------------------------------------------------------------------------------- |
| **40% of operational time lost** on manual tasks | Automates ingestion, extraction, and classification with AI + asynchronous processing           |
| **15–22% misclassification rate**                | AI with a confidence threshold + smart contract resolution + human review for uncertain cases   |
| **0% immutable auditability**                    | Append-only `AuditLog` ledger reinforced with database triggers                                 |

---

## Related Pages

- [Value Proposition](Value-Proposition)
- [Target Customers](Target-Customers)
- [Business Description](Business-Description)

