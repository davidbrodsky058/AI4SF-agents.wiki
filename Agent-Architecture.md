```mermaid
graph TD
  A[GitHub Repository<br>(Approval Processes Metadata)] --> B[Make Scenario<br>Extract Metadata]
  B --> C[Custom JS Function<br>extractObject.js]
  C --> D[BigQuery Table<br>approval_processes]
  E[Tag Explanations File<br>approval_processes_tags_explained.avro] --> F[BigQuery Table<br>approval_processes_tags_explained]
  D & F --> G[Make Scenario<br>Get BigQuery Data for Agent]
  G --> H[AI Agent<br>(ChatGPT / Custom Agent)]
```
