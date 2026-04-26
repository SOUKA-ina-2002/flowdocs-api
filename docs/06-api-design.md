# Phase 5 — API Design

## Objective
Define the REST API of FlowDocs clearly before coding.
The API must be:
- clean 
- RESTful 
- documented 
- stable for Python V1 and Java V2 
- easy to test 
- easy to explain in interviews 

## API Base
/api/v1

Example:
/api/v1/workflows  
/api/v1/documents  
/api/v1/executions  

## Standard Response Format

### Success response
```json
{
  "success": true,
  "message": "Workflow created successfully",
  "data": {}
}
```

### Error response
```json
{
  "success": false,
  "error": {
    "code": "WORKFLOW_NOT_FOUND",
    "message": "Workflow not found"
  }
}
```

## 1. Workflows API

### Create workflow
POST /api/v1/workflows

Request:
```json
{
  "name": "Invoice Approval Workflow",
  "description": "Workflow for validating and approving invoices",
  "category": "INVOICE_PROCESSING",
  "trigger_type": "MANUAL"
}
```

Response:
```json
{
  "success": true,
  "message": "Workflow created successfully",
  "data": {
    "id": 1,
    "name": "Invoice Approval Workflow",
    "status": "DRAFT"
  }
}
```

### List workflows
```GET /api/v1/workflows?page=1&size=10&status=ACTIVE&category=INVOICE_PROCESSING```

Supports:
- pagination 
- filtering by status 
- filtering by category 

### Get workflow details
```GET /api/v1/workflows/{workflow_id}```

Returns:
- workflow info 
- workflow steps 
- status 

### Update workflow
```PATCH /api/v1/workflows/{workflow_id}```

Request:
```json
{
  "name": "Updated Invoice Workflow",
  "description": "Updated description"
}
```

### Activate workflow
```POST /api/v1/workflows/{workflow_id}/activate```

Rule:
- workflow must have at least one active step 

### Deactivate workflow
```POST /api/v1/workflows/{workflow_id}/deactivate```

## 2. Workflow Steps API

### Add step to workflow
```POST /api/v1/workflows/{workflow_id}/steps```

Request:
```json
{
  "name": "Validate file type",
  "description": "Check if uploaded file is PDF",
  "step_order": 1,
  "type": "VALIDATION",
  "configuration": {
    "allowed_file_types": ["application/pdf"]
  }
}
```

### List workflow steps
```GET /api/v1/workflows/{workflow_id}/steps```

### Update step
```PATCH /api/v1/workflows/{workflow_id}/steps/{step_id}```

### Delete step
```DELETE /api/v1/workflows/{workflow_id}/steps/{step_id}```

Rule:
- allowed only if workflow has no execution history 

### Reorder steps
```PATCH /api/v1/workflows/{workflow_id}/steps/reorder```

Request:
```json
{
  "steps": [
    { "step_id": 2, "step_order": 1 },
    { "step_id": 1, "step_order": 2 }
  ]
}
```

## 3. Documents API

### Upload document
```POST /api/v1/documents```

Content type:
multipart/form-data

Fields:
- file 
- workflow_id 

Response:
```json
{
  "success": true,
  "message": "Document uploaded successfully",
  "data": {
    "id": 1,
    "original_filename": "invoice_123.pdf",
    "status": "UPLOADED",
    "workflow_id": 1
  }
}
```

### List documents
```GET /api/v1/documents?page=1&size=10&status=UPLOADED&workflow_id=1```

Supports:
- pagination 
- filtering by status 
- filtering by workflow 

### Get document details
```GET /api/v1/documents/{document_id}```

### Link document to workflow
Useful if the document was uploaded without workflow assignment.

```PATCH /api/v1/documents/{document_id}/workflow```

Request:
```json
{
  "workflow_id": 1
}
```

## 4. Executions API

### Execute workflow on document
```POST /api/v1/executions```

Request:
```json
{
  "workflow_id": 1,
  "document_id": 1
}
```

Response:
```json
{
  "success": true,
  "message": "Workflow execution completed",
  "data": {
    "execution_id": 1,
    "status": "SUCCESS"
  }
}
```

### List executions
```GET /api/v1/executions?page=1&size=10&status=FAILED&workflow_id=1&document_id=1```

### Get execution details
```GET /api/v1/executions/{execution_id}```

Returns:
- execution info 
- step executions 
- final status 

### Get execution logs
```GET /api/v1/executions/{execution_id}/logs```

Returns chronological logs.

## 5. Auth API — V1.5

Not first coding milestone, but planned.

### Register user
POST /api/v1/auth/register

### Login
```POST /api/v1/auth/login```

Response:
```json
{
  "success": true,
  "message": "Login successful",
  "data": {
    "access_token": "jwt_token_here",
    "token_type": "Bearer"
  }
}
```

### Get current user
```GET /api/v1/auth/me```

## HTTP Status Codes

Use:
- 200 OK  
- 201 Created  
- 204 No Content  
- 400 Bad Request  
- 401 Unauthorized  
- 403 Forbidden  
- 404 Not Found  
- 409 Conflict  
- 422 Validation Error  
- 500 Internal Server Error  

## Important Error Codes

Examples:
- WORKFLOW_NOT_FOUND  
- DOCUMENT_NOT_FOUND  
- WORKFLOW_INACTIVE  
- WORKFLOW_HAS_NO_STEPS  
- INVALID_FILE_TYPE  
- FILE_TOO_LARGE  
- EXECUTION_ALREADY_RUNNING  
- UNAUTHORIZED_ACTION  
- VALIDATION_ERROR  

## Pagination Format

Request:

```GET /api/v1/workflows?page=1&size=10```

Response:
```json
{
  "success": true,
  "data": {
    "items": [],
    "pagination": {
      "page": 1,
      "size": 10,
      "total_items": 45,
      "total_pages": 5
    }
  }
}
```

## API Design Rules

### Rule 1
Use nouns, not verbs.

Good:
```
/workflows  
/documents  
/executions  
```
Bad:
```
/createWorkflow  
/uploadDocument  
/runWorkflow  
```
### Rule 2
Use nested routes only when ownership is clear.

Good:

``
/workflows/{workflow_id}/steps  
``

Because steps belong to workflows.

### Rule 3
Keep executions as a top-level resource.

Good:

```
/executions  
```
Because execution is an important business object.

### Rule 4
Use PATCH for partial updates.

### Rule 5
Use POST for actions that create state changes.

Examples:

```
/workflows/{id}/activate  
/workflows/{id}/deactivate  
```