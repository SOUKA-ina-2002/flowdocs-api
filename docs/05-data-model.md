# Phase 4 — Data Design

## Objective

Design a **clear, scalable, auditable database model**

---

## Main Tables

- users  
- workflows  
- workflow_steps  
- documents  
- workflow_executions  
- step_executions  
- execution_logs  

---

## Design Principles
- stable domain model  
- auditability  
- controlled simplicity  

---

## Example Table: users

- id (BIGINT)  
- first_name  
- last_name  
- email (unique)  
- password_hash  
- role  
- status  
- created_at  
- updated_at  

---

## Example Table: workflows

- id  
- name  
- category  
- status  
- trigger_type  
- created_by  

---

## Example Table: documents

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

---

## Execution Tables

### workflow_executions
- workflow_id  
- document_id  
- status  
- timestamps  

### step_executions
- step tracking  
- result  
- error  

### execution_logs
- log_level  
- event_type  
- message  

---

## Relationships
- user → workflows  
- workflow → steps  
- workflow → documents  
- execution → steps  

---

## Enums
- roles  
- statuses  
- step types  

---

## Indexing
- email unique  
- workflow_id indexed  
- execution_id indexed  

---

## Design Decisions
- BIGINT for simplicity  
- JSONB for flexibility  
- audit fields mandatory  