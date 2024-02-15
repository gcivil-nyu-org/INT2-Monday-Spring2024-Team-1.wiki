# High Level Design

## To User

### Edit Health Records and Send Verification Request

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

## To Hospital Admin

## Edit Health Records and Route Verification Requests to Healthcare Workers

```mermaid
sequenceDiagram
actor Hospital Admin
participant C as Client Side (to Hospital Admin)
rect rgb(191, 223, 255)
note right of C: Whenever request list is changed
Server->>Database: Query verification request list
Database->>Server: Retrieve verification request list
Server->>C: Display verification requests
end
Hospital Admin->>C: View verification requests

Hospital Admin->>C: Log health records
C->>Server: Health records format check
Server-->>C: Yes/No
Server->>Database: Store health records data
Hospital Admin->>C: Send verification request
C->>Server: Submit request
Server-->>C: Yes/No
Server->>Database: Track request

rect rgb(191, 223, 255)
note right of C: Whenever healthcare worker list is changed
Server->>Database: Query healthcare worker list
Database->>Server: Retrieve healthcare worker list
Server->>C: Display healthcare worker info
end
Hospital Admin->>C: Assign verification requests to corresponding healthcare worker
C->>Server: Submit request
Server-->>C: Yes/No
Server->>Database: Track assignment data
```

## To Healthcare Worker

### Handle Verification Requests from Users

```mermaid
sequenceDiagram
actor Healthcare Worker
participant C as Client Side (to Healthcare Worker)

rect rgb(191, 223, 255)
note right of C: Whenever assigned verification request list is changed
Server->>Database: Query assigned verification requests
Database->>Server: Retrieve assigned verification requests
Server->>C: Display assigned verification requests
end
Healthcare Worker->>C: View assigned verification requests
Healthcare Worker->>C: Approve/Reject verfication request
C->>Server: Submit request
Server-->>C: Yes/No
Server->>Database: Update health records with approved/rejected status
```