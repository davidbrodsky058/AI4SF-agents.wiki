```mermaid
graph TD
  A[GitHub Repo] --> B[Make: Extract]
  B --> C[Function: extractObject]
  C --> D[BigQuery: approval_processes]
  E[Tag File] --> F[BigQuery: tags_explained]
  D --> G[Make: Get Data]
  F --> G
  G --> H[AI Agent]
```
