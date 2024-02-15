# High-Level Design
## Edit Health Records and Send Verification Request
```mermaid
sequenceDiagram
actor User
User->>Client Side (to User): Log health records
Client Side (to User)->>Server: Format matches?
Server-->>Client Side (to User): Yes/No
Server->>Database: Store health records data
User->>Client Side (to User): Send verification request
Client Side (to User)->>Server: Submit request
Server-->>Client Side (to User): Yes/No
Server->>Database: Track request
```