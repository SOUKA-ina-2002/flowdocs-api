# Phase 2 — Product Conception

## Product Goal

FlowDocs is an API-first document workflow automation platform.

The goal is to help companies:
- upload documents 
- assign them to workflows 
- execute processing steps 
- track execution history 
- keep an auditable trail of what happened 

The system is designed for:
- internal business process automation 
- integration into existing systems 
- future AI extensions 
- future DevOps and deployment maturity 

This phase defines:
- main entities 
- business rules 
- statuses 
- lifecycle of objects 
- permissions 
- future extensibility 

---

## Main Entities

### User

Represents a person interacting with the platform.

Fields:
- id 
- first_name 
- last_name 
- email 
- password_hash 
- role 
- status 
- created_at 
- updated_at 

Possible roles:
- ADMIN 
- OPERATOR 

Possible statuses:
- ACTIVE 
- INACTIVE 

Notes:
- V1 can use a simplified version 
- full RBAC can come later 
- authentication is planned for V1.5 

---

### Workflow

Represents a reusable process definition.

Fields:
- id 
- name 
- description 
- category 
- status 
- trigger_type 
- created_by 
- created_at 
- updated_at 

Examples:
- Invoice Approval Workflow 
- Contract Validation Workflow 
- Leave Request Workflow 

---

### Workflow Step

Represents a single step inside a workflow.

Fields:
- id 
- workflow_id 
- name 
- description 
- order 
- type 
- status 
- configuration 
- created_at 
- updated_at 

Examples:
- Validate required metadata 
- Route to HR 
- Approve document 
- Reject invalid file 

---

### Document

Represents an uploaded file.

Fields:
- id 
- workflow_id 
- uploaded_by 
- filename 
- original_filename 
- file_type 
- file_size 
- storage_path 
- checksum 
- status 
- uploaded_at 
- updated_at 

Why checksum matters:
- detect duplicate uploads 
- verify file integrity 
- improve traceability 

---

### Workflow Execution

Represents one execution of a workflow on a document.

Fields:
- id 
- workflow_id 
- document_id 
- triggered_by 
- started_at 
- finished_at 
- status 
- failed_step_id 
- failure_reason 
- created_at 

---

### Step Execution

Represents execution details for a single workflow step.

Fields:
- id 
- workflow_execution_id 
- workflow_step_id 
- started_at 
- finished_at 
- status 
- result_message 
- error_message 
- created_at 

---

### Execution Log

Represents detailed events generated during execution.

Fields:
- id 
- workflow_execution_id 
- step_execution_id 
- log_level 
- event_type 
- message 
- metadata 
- created_at 

Possible log levels:
- INFO 
- WARNING 
- ERROR 

Possible event types:
- WORKFLOW_STARTED 
- STEP_STARTED 
- STEP_COMPLETED 
- STEP_FAILED 
- WORKFLOW_COMPLETED 
- WORKFLOW_FAILED 

---

## Workflow Categories

To keep V1 manageable, define a few categories.

Possible categories:
- INVOICE_PROCESSING 
- CONTRACT_REVIEW 
- LEAVE_REQUEST 
- PURCHASE_ORDER_VALIDATION 
- GENERIC_DOCUMENT_REVIEW 

Later:
- categories can become fully customizable 

---

## Trigger Types

Defines how a workflow starts.

For V1:
- MANUAL 
- ON_DOCUMENT_UPLOAD 

Later:
- SCHEDULED 
- WEBHOOK 
- API_EVENT 

---

## Workflow Step Types

These define the behavior of the engine.

### VALIDATION
Checks rules before continuing.

Examples:
- file size allowed 
- required metadata exists 
- file type allowed 

### APPROVAL
Represents a business approval step.

Examples:
- manager approval 
- HR approval 
- finance approval 

In V1:
- approval can be simulated by updating the step status manually 

### REJECTION
Represents explicit rejection logic.

Examples:
- reject unsupported document type 
- reject missing required information 

### ROUTING
Represents moving the document to another team or status.

Examples:
- route to HR 
- route to Finance 
- route to Legal 

### NOTIFICATION
Represents informational actions.

In V1:
- generates logs only 

Later:
- email notifications 
- webhook calls 
- Slack notifications 

### TRANSFORMATION
Represents data modification or enrichment.

Examples:
- rename file 
- normalize metadata 
- generate derived values 

---

## Status Definitions

### Workflow Status

Possible values:
- DRAFT 
- ACTIVE 
- INACTIVE 
- ARCHIVED 

Rules:
- only ACTIVE workflows can be executed 
- DRAFT workflows are editable 
- ARCHIVED workflows are read-only 

---

### Workflow Step Status

Possible values:
- ACTIVE 
- INACTIVE 

---

### Document Status

Possible values:
- UPLOADED 
- PENDING 
- IN_REVIEW 
- APPROVED 
- REJECTED 
- COMPLETED 

---

### Workflow Execution Status

Possible values:
- PENDING 
- RUNNING 
- SUCCESS 
- FAILED 
- CANCELLED 

---

### Step Execution Status

Possible values:
- PENDING 
- RUNNING 
- SUCCESS 
- FAILED 
- SKIPPED 

---

### User Status

Possible values:
- ACTIVE 
- INACTIVE 

---

## Lifecycle Definitions

### Workflow Lifecycle
1. Created as DRAFT 
2. Steps are added 
3. Workflow becomes ACTIVE 
4. Workflow executes on documents 
5. Workflow may later become INACTIVE or ARCHIVED 

---

### Document Lifecycle
1. Uploaded 
2. Assigned to workflow 
3. Validation begins 
4. Processing begins 
5. Final result becomes: 
- APPROVED 
- REJECTED 
- COMPLETED 

---

### Workflow Execution Lifecycle
1. Execution created as PENDING 
2. Execution becomes RUNNING 
3. Steps run in order 
4. Final state becomes: 
- SUCCESS 
- FAILED 
- CANCELLED 

---

## Core Business Rules

### Workflow Rules
- a workflow must have at least one step before activation 
- step order must be unique inside a workflow 
- only ACTIVE workflows can be executed 
- DRAFT workflows cannot be executed 
- workflows with execution history cannot be deleted 
- ARCHIVED workflows cannot be modified 

---

### Document Rules
- only allowed file types can be uploaded 
- file size limit must be enforced 
- duplicate files can be detected through checksum 
- a document belongs to one workflow in V1 
- a document cannot have multiple simultaneous executions 

---

### Execution Rules
- a workflow execution starts only if the workflow is ACTIVE 
- step executions happen in ascending order 
- if one step fails: 
- remaining steps are not executed 
- workflow execution becomes FAILED 
- failure reason is stored 
- every step execution must generate logs 
- execution timestamps are mandatory 

---

### Logging Rules
- every execution must generate logs 
- failed steps must create ERROR logs 
- completed steps must create INFO logs 
- logs must be ordered chronologically 
- logs must be queryable by execution id 

---

## Authorization Rules (V1.5)

### ADMIN

Can:
- create workflows 
- update workflows 
- activate/deactivate workflows 
- manage steps 
- view all logs 
- manage users later 

### OPERATOR

Can:
- upload documents 
- execute workflows 
- view execution results 
- view allowed workflows 

---

## Auditability Requirements

Because European companies care about traceability, the platform should preserve:
- who uploaded a document 
- who triggered an execution 
- who created a workflow 
- when a status changed 
- what caused a failure 
- what steps were executed 

This is very important for interview value because it shows production-minded thinking.

---

## V1 Functional Scope

### Workflow Features
- create workflow 
- update workflow 
- activate/deactivate workflow 
- list workflows 
- retrieve workflow details 

### Workflow Step Features
- add step 
- update step 
- delete step 
- reorder steps 

### Document Features
- upload document 
- list documents 
- retrieve document details 
- link document to workflow 

### Execution Features
- execute workflow 
- list executions 
- retrieve execution details 
- retrieve step execution details 
- retrieve logs 

### API Features
- request validation 
- pagination 
- filtering 
- sorting 
- structured errors 
- OpenAPI documentation 

---

## Implementation Independence Principles

Something like:
- business entities must remain stable across implementations 
- workflow behavior must be identical in Python V1 and Java V2 
- API resource naming should remain stable across versions 
- database concepts should be reusable across both implementations 

---

## Future Extensions

### DevOps Phase
- Docker 
- Docker Compose 
- GitHub Actions 
- logging aggregation 
- retry mechanism 
- health checks 

### AI Phase
- OCR 
- document classification 
- metadata extraction 
- semantic search 
- workflow recommendation 
- anomaly detection 