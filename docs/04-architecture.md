# Phase 3 — Technical Architecture

## Technical Objective

The architecture of FlowDocs must be:
- modular 
- scalable 
- testable 
- secure 
- maintainable 
- easy to explain in interviews 
- ready for Docker and CI later 
- compatible with a future migration to Spring Boot 

The project must not be designed as “a Python project”.

It must be designed as:
a backend platform with a first implementation in Python and a future enterprise-oriented implementation in Java.

---

## Cross-Version Architecture Principles

These principles must guide the project from the beginning.

### Stable Product Behavior

The product behavior must remain identical across:
- Python V1 
- Java V2 

This means:
- same business rules 
- same workflow logic 
- same statuses 
- same execution rules 
- same permissions 
- same API resource semantics 

---

### Implementation Independence

The following elements must remain implementation-independent:
- entities 
- statuses 
- lifecycle definitions 
- workflow rules 
- authorization rules 
- API contracts 
- database model 

Technology-specific shortcuts should not affect product behavior.

---

### Stable API Semantics

The API resource naming should remain stable across both implementations.

Examples:
- /workflows 
- /documents 
- /executions 
- /logs 

Even if the internal implementation changes later, the API concepts should stay consistent.

---

### Stable Data Model

The database design should remain reusable for:
- Python V1 
- Java V2 

This is important because the Java version should not require redesigning the business model from scratch.

---

## V1 Implementation Stack

### Language
- Python 

Reason:
- already used professionally 
- faster development 
- helps focus on architecture and business logic 

---

### Framework
- FastAPI 

Reason:
- API-first approach 
- automatic OpenAPI generation 
- built-in validation 
- modern developer experience 
- easier learning curve for backend concepts 

---

### Database
- PostgreSQL 

Reason:
- enterprise-standard relational database 
- strong support for constraints and indexing 
- highly valued in France/Europe backend jobs 

---

### ORM
- SQLAlchemy 

Reason:
- widely used 
- good separation between persistence and business logic 
- reusable design concepts for later migration to JPA/Hibernate 

---

### Validation / Serialization
- Pydantic 

Reason:
- request validation 
- response schemas 
- automatic OpenAPI integration 

---

### Database Migrations
- Alembic 

Reason:
- versioned schema management 
- important for GitHub discipline and CI later 

---

### Testing
- Pytest 

Types of tests:
- unit tests 
- integration tests 
- API tests 

---

### Dependency Management

For V1:
- requirements.txt 

Later:
- pyproject.toml 

---

## V2 Target Stack

The second version of the project will reuse the same product design but be implemented in Java.

### Language
- Java 

### Framework
- Spring Boot 

### ORM / Persistence
- Spring Data JPA 
- Hibernate 

### Database
- PostgreSQL 

### Migrations
- Flyway  
or  
- Liquibase 

### Testing
- JUnit 
- Mockito 

### Security
- Spring Security 
- JWT authentication 

---

## Chosen Architecture Style

### Layered Architecture

The project should follow a layered architecture because it teaches:
- separation of concerns 
- maintainability 
- testability 
- scalability 

The application should be divided into:
1. API Layer 
2. Service Layer 
3. Repository Layer 
4. Model Layer 
5. Schema Layer 
6. Core Layer 
7. Infrastructure Layer 

This layered approach should remain valid in both:
- Python V1 
- Java V2 

---

## Main Layers

### API Layer

Responsibility:
- define routes 
- validate requests 
- call services 
- return responses 

Must not contain:
- business logic 
- direct SQL queries 
- workflow rules 

Examples:
- create workflow endpoint 
- upload document endpoint 
- execute workflow endpoint 

---

### Service Layer

Responsibility:
- business logic 
- workflow execution orchestration 
- status transitions 
- validation of business rules 
- failure handling 

Examples:
- activate workflow 
- execute workflow 
- stop execution after a failed step 
- validate workflow state before execution 

This is the most important layer of the application.

---

### Repository Layer

Responsibility:
- database access 
- CRUD operations 
- query encapsulation 

Examples:
- retrieve workflow by id 
- list documents with pagination 
- save execution log 
- update workflow status 

---

### Model Layer

Responsibility:
- database entities 
- relationships 
- table constraints 

Examples:
- Workflow 
- Document 
- WorkflowExecution 
- User 

---

### Schema Layer

Responsibility:
- request/response schemas 
- validation 
- serialization 

Examples:
- WorkflowCreateRequest 
- WorkflowResponse 
- DocumentUploadResponse 
- ExecutionResponse 

---

### Core Layer

Responsibility:
- application settings 
- enums 
- constants 
- exceptions 
- security helpers 

Examples:
- workflow statuses enum 
- max upload size 
- file type restrictions 
- custom exceptions 

---

### Infrastructure Layer

Responsibility:
- file storage 
- logging 
- password hashing 
- JWT utilities 
- external services 

Examples:
- local storage service 
- token generation service 
- password hashing service 
- logger configuration 

---

## High-Level Request Flow

Example: Execute Workflow

1. Client calls /executions  
2. API validates request schema  
3. Service loads workflow and document  
4. Service validates business rules  
5. Repository creates workflow execution  
6. Service executes steps sequentially  
7. Repository stores step execution results  
8. Repository stores logs  
9. Service determines final execution status  
10. API returns response  

This exact logic should remain the same in:
- Python V1 
- Java V2 

---

## Domain Modules

### Authentication Module

Contains:
- login 
- token generation 
- password hashing 
- user roles 

Note:
- planned for V1.5 
- architecture should already support it 

---

### Workflow Module

Contains:
- workflow creation 
- activation/deactivation 
- listing 
- details 

---

### Workflow Step Module

Contains:
- step creation 
- step update 
- deletion 
- reordering 

---

### Document Module

Contains:
- upload 
- retrieval 
- metadata 
- validation 

---

### Execution Module

Contains:
- workflow execution 
- step execution 
- execution history 
- failure handling 
- logs 

---

### Audit Module

Contains:
- execution logs 
- activity tracking 
- audit history 

---

## Suggested V1 Python Project Structure
![Architecture Diagram](images/architecture_01.png)
![Architecture Diagram](images/architecture_02.png)

---

## Suggested V2 Java Project Structure
![Architecture Diagram](images/architecture_03.png)
---

## Architectural Rules

Rule 1  
Controllers must never contain business logic.

Rule 2  
Services must never contain direct SQL queries.

Rule 3  
Repositories only manage persistence.

Rule 4  
Business rules belong inside services.

Rule 5  
Enums must be centralized.

Rule 6  
API responses must follow a consistent structure.

---

## Error Handling Strategy

Custom exceptions should exist for:
- WorkflowNotFoundException 
- DocumentNotFoundException 
- WorkflowInactiveException 
- InvalidFileTypeException 
- FileTooLargeException 
- UnauthorizedActionException 
- ExecutionAlreadyRunningException 

These exceptions should be mapped to clean HTTP responses.

---

## Security Strategy

Authentication is planned for V1.5.

The architecture should already support:
- JWT authentication 
- password hashing 
- protected endpoints 
- role-based access control 
- secure file upload validation 
- environment-based secrets 

---

## Configuration Strategy

Use environment variables for:
- database URL 
- JWT secret 
- upload directory 
- max upload size 
- allowed file types 
- environment name 
- debug mode 

This ensures future compatibility with:
- Docker 
- CI/CD 
- cloud deployment 