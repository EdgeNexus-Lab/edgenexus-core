# EdgeNexus

> A modular AI-powered infrastructure platform designed for low-connectivity, resource-constrained environments.

![Status](https://img.shields.io/badge/status-active--development-blue)
![Python](https://img.shields.io/badge/python-3.11+-brightgreen)
![FastAPI](https://img.shields.io/badge/backend-FastAPI-009688)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

---

## Overview

**EdgeNexus** is a distributed infrastructure platform that brings intelligent services—including LLM-based reasoning, retrieval-augmented generation (RAG), and network optimization—to environments where cloud access is unreliable or unavailable.

The platform is built around a modular, service-oriented architecture using Python and FastAPI, designed to run efficiently on constrained hardware (edge devices, low-spec servers, single-board computers). Each component is independently deployable, making EdgeNexus suitable both as a complete stack and as a collection of composable building blocks.

The project is developed iteratively—real code, real systems, real constraints—with the goal of producing a production-ready platform through progressive engineering.

---

## Problem Statement

A significant portion of the world's infrastructure operates in environments that lack reliable internet connectivity: rural areas, field operations, remote industrial sites, and developing-country institutions. These environments are typically excluded from the benefits of modern AI and distributed software systems because those systems assume stable, high-bandwidth cloud access.

Specifically, EdgeNexus addresses:

- **AI inaccessibility at the edge** — LLMs and RAG pipelines are cloud-dependent by design, making them unusable in offline or intermittent-connectivity settings.
- **Heavyweight infrastructure assumptions** — Most distributed systems frameworks require significant compute, storage, and network resources that are not available at the edge.
- **Fragmented tooling** — Network monitoring, AI inference, and service orchestration are handled by separate, incompatible tools with no unified interface.
- **Lack of adaptability** — Existing solutions do not dynamically adapt to degraded network conditions or limited hardware capacity.

EdgeNexus is designed specifically to run where other platforms cannot.

---

## Objectives

- Build a functional, modular backend platform capable of running AI workloads on edge hardware.
- Implement a local RAG pipeline that operates without external API dependencies.
- Develop lightweight network monitoring and adaptive routing capabilities.
- Provide a clean REST API surface that can integrate with any frontend or downstream system.
- Serve as a portfolio-grade, open technical project demonstrating backend, AI, and systems engineering skills.
- Lay the foundation for a scalable product targeting underserved infrastructure markets.

---

## Core Features

*Initial development phase — features currently implemented or actively in progress.*

### Backend & API
- RESTful API built with **FastAPI** and async request handling
- Modular service registry — each subsystem exposes its own router
- Structured logging and error handling across all services
- Health check and diagnostics endpoints

### AI & Knowledge Layer
- Local **RAG pipeline** using FAISS vector store and sentence-transformer embeddings
- Document ingestion pipeline (PDF, plain text, Markdown)
- LLM inference via **Ollama** (supporting Phi-3 Mini, Mistral, LLaMA variants)
- Query endpoint returning context-grounded responses without cloud dependency

### Network Intelligence
- Basic network topology discovery and node status tracking
- Latency and reachability monitoring for registered endpoints
- Initial groundwork for adaptive routing based on link quality metrics

### Infrastructure
- Dockerized service deployment with `docker-compose`
- Environment-based configuration management
- SQLite-backed persistence for lightweight deployments (PostgreSQL-ready)

---

## Planned Features

*Planned for future phases — subject to revision as the project evolves.*

### Intelligent Routing & Optimization
- Dynamic path selection based on real-time link quality (latency, packet loss, bandwidth)
- QoS-aware traffic prioritization for critical service traffic
- Support for mesh and hybrid topologies

### Distributed Coordination
- Multi-node service discovery via lightweight consensus (Raft-based or gossip protocol)
- Distributed task queue for async workload distribution across nodes
- Node role negotiation (leader, worker, relay) based on available resources

### Adaptive AI Services
- On-device model quantization and switching based on hardware capacity
- Federated learning support for collaborative model improvement without data centralization
- Streaming inference endpoints for real-time responses

### Observability & Management
- Metrics collection (Prometheus-compatible) and visualization (Grafana dashboards)
- Alerting engine with configurable thresholds
- Web-based management interface for non-technical operators

### Security
- JWT-based API authentication and role-based access control (RBAC)
- Encrypted inter-service communication (mTLS)
- Audit logging for all administrative operations

---

## Tech Stack

### Backend
| Component | Technology |
|-----------|-----------|
| API Framework | FastAPI (Python 3.11+) |
| Task Queue | Celery + Redis |
| Database | SQLite (dev) / PostgreSQL (prod) |
| ORM | SQLAlchemy + Alembic |

### AI & Data
| Component | Technology |
|-----------|-----------|
| LLM Runtime | Ollama (Phi-3 Mini, Mistral) |
| Embeddings | `sentence-transformers` (MiniLM-L6-v2) |
| Vector Store | FAISS |
| Document Parsing | PyMuPDF, python-docx, Unstructured |

### Infrastructure & DevOps
| Component | Technology |
|-----------|-----------|
| Containerization | Docker + Docker Compose |
| Reverse Proxy | Nginx |
| Process Management | Supervisor / systemd |
| CI/CD | GitHub Actions |
| OS Target | Ubuntu 22.04 LTS / Debian |

### Frontend (optional interface)
| Component | Technology |
|-----------|-----------|
| Framework | React (Vite) |
| HTTP Client | Axios |
| Visualization | Recharts / Cytoscape.js |

### Networking & Monitoring
| Component | Technology |
|-----------|-----------|
| Network Primitives | Python `socket`, `scapy`, `psutil` |
| Metrics | Prometheus + Grafana (planned) |
| Protocol Simulation | GNS3 (for development/testing) |

---

## System Philosophy

EdgeNexus is designed around a set of core engineering principles that guide every architectural decision:

**1. Offline-first by default**
No feature should require external cloud access to function. External services are treated as optional enhancements, not dependencies.

**2. Modularity over monolith**
Each subsystem (AI, routing, monitoring, storage) is an independent module with a well-defined interface. Modules can be deployed, tested, and replaced independently.

**3. Resource awareness**
The platform continuously monitors its own resource consumption and adjusts behavior accordingly. Heavy workloads are deferred or delegated when capacity is constrained.

**4. Progressive capability**
EdgeNexus degrades gracefully in resource-constrained scenarios rather than failing. Reduced capability is preferable to service interruption.

**5. Transparency**
Every component exposes observable state. There are no black-box subsystems. Operators can inspect what the platform is doing and why.

**6. Incrementalism**
The system is built in working increments. Each version is functional. No feature is added before its foundation is stable.

---

## Project Structure

```
edgenexus/
├── api/                        # FastAPI application
│   ├── main.py                 # Application entry point
│   ├── dependencies.py         # Shared dependencies (DB, auth)
│   └── routers/
│       ├── ai.py               # RAG and LLM endpoints
│       ├── network.py          # Network intelligence endpoints
│       ├── health.py           # Health and diagnostics
│       └── nodes.py            # Node registry and status
│
├── core/                       # Core platform logic
│   ├── config.py               # Environment configuration
│   ├── logging.py              # Structured logging setup
│   └── security.py             # Auth utilities (JWT, RBAC)
│
├── modules/
│   ├── ai/
│   │   ├── rag/
│   │   │   ├── pipeline.py     # End-to-end RAG pipeline
│   │   │   ├── ingestion.py    # Document processing
│   │   │   ├── retriever.py    # FAISS retrieval logic
│   │   │   └── generator.py    # LLM response generation
│   │   └── models/
│   │       └── ollama_client.py
│   │
│   ├── network/
│   │   ├── discovery.py        # Topology and node discovery
│   │   ├── monitor.py          # Link quality monitoring
│   │   └── routing.py          # Adaptive routing logic
│   │
│   └── storage/
│       ├── vector_store.py     # FAISS index management
│       └── db.py               # SQLAlchemy session management
│
├── workers/                    # Async Celery tasks
│   ├── ingestion_tasks.py
│   └── monitoring_tasks.py
│
├── frontend/                   # React interface (optional)
│   ├── src/
│   └── public/
│
├── scripts/                    # Utility and deployment scripts
│   ├── setup.sh
│   └── seed_data.py
│
├── tests/
│   ├── unit/
│   └── integration/
│
├── docker/
│   ├── Dockerfile
│   └── docker-compose.yml
│
├── docs/                       # Technical documentation
│   ├── architecture.md
│   └── api-reference.md
│
├── .env.example
├── requirements.txt
├── pyproject.toml
└── README.md
```

---

## Roadmap Summary

### Phase 1 — Foundation *(current)*
- [x] Project structure and FastAPI skeleton
- [x] Local RAG pipeline (ingestion → retrieval → generation)
- [x] FAISS vector store integration
- [x] Ollama LLM client
- [ ] Dockerized single-node deployment
- [ ] Basic network monitoring module
- [ ] Unit tests for core modules

### Phase 2 — Consolidation
- [ ] PostgreSQL migration with Alembic migrations
- [ ] JWT authentication and API key management
- [ ] Celery-based async task processing
- [ ] Network topology visualization (React frontend)
- [ ] CI/CD pipeline with GitHub Actions
- [ ] Integration test suite

### Phase 3 — Intelligence Layer
- [ ] Adaptive routing based on link quality metrics
- [ ] Multi-node service discovery
- [ ] Resource-aware task scheduling
- [ ] Prometheus metrics and Grafana dashboards
- [ ] Model switching based on available hardware

### Phase 4 — Scale & Resilience
- [ ] Distributed task queue across nodes
- [ ] mTLS inter-service communication
- [ ] Federated learning module (experimental)
- [ ] Full operator documentation
- [ ] Public API reference and SDK

---

## Learning Goals

EdgeNexus is built as a serious engineering project with explicit learning objectives at each phase:

| Domain | Skills Being Developed |
|--------|----------------------|
| Backend Engineering | Async Python, FastAPI patterns, API design, database modeling |
| Distributed Systems | Service discovery, consensus, fault tolerance, distributed state |
| Applied AI | RAG architecture, embedding models, LLM inference pipelines, vector search |
| DevOps | Docker, CI/CD, monitoring, Linux systems administration |
| Networking | TCP/IP stack, routing protocols, QoS, link quality metrics |
| Software Architecture | Modularity, interface design, observability, incremental delivery |

The project deliberately operates at the intersection of multiple domains to build cross-functional competence—the kind required for senior backend, AI infrastructure, and systems engineering roles.

---

## Status

> **Active Development — Phase 1**

The project is under active development. Core modules are being built and tested incrementally. The codebase is not yet production-ready but is designed with production constraints in mind from the start.

Breaking changes may occur between phases. Each phase will be tagged in the repository for reference.

Contributions, feedback, and technical discussion are welcome via GitHub Issues.

---

## Author

**Abdourahim**
Master's student — Network Engineering & Radiocommunications  
*Institut Supérieur des Postes et Télécommunications du Cameroun (SUP'PTIC)*

**Technical background:**
- Backend development: Python, FastAPI, Django, Java
- AI & ML: RAG pipelines, LSTM, reinforcement learning (PPO), FAISS, Ollama
- Networking & Telecom: MPLS, OSPF, EIGRP, RIP, SS7, GNS3, Cisco IOS
- Embedded systems: Arduino, ESP32, KiCad PCB design
- Frontend: React, HTML/CSS
- Infrastructure: Docker, Linux (Ubuntu/Debian), Nginx, GitHub Actions

**Notable projects:**
- *InfraMind* — AI-driven network infrastructure management system using LSTM and PPO, built for international competition
- *Farm Navigator* — Python/Pygame agricultural simulation with NASA POWER API integration
- *ChatBot SUP'PTIC* — RAG-based institutional chatbot deployed on Railway via Django

Career objective: Advanced cloud and network systems engineer, specializing in cloud-native infrastructure and AI-integrated distributed systems.

---

## Long-Term Vision

EdgeNexus aims to evolve from a portfolio project into a platform that genuinely addresses infrastructure gaps in underserved environments.

The long-term target is a **self-contained edge intelligence stack** that can be deployed on commodity hardware in any environment—urban or remote, connected or isolated—and provide:

- Intelligent, context-aware information retrieval without cloud dependency
- Adaptive network management that responds to real-time conditions
- A programmable API layer that local applications can build on
- A governance model that keeps data and processing local

If the platform matures sufficiently, the next step is exploring a lightweight commercial product targeting enterprises and NGOs operating in constrained environments—particularly in Africa and other regions where infrastructure reliability remains a barrier to digital adoption.

The goal is not to build another cloud platform. It is to build the platform for where the cloud does not reach.

---

*This project is open source and developed in public. Star the repository if you find it interesting. Issues and pull requests are welcome.*
