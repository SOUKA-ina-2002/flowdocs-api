# Phase 1 — Requirements Analysis

## Main User Roles

### Workflow Administrator
Responsible for:
- creating workflows 
- defining and ordering steps 
- activating or deactivating workflows 
- launching executions 
- reviewing execution history and logs 

### Operator
Responsible for:
- uploading documents 
- linking documents to workflows 
- viewing processing results 

### System
Responsible for:
- executing workflow steps 
- updating statuses 
- storing execution logs 
- stopping execution on failure 
- enforcing validation and consistency rules 

---

## Functional Requirements

### Workflow Management
- the system must allow creation of workflows 
- the system must allow updating workflows 
- the system must allow listing workflows 
- the system must allow retrieving workflow details 
- the system must allow activating or deactivating workflows 
- the system must allow defining multiple ordered steps inside a workflow 

### Workflow Step Management
- a workflow step must have: 
- name 
- order 
- type 
- status 
- configuration 
- the system must enforce unique step order inside a workflow 
- the system must allow adding, updating, deleting, and reordering steps 

### Document Management
- the system must allow uploading documents 
- the system must validate file type and file size 
- the system must store metadata such as: 
- filename 
- original filename 
- size 
- file type 
- upload date 
- processing status 
- the system must allow linking a document to a workflow 
- the system must allow retrieving document details 
- the system must allow listing documents with filtering and pagination 

### Execution Management
- the system must allow manual workflow execution 
- the system must create an execution record for every execution 
- the system must track: 
- start time 
- end time 
- execution status 
- failed step 
- failure reason 
- the system must store step execution details 
- the system must prevent simultaneous execution of the same document in the same workflow context 

### Logging and Auditability
- the system must log: 
- workflow started 
- step started 
- step completed 
- step failed 
- workflow completed 
- the system must store logs in chronological order 
- the system must allow retrieval of logs per execution 
- the system must preserve enough traceability for debugging and audit purposes 

### API Quality
- the system must expose RESTful endpoints 
- the system must return consistent HTTP status codes 
- the system must return structured error responses 
- the system must provide request and response schemas 
- the system must expose interactive API documentation 

### Security
- protected endpoints must require authentication in V1.5 
- authorization rules must restrict administrative actions in V1.5 
- the system must validate all inputs 
- the system must prevent unsafe file uploads 
- the system must avoid exposing sensitive internal details in API responses and logs 

---

## Non-Functional Requirements

### Scalability
- the architecture should allow background processing later 
- the architecture should support future AI modules 
- the architecture should support future external integrations 
- the architecture should remain compatible with containerized deployment 

### Maintainability
- code should be separated into clear layers 
- business logic should not be placed in controllers 
- services should remain focused on domain logic 
- repository access should be isolated 
- technical decisions should be documented 
- the domain model and business rules should remain implementation-independent 
- the API contracts should be stable enough to be reused in a future Java version 
- technology-specific choices must not distort the product design 

### Reliability
- errors must be handled consistently 
- invalid requests must return clear messages 
- failures must be traceable through logs 
- workflow execution state must remain consistent even on failure 

### Security
- uploaded files must be restricted by type and size 
- configuration secrets must not be hardcoded 
- sensitive data must not be exposed in logs 
- authentication and authorization should be designed for extension 

### Performance
- workflow listing should support pagination 
- document listing should support filtering and sorting 
- execution logs should be retrievable efficiently 
- queries should remain clear and index-friendly 

### Observability
- execution events should be logged in a structured way 
- application behavior should be diagnosable through logs 
- the design should allow future health checks and monitoring 

### Testability
- the architecture should support unit tests and integration tests 
- business rules should be testable independently of controllers 
- API endpoints should be testable automatically 

### Portability and Reproducibility
- the project should run locally through documented steps 
- environment-based configuration should be used 
- the project should be container-ready 
- dependency installation should be reproducible 

### Documentation
- API endpoints must be documented 
- important architecture decisions must be documented 
- the README must explain installation, usage, and project purpose 
- documentation should be written in English for portfolio/interview use 