# Story Mapping Design Decision

## Decision

The initial Product Backlog and User Story Mapping will focus exclusively on the **internal document management workflow**.

The functionality that allows external clients to submit documents through a web portal will **not** be included in the MVP and will be considered for a future release.

---

## Rationale

This decision was made to keep the MVP focused on validating the core business value of Brevetto while reducing technical complexity and project risk.

Implementing an external document submission portal introduces several additional challenges that are outside the scope of the first release, including:

- Development of a dedicated external web application.
- Secure integration between the portal and the Brevetto platform.
- Authentication and authorization for external users.
- Secure document upload mechanisms.
- Validation of user permissions over contracts.
- API design and integration.
- Compliance with basic application security practices.

Since these capabilities are not required to validate the primary business objective, they have been intentionally postponed.

---

## MVP Scope

The MVP will cover the complete internal document lifecycle:

1. Receive Documents
2. Register Documents
3. Classify Documents
4. Manage Digital Records
5. Search & Access Records
6. Audit & Traceability

These activities represent the minimum functionality required to demonstrate the value of the platform.

---

## Future Release

The following activity is planned for a later release:

- Submit Documents

This feature will allow external clients to upload documents directly through a secure web portal after the core platform has been validated.

---

## Impact on Story Mapping

The initial Story Map will only include activities related to the internal users of the organization.

The **Submit Documents** activity will be incorporated into the Story Map when:

- External user management is defined.
- Secure system integration is designed.
- Authentication and authorization mechanisms are specified.
- The project scope includes an external portal.

---

## Status

**Decision:** Accepted

**Applies to:** Sprint 0

**Revision:** This decision may be revisited in future iterations if project priorities or technical feasibility change.