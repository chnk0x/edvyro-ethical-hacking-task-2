# Attack Surface Map

## Local application architecture

```mermaid
flowchart TD
    A["Local browser / tester"] --> B["127.0.0.1:4871"]
    B --> C["Express HTTP application"]
    C --> D["GET /"]
    C --> E["GET /search"]
    C --> F["GET /login"]
    C --> G["POST /login"]
    C --> H["GET /notices/:id"]
    C --> I["GET /files?name=..."]
    E --> J["q parameter"]
    G --> K["email and password"]
    I --> L["name parameter"]
    H --> M["Notice content and attachment links"]
    M --> I
```

## Network exposure
The application was observed listening on 127.0.0.1:4871.
