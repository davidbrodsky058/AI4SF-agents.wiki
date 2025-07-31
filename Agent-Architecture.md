```mermaid
graph TD
  A[GitHub Repository\n(Approval Processes Metadata)] --> B[Make Scenario\nExtract Metadata]
  B --> C[Custom JS Function\nextractObject.js]
  C --> D[BigQuery Table\napproval_processes]
  E[Tag Explanation File\napproval_processes_tags_explained.avro] --> F[BigQuery Table\napproval_processes_tags_explained]
  D & F --> G[Make Scenario\nGet BigQuery Data for Agent]
  G --> H[AI Agent\n(ChatGPT / Custom Agent)]
```
