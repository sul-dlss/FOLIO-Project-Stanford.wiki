Diagram between the following Systems:
- Vendor Management - New Rails app
- FOLIO - Library Services Platform
- Airflow - Workflow Management System

```mermaid
sequenceDiagram
  FOLIO ->> Vendor Management: Pulls Organization Information 
  Vendor Management ->> Airflow: Daily DAG pulls Vendor information and Load Profile and checks for records
  Airflow ->> FOLIO: Airflow modified and batches records, POSTs BIB records and orders
  Airflow ->> Vendor Management: DAG Run Reporting available in Vendor Management
  FOLIO -) Vendor Management:  FOLIO Data Import Reporting available in Vendor Management
```

