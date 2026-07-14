# 🌐 Collaborative Data Analytics Platform

Welcome to the official GitHub organization for the **Data Analytics Platform** a collaborative, self-service lakehouse platform designed to streamline the lifecycle of data from raw ingestion to rich visualizations and AI-assisted exploration.

---

## 📋 Platform Overview

This platform is a unified workspace that bridges the gap between raw data storage and interactive business intelligence. Designed with a modular, decoupled architecture, it enables teams to ingest large datasets, perform complex automated cleaning pipelines with history tracking, build drag-and-drop visualizations, and collaborate in real-time.

```
┌──────────────────────────────────────────────────────────────────┐
│                          Client Portal                           │
│     (Ingestion Wizard, Visual Studio, Real-time Multiplayer)     │
└────────────────┬─────────────────────────────────────────────────┘
                 │                               ▲
                 │ API Requests                  │ Real-time Sync
                 ▼                               ▼
┌──────────────────────────────────────────────────────────────────┐
│                        API Orchestrator                          │
│     (Auth, Upload Handler, Query Engine, Vector Embeddings)      │
└──────┬──────────┬──────────────────────────┬─────────────────────┘
       │          │                          │
       │ Queue    │ Metadata                 │ Query
       ▼          ▼                          ▼
┌──────────┐ ┌──────────┐ ┌────────────────────────────────────────┐
│  Task    │ │ Metadata │ │            Analytical Engine           │
│  Broker  │ │  Store   │ │    (Fast Cached Columnar Analytics)    │
└────┬─────┘ └──────────┘ └──────────────────┬─────────────────────┘
     │                                       │
     ▼ Trigger                               │ Read / Cache
┌──────────┐                                 │
│ Pipeline │                                 │
│ Worker   │                                 │
└────┬─────┘                                 │
     │ Run Job                               │
     ▼                                       ▼
┌──────────────────────────────────────────────────────────────────┐
│                    Distributed Processing                        │
│         (Ingestion, Cleaning, and Rollback Workers)              │
└────────────────────────────┬─────────────────────────────────────┘
                             │ Read / Write
                             ▼
┌──────────────────────────────────────────────────────────────────┐
│                        Lakehouse Storage                         │
│       (Raw Bronze Uploads, Versioned Silver Datasets)            │
└──────────────────────────────────────────────────────────────────┘
```

---

## 📁 Repository Directory

The platform's code is divided into four main repositories, reflecting our clean separation of concerns:

### 🖥️ frontend
*The user workspace portal.*
- **Ingestion Wizard:** Step-by-step assistant for uploading files, reviewing schema recommendations, and validating distribution profiles.
- **Visualization Studio:** Drag-and-drop dashboard builder supporting interactive charts, server-side pivot tables, and geospatial map integrations.
- **Multiplayer Experience:** Live collaborative edits, presence awareness, and workspace cursor-tracking.

### ⚙️ backend
*The central API gateway and orchestration layer.*
- **Authentication & Security:** Single Sign-On (SSO) integration, secure route guards, and role-based access.
- **Ingestion & Preview Engine:** Handles chunked multipart uploads, status monitoring, and instant dataset preview queries.
- **Analytical Caching:** Direct analytics query handling utilizing a high-performance memory-cached query session manager.
- **Semantic Engine:** Vector embeddings generation and Natural Language interfaces for intelligent dataset Q&A.

### 🔄 data-pipelines
*The out-of-process data computation and orchestration layer.*
- **File Conversion:** Automatic extraction and conversion of unstructured uploads into highly optimized columnar lakehouse formats.
- **Data Curation & Cleaning:** Automated pipelines running data cleaning routines (data type casting, missing value handling, column drops, date normalization, etc.).
- **Dataset Versioning & Rollback:** Maintains snapshots of datasets, enabling users to rollback tables to previous states without data loss.

### 🏗️ infrastructure
*The deployment, provisioning, and environment definition layer.*
- **Container Orchestration:** Configuration files and deployment blueprints for running all services, background queues, and processing clusters.
- **Service Mesh & Ingress:** Secure routing, WebSocket connection handling, and internal service communication definitions.
- **State & Queue Management:** Declarations for caching, background task queues, and persistent metadata stores.

---

## ✨ Key Platform Capabilities

1. **Self-Service Schema Finalization:** Users are not locked into automatically detected file structures. They can preview columns, edit schemas, analyze distribution curves, and finalize structures before data enters the production lakehouse.
2. **Point-in-Time Rollbacks:** Every data transformation or cleaning run is tracked. If a cleaning pipeline produces undesirable results, users can instantly rollback the dataset to any previous snapshot.
3. **High-Performance Agnostic Analytics:** Columnar analytical queries are executed directly on the storage layer, leveraging optimized caching and server-side processing to eliminate browser bottlenecks.
4. **Interactive Collaboration:** Real-time multiplayer synchronization enables multiple data analysts to clean, visualize, and discuss datasets in the same workspace simultaneously.
5. **Intelligent Data Discovery (AI RAG):** Translates natural language questions directly into optimized database queries, making data exploration accessible to non-technical users.

---

## 📖 Domain Glossary

To ensure alignment across teams, here are the core concepts used throughout the platform:

- **Bronze Layer (Raw Storage):** The initial storage zone where raw, uploaded files are stored exactly as received.
- **Silver Layer (Curated Data):** The production-ready storage zone holding structured, optimized data that has been validated against a user-confirmed schema.
- **Analytical Profiling:** The automated process of scanning datasets to calculate schema definitions, statistical distributions, null ratios, and column metadata.
- **Cleaning Pipelines:** Scheduled out-of-process workflows that apply data cleaning transformations (type casting, value replacement, row/column filtration) to transition data from Bronze to Silver.
- **Dataset Rollback:** The capability to revert a Silver dataset to any previously recorded historical state by checking out a point-in-time snapshot.
- **Visualization Studio:** The interactive, collaborative builder where users assemble multi-widget dashboards, pivot tables, and geospatial map layouts.

---

## 🔒 Security & Data Governance

Security and data governance are core aspects of the system design:
- **Identity & Access Management (IAM):** Secure authentication integrated with an Identity Provider (IdP) using cryptographically signed tokens.
- **Resource Isolation:** Out-of-process data processing runs independently to prevent resource starvation during heavy processing runs.
- **Data Lineage & Auditing:** The platform tracks all schema changes, data cleaning runs, and rollback operations in an audit log.

---

## 🤝 How We Work

- **Documentation & Review First:** Features and major architecture changes are documented and reviewed prior to implementation.
- **Decoupled Development:** Frontend, backend, pipelines, and infrastructure components are developed independently, interfacing strictly via defined API schemas and message structures.
- **Continuous Verification:** Code changes undergo automated test suite validation and review before merging.