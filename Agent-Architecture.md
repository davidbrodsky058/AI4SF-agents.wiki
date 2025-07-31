```mermaid
graph TD
  A[GitHub Repository (Approval Processes Metadata)] --> B[Make Scenario: Extract Metadata]
  B --> C[Custom JS Function: extractObject.js]
  C --> D[BigQuery Table: approval_processes]
  E[Tag File: approval_processes_tags_explained.avro] --> F[BigQuery Table: approval_processes_tags_explained]
  D --> G[Make Scenario: Get BigQuery Data for Agent]
  F --> G
  G --> H[AI Agent (ChatGPT or Custom UI)]
```
