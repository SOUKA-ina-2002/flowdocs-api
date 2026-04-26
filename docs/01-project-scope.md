# Phase 0 — Project Framing

## Project Name

FlowDocs

Why :
- professional 
- clear 
- document-oriented 
- easy to remember 
- suitable for a B2B/API product 

## Problem Statement

Many companies still process operational documents manually, such as:
- invoices 
- contracts 
- HR forms 
- reports 
- leave requests 
- purchase orders 

This creates:
- delays in processing 
- repetitive manual work 
- human errors 
- lack of traceability 
- weak standardization across teams 
- poor visibility into document processing status 

Companies need a reliable way to:
- upload documents 
- validate required data 
- route documents through processing steps 
- approve or reject them 
- keep an auditable execution history 
- expose this logic through reusable APIs 

Existing tools may be:
- too generic 
- too complex 
- too expensive 
- not well adapted to document-centered business workflows 

FlowDocs aims to provide an API-first document-centric workflow automation engine that helps organizations standardize and automate how business documents are processed.

## Product Vision

Build a backend platform that allows companies to:
- upload business documents 
- define reusable processing workflows 
- trigger workflow execution 
- track execution history 
- audit processing results 
- integrate document workflows into internal systems through APIs 

the product is designed as:
- a language-agnostic backend platform 
- first implemented in Python 
- later reimplemented in Java for enterprise-grade positioning

Later, the platform can evolve with:
- AI-based document classification 
- metadata extraction 
- semantic search 
- workflow recommendations 

## Target Users

Business Users
- small and medium companies 
- HR teams 
- finance teams 
- operations teams 
- administrative teams 

Technical Users
- backend developers integrating the API 
- internal IT teams 
- SaaS/product teams 
- technical integrators 

## Example Use Cases

HR
- an employee uploads a leave request 
- the document is assigned to a workflow 
- the workflow routes it to the manager 
- the manager approves or rejects it 
- the system stores the full execution history 

Finance
- a supplier invoice is uploaded 
- the workflow validates file and metadata rules 
- the invoice is routed for approval 
- the system keeps status and execution logs 

Administration
- a contract is uploaded 
- the workflow validates required information 
- the document is routed to the proper department 
- processing history remains traceable 

## V1 Scope

For the first version, focus on the backend core in Python, with architecture designed for future Java reimplementation with production-minded foundations.

Included in V1
- create workflows 
- define workflow steps 
- upload documents 
- link a document to a workflow 
- execute workflows manually 
- store execution history 
- store execution logs 
- manage workflow statuses 
- manage document statuses 
- OpenAPI documentation 
- request validation 
- pagination and filtering for listings 
- environment-based configuration 
- structured error responses 

Included in V1.5
- basic authentication 
- basic role-based authorization 
- test suite for core features 
- CI workflow on GitHub 
- Docker local setup 

Excluded from initial V1
- frontend 
- real OCR 
- AI features 
- external integrations 
- scheduled execution 
- multi-tenant architecture 
- advanced notification delivery 

## Success Criteria

The first milestone is successful if:

Functional Success
- a document can be uploaded successfully 
- a workflow can be created and activated 
- a workflow can be executed on a document 
- workflow steps are processed in order 
- failures stop execution correctly 
- execution logs are stored and retrievable 

Engineering Success
- API responses are clean and consistent 
- API is documented with OpenAPI/Swagger 
- project structure is modular and scalable 
- sensitive endpoints are protected in V1.5 
- the application can run locally with documented setup 
- tests cover the core business flows 
- the project is versioned and documented on GitHub