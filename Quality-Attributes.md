# 4.2 Quality Attributes & System Dimensions

## System Dimensions
- **Internal Concurrent Users**: Moderate (~10 - 50 simultaneous users).
- **External Users (Web Portal)**: Variable volume with an estimated hundreds of daily requests.
- **Storage**: Exponential growth due to continuous PDF and image uploads. Requires horizontal scalability for static object storage.

## Non-Functional Requirements (NFRs)
- **Security**:
  - Authentication via **JWT** (JSON Web Tokens).
  - Strict Authorization based on roles (**RBAC** - Role-Based Access Control).
- **Performance**:
  - Search query response time **under 2 seconds**.
  - **Asynchronous file uploading and background processing** via task queues to keep the user interface responsive.
- **Traceability & Auditability**:
  - Immutable database log for every system action (detailed audit trail with timestamps, user ID, and action performed).
