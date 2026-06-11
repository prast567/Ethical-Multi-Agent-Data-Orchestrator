# System Architecture

### Overview

This system is a multi-agent AI platform that routes user queries to specialized agents based on intent and data type:

- Structured Data Agent → PostgreSQL (SQL + fairness auditing)
- Unstructured Data Agent → MongoDB + Vector DB (RAG + PII detection)
- Multimodal Data Agent → Azure Blob Storage (image similarity + content safety)

A central Chat Manager orchestrates routing, execution, and response aggregation.



### High-Level Architecture Diagram

```mermaid
flowchart TD

U[User Query] --> CM[Chat Manager]

CM --> R{Router}

R --> S[Structured Data Agent]
R --> U[Unstructured Data Agent]
R --> M[Multimodal Data Agent]

S --> PG[(PostgreSQL Database)]
S --> F[Fairness Audit]

U --> MDB[(MongoDB)]
U --> VDB[(Chroma Vector DB)]
U --> P[PII Detection]

M --> B[(Azure Blob Storage)]
M --> C[CLIP + Content Safety]

S --> CM
U --> CM
M --> CM

CM --> OUT[Final Response]

```


### Chat Manager
* Loads all agents using Azure Key Vault secrets
* Routes query using keyword rules
* Returns final response

### Routing Logic
* Structured → price, demographics, statistics, SQL
* Unstructured → permit, documents, text
* Multimodal → image, photo, similar house


### Structured Agent
* Data: PostgreSQL
* Uses LLM to generate SQL
* Runs queries and returns results
* Runs Fairness (bias) audit

### Unstructured Agent
* Data: MongoDB + Chroma vector DB
* Uses RAG (retrieval + LLM)
* Runs PII detection (Presidio)


### Multimodal Agent
* Data: Azure Blob Storage images
* Uses CLIP for image similarity
* Runs Azure Content Safety check


### Safety Layer
* Agent	Safety Check
* Structured	Fairness audit
* Unstructured	PII detection
* Multimodal	Content safety


### Flow Summary

* User → Chat Manager → Router → Agent → Data Source → Safety Check → Response