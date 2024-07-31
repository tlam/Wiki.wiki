```mermaid
flowchart LR
A[Hard] -->|Text| B(Round)
B --> C{Decision}
C -->|One| D[Result 1]
C -->|Two| E[Result 2]
```

### Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant Web
    participant DB
    participant Confluent
    User->>Web: Create entry
    Web->>DB: Store data
    Note over Web,DB: Automatically creates first child.
    Note over Web,DB: Entry tracks child.
    DB->>Confluent: Publish data
```
