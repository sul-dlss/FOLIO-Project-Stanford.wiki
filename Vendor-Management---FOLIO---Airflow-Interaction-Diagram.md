Diagram between the following Systems:
- Vendor Management - New Rails app
- FOLIO - Library Management System
- Airflow - Workflow

```mermaid
sequenceDiagram
  FOLIO ->> Vendor Management: Pulls Organization Information 
  Vendor Management ->> Airflow: Daily DAG pulls Vendor information and Load Profile and checks for records
  Airflow -) FOLIO: Airflow modified and batches records, POSTs BIB records and orders
```

