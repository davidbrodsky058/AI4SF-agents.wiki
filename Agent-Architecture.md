```mermaid
graph TD
  A[GitHub Repo] --> B[Make - ETL Scenario]
  B --> C[extractObject.js - for parsing]
  C --> D[BigQuery Table - approval_processes]

  X[Upload tags_explained.avro] --> E[BigQuery Table - tags_explained]

  D --> F[Make - Agent Query Scenario]
  E --> F
  F --> G[AI Agent]
```
