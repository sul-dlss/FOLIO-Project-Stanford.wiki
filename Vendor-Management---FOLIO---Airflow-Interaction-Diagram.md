Diagram between the following Systems:
- [Dataloading Management App](https://github.com/sul-dlss/dataloading-management) - New Rails app
- [FOLIO](https://www.folio.org/) - Library Services Platform
- [Airflow](https://airflow.apache.org/) - Workflow Management System

```mermaid
sequenceDiagram
  FOLIO ->> Dataloading Management: Pulls Organization Information 
  Dataloading Management ->> Airflow: Daily DAG pulls Vendor information and Load Profile and checks for records
  Airflow ->> FOLIO: Airflow modifies and batches records, POSTs BIB records and orders
  Airflow ->> Dataloading Management: DAG Run Reporting available in Dataloading Management
  FOLIO -) Dataloading Management:  FOLIO Data Import Reporting available in Vendor Management
```

## BIB Files Flowchart

```mermaid
flowchart TD
   FOLIO--Populates Organizations and Interfaces-->dlmApp[Dataloading Management App]
   Staff--Uploads MARC file-->dlmApp[Dataloading Management App]--Saves file-->id1[(Mount)]
   dlmApp[Dataloading Management App]--Daily Org/Interfaces Payload REST call-->LibsysAirflow
```
