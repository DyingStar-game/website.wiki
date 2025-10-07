# Architecture

```mermaid
flowchart LR
    A@{ shape: bolt, label: "Manual action" } -.->|Init Meilisearch| API
    subgraph NextJs
        Meilisearch
        API
        Front <--> Meilisearch
    end
    subgraph GitHub
        Webhook
        GraphQL
    end
    Webhook -.->|Update issue| API
    API --> GraphQL
    GraphQL -->|Fetch issues| Meilisearch
   
```