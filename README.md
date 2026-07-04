# Infrastructure Discovery & AI Dependency Mapper

## Overview

Infrastructure Discovery & AI Dependency Mapper is a platform that automatically discovers servers, networks, applications, databases, and service dependencies, then builds a live dependency graph that can be visualized and queried using natural language.

The goal is to provide organizations with an always-current view of their infrastructure while enabling engineers, administrators, and operators to quickly understand system relationships and failure impacts.

Instead of relying on manually maintained architecture diagrams that become outdated, this system continuously discovers infrastructure components and automatically generates dependency maps and architecture visualizations.

---

## Key Features

### Automatic Discovery

The platform automatically discovers:

* Physical and virtual servers
* Network devices and subnets
* Running services and applications
* Databases
* Open ports and protocols
* Service-to-service communication
* Infrastructure dependencies

Discovery methods include:

* Network scanning
* Service fingerprinting
* DNS and reverse DNS lookups
* Agent-based telemetry (optional)
* Configuration analysis
* Log analysis

---

### Live Architecture Diagrams

Generate architecture diagrams directly from discovered infrastructure.

Features include:

* Automatic node placement
* Service grouping
* Network segmentation visualization
* Real-time updates
* Export to PNG, SVG, or Mermaid

Example:

```text
Internet
    |
    v
Load Balancer
    |
    v
Web Server
    |
    v
Application Server
    |
    +-----> Redis
    |
    +-----> SQL Database
```

---

### Dependency Mapping

The platform builds a graph database of infrastructure relationships.

Examples:

* Web application depends on API service
* API service depends on SQL database
* Reporting service depends on data warehouse
* Authentication service depends on Active Directory

Dependency graphs allow teams to quickly identify:

* Critical infrastructure components
* Single points of failure
* Service relationships
* Impacted systems during outages

---

### AI-Powered Infrastructure Assistant

Users can ask questions in natural language.

Examples:

#### Impact Analysis

**Question**

> What breaks if SQL Server goes down?

**Answer**

> The Customer Portal, Billing API, Reporting Service, and nightly ETL jobs depend on SQL Server. Login functionality will continue operating, but reporting and billing functions will fail.

#### Dependency Questions

**Question**

> What services depend on Redis?

**Answer**

> Session Management Service, Customer Portal, and Product Catalog Cache currently depend on Redis.

#### Architecture Questions

**Question**

> Show me everything involved in processing customer orders.

**Answer**

> Order processing flows through Load Balancer → Web Frontend → Order API → Payment Service → SQL Database and Redis Cache.

---

## Architecture

```text
+-------------------+
| Discovery Engines |
+-------------------+
          |
          v
+-------------------+
| Normalization     |
| & Correlation     |
+-------------------+
          |
          v
+-------------------+
| Graph Database    |
| (Neo4j)           |
+-------------------+
          |
          +----------------+
          |                |
          v                v
+----------------+  +------------------+
| Visualization  |  | AI Assistant     |
| Engine         |  | Natural Language |
+----------------+  +------------------+
```

---

## Technology Stack

### Backend

* Python
* FastAPI
* Celery (optional)
* SQLAlchemy

### Discovery

* Nmap
* Psutil
* WMI
* SSH
* SNMP

### Graph Database

* Neo4j

### Frontend

* React
* TypeScript
* Cytoscape.js

### AI Layer

* OpenAI API
* Local LLM support
* Graph-aware retrieval

### Infrastructure

* Docker
* Docker Compose
* Kubernetes (future)

---

## Example Graph Model

### Nodes

* Server
* Network
* Application
* Service
* Database
* Load Balancer
* User

### Relationships

```text
Server RUNS Service

Application DEPENDS_ON Database

Service CONNECTS_TO Service

User USES Application

Application HOSTED_ON Server
```

Example:

```text
WebApp
   |
DEPENDS_ON
   |
   v
SQLServer

WebApp
   |
CONNECTS_TO
   |
   v
Redis
```

---

## Use Cases

### Operations

* Infrastructure visibility
* Dependency mapping
* Change tracking
* Incident response

### Security

* Attack surface discovery
* Unauthorized service detection
* Network visibility

### Architecture

* Documentation generation
* Dependency analysis
* System design reviews

### DevOps

* Environment inventory
* Deployment validation
* Service dependency tracking

---

## Future Roadmap

### Phase 1

* Host discovery
* Service discovery
* Dependency graph generation
* Interactive visualization

### Phase 2

* AI-powered impact analysis
* Natural language querying
* Architecture diagram generation

### Phase 3

* Cloud discovery (Azure, AWS, GCP)
* Kubernetes support
* CI/CD integration
* Alerting and change detection

### Phase 4

* Root cause analysis
* Predictive outage modeling
* Infrastructure digital twin
* Autonomous remediation recommendations

---

## Why This Project Exists

Most organizations have incomplete or outdated infrastructure documentation.

This project aims to create a continuously updated, intelligent map of infrastructure that helps engineers answer questions that traditionally require tribal knowledge:

* What depends on this server?
* What breaks if this database goes offline?
* Which applications are talking to this service?
* How does a customer request flow through the environment?

By combining automated discovery, graph modeling, visualization, and AI-assisted reasoning, the platform provides a living architecture model that stays current as environments evolve.

---

## Demo Scenario

1. Scan the environment.
2. Discover servers, applications, and databases.
3. Automatically generate a dependency graph.
4. Display a live architecture diagram.
5. Ask:

```text
What breaks if SQL01 goes down?
```

6. Receive:

```text
Affected Systems:
- Customer Portal
- Billing API
- Reporting Service
- ETL Jobs

Estimated Impact:
- Customer logins continue
- Billing operations fail
- Reporting unavailable
```

The result is a living architecture platform that combines infrastructure discovery, dependency analysis, visualization, and AI-assisted operations in a single system.
