```mermaid
graph TD
  A[GitHub Repo] --> B[Make: ETL Scenario]
  B --> C[Function: extractObject.js (parsing only)]
  C --> D[BigQuery Table: approval_processes]

  X[File Upload: tags_explained.avro] --> E[BigQuery Table: approval_processes_tags_explained]

  D --> F[Make: Agent Query Scenario]
  E --> F
  F --> G[AI Agent]
```
