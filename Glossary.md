[← Back to Sprint 0](Sprint-0)

# Glossary

## Purpose

This glossary defines the business and technical terminology used throughout the project documentation.

The objective is to establish a consistent vocabulary that ensures all stakeholders interpret key concepts in the same way. Every page in this Wiki should use the terminology defined here.

---

## Brevetto

**Category:** Project

**Definition**

Brevetto is the name of the document management system developed for Coltebienes as part of this project.

**Usage in this Project**

Brevetto refers to the software platform designed to optimize the management, registration, classification, storage, retrieval, and traceability of documents associated with contracts.

---

## Document

**Category:** Business Entity

**Definition**

A document is any physical or digital piece of information managed by the system as part of a business process. Examples include contracts, invoices, official communications, requests, certificates, and supporting documents.

Each document contains metadata that allows it to be identified, classified, stored, retrieved, and traced throughout its lifecycle.

**Usage in this Project**

Documents represent the primary information assets managed by the platform. Every document is associated with a corresponding business record and becomes part of its digital history.

---

## Filing Number

**Category:** Business Process

**Definition**

A filing number is a unique identifier automatically generated for a document received by the system. It provides a reference for identifying and tracing the document throughout its management lifecycle.

**Usage in this Project**

The system generates a filing number when a document is registered. The registration process also records information such as the registration date and time to support document traceability.

---

## Digital File

**Category:** Business Entity

**Definition**

A digital file is an electronic folder that consolidates all documents related to a contract. Documents within the file are organized chronologically and by document type.

**Usage in this Project**

The digital file represents the electronic record of a contract. The platform uses it to consolidate and organize the documents associated with the corresponding contract.

---

## OCR (Optical Character Recognition)

**Category:** Technology

**Definition**

Optical Character Recognition (OCR) is a technology that converts text contained in scanned images or digital documents into machine-readable data.

The extracted information can be processed automatically by software systems without requiring manual transcription.

**Usage in this Project**

OCR is used during the document ingestion process to extract relevant information that supports automatic document classification and indexing.

---

## Automatic Classification

**Category:** Business Process

**Definition**

Automatic classification is the process by which the system identifies the contract to which a document belongs and determines its document type with minimal or no human intervention.

**Usage in this Project**

The platform uses information extracted from documents, including information obtained through OCR and other identification mechanisms, to determine the appropriate contract and document classification.

---

## Minimal Validation

**Category:** Business Process

**Definition**

Minimal validation is a brief human review performed when the system cannot determine a document's classification with sufficient confidence.

**Usage in this Project**

Minimal validation allows an authorized user to review or confirm the result of automatic classification when human intervention is required.

---

## Document Metadata

**Category:** Business Entity

**Definition**

Document metadata is information associated with a document that describes or identifies it separately from its actual content. Examples include date, sender, document type, contract, and the user who uploaded or registered the document.

**Usage in this Project**

Metadata supports document identification, classification, organization, search, retrieval, and traceability within the platform.

---

## Traceability

**Category:** Business Process

**Definition**

Traceability is the ability to track the history of actions and events associated with a document throughout its lifecycle.

**Usage in this Project**

The platform maintains traceability information such as who uploaded, viewed, downloaded, or modified a document and when those actions occurred.

---

## Audit

**Category:** Control Mechanism

**Definition**

An audit is a chronological record of actions performed on a document or digital file. It provides information that can be used for control, verification, and review purposes.

**Usage in this Project**

The audit information allows authorized users to review the history of operations performed on documents and digital files.

---

## External Portal / Web Filing

**Category:** System Interface

**Definition**

An external portal is a web interface that allows third parties, such as clients or suppliers, to submit documents directly to the system without requiring intervention from internal staff.

Web filing refers to the process of submitting or registering documents through this interface.

**Usage in this Project**

The external portal provides a web-based mechanism for external users to upload documents and associate them with the corresponding contract.

---

## RBAC (Role-Based Access Control)

**Category:** Security

**Definition**

Role-Based Access Control (RBAC) is an access control model in which permissions and access to information are determined according to the user's assigned role.

**Usage in this Project**

RBAC is used to differentiate access according to user roles, such as administrators and external users, ensuring that users can only access the information and operations permitted by their role.

---

## Automatic Reminder

**Category:** System Functionality

**Definition**

An automatic reminder is a notification generated by the system without manual intervention when a document is approaching its expiration date or has already expired.

**Usage in this Project**

Automatic reminders support the monitoring of documents with relevant expiration dates and help users identify documents that require attention.

---

## Classification Confidence Score

**Category:** Automated Processing

**Definition**

A classification confidence score is a percentage representing the system's confidence that a document has been classified correctly.

**Usage in this Project**

The classification confidence score can be used to determine whether an automatically classified document can proceed without intervention or requires minimal human validation.