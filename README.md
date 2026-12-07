
# COQM Semantic Platform
## Abstract
COQM (Core Ontology for Quality Management) is a semantic framework designed to integrate quality management concepts into business process modeling. The ontology is aligned with the DOLCE foundational ontology and supports reasoning, semantic querying, and system-level integration.

This platform includes:
- A formal OWL ontology (COQM)
- A semantic REST API (Spring Boot + Apache Jena)
- An Angular dashboard for interaction
- SPARQL queries based on competency questions
- Evaluation and validation mechanisms

---

## 1. Architecture Overview

The system is composed of three main components:

- **Ontology Layer** (OWL / Protégé)
- **Backend Layer** (Spring Boot + Apache Jena)
- **Frontend Layer** (Angular Dashboard)

### 🔹 Global Architecture
<img width="619" height="471" alt="image" src="https://github.com/user-attachments/assets/85a8380b-a36f-445a-80d8-a7a2ebbe3c85" />


## 2. Ontology (COQM)

The COQM ontology models key quality management concepts:

- BusinessProcess  
- Objective  
- Risk  
- PerformanceIndicator  
- Resource
- Time
- Quality Artefact

It is aligned with the DOLCE foundational ontology to ensure semantic rigor.

### 🔹 Object Properties Example
<img width="1348" height="633" alt="image" src="https://github.com/user-attachments/assets/7b248890-e4f9-43ec-a404-a6b9f7d92f82" />


## 3. Backend (Spring Boot + Apache Jena)

The backend exposes REST endpoints to interact with the ontology.

Main features:
- Load OWL ontology
- Execute SPARQL queries
- Retrieve classes, properties, individuals
- Enable semantic reasoning

### 🔹 API Endpoints (Swagger)
<img width="1332" height="476" alt="image" src="https://github.com/user-attachments/assets/731d2425-efad-43b6-a2e9-c3f55f3104ee" />

## 4. Frontend (Angular Dashboard)

The Angular interface allows:

- Exploring ontology classes and relationships
- Executing SPARQL queries
- Visualizing semantic data

### 🔹 Dashboard Interface
<img width="1323" height="606" alt="image" src="https://github.com/user-attachments/assets/a5a37679-78fa-4bcf-944f-1991a5b32dc5" />

