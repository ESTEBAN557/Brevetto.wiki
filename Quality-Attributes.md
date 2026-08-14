[← Back to Sprint 0](Sprint-0)

# Quality Attributes & System Dimensions

## Purpose

This page defines the main system dimensions and non-functional requirements that establish the expected quality characteristics and operational constraints of the Brevetto platform.

These attributes provide the basis for evaluating system performance, security, scalability, and traceability.

---

## System Dimensions

### Internal Concurrent Users

The system is expected to support a moderate number of simultaneous internal users.

**Expected Capacity:** Approximately 10–50 concurrent users.

This dimension represents the expected usage of Brevetto by Coltebienes administrative staff during normal operation.

---

### External Users

The external web portal is expected to handle a variable number of requests from external users.

**Expected Volume:** Hundreds of requests per day.

The system should accommodate variations in external usage without significantly affecting the availability of the platform.

---

### Document Storage

Document storage is expected to grow continuously due to the regular upload of PDF files and scanned images.

The storage architecture should therefore support horizontal scalability for static document storage as the volume of managed documents increases.

---

## Non-Functional Requirements

### NFR-01 — Security

The system shall provide authentication mechanisms based on **JWT (JSON Web Tokens)**.

Authorization shall be enforced according to the user's assigned role using **RBAC (Role-Based Access Control)**.

Access to system functionality and information shall therefore be restricted according to the permissions associated with each user role.

---

### NFR-02 — Performance

The system shall provide a response time of **under 2 seconds** for search queries under the expected operating conditions.

This requirement is intended to ensure that users can efficiently search for contracts, electronic records, documents, and available document information.

---

### NFR-03 — Asynchronous Document Processing

The system shall support asynchronous file uploading and background document processing through task queues.

This approach shall prevent long-running file processing operations from blocking the user interface and shall allow users to continue interacting with the platform while document processing is performed in the background.

---

### NFR-04 — Traceability and Auditability

The system shall maintain an immutable database log of relevant system actions.

The audit trail shall include, at minimum:

- Timestamp of the action.
- User ID associated with the action.
- Action performed.

The audit information shall support the traceability of document and system operations throughout their lifecycle.

---

## Quality Attributes Summary

| Quality Attribute | Requirement |
|---|---|
| Security | JWT-based authentication and RBAC-based authorization |
| Performance | Search query response time under 2 seconds |
| Scalability | Support for increasing document storage and variable external usage |
| Traceability | Immutable audit log containing timestamp, user ID, and action |
| Availability of User Interface | Background processing to prevent long-running document operations from blocking the interface |