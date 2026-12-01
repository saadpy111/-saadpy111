<h1 align="center">Saad Ahmed</h1>
<h3 align="center">Backend .NET Developer | AI & RAG Engineering</h3>

<p align="center">
  Building backend systems with C# and ASP.NET Core, and exploring applied AI through Python-based Retrieval-Augmented Generation.
</p>

---

## About

I am a backend-focused developer interested in building maintainable APIs, organizing business capabilities into clear application boundaries, and connecting services through reliable communication patterns.

My work combines **.NET backend development** with hands-on **AI/RAG engineering**. Across my projects, I have worked with modular monoliths, microservices, real-time applications, document retrieval pipelines, and containerized environments.

I focus on practical implementation, continuous learning, and understanding the engineering decisions behind the systems I build.

## Technical Skills

The technologies below are grouped by the engineering work I have applied them to in my repositories and hands-on projects.

| Area | Skills and technologies | Applied in |
|---|---|---|
| **Backend development** | C#, .NET 9, ASP.NET Core Web API, ASP.NET Core MVC, REST APIs, Entity Framework Core, ASP.NET Core Identity | ERPSystem, Ecommerce, ChatApplication, Learnova |
| **Application architecture** | Modular monolith, microservices, layered architecture, dependency injection, repository and Unit of Work patterns | ERPSystem, Ecommerce, Learnova |
| **Service communication** | SignalR, gRPC, RabbitMQ, MassTransit, asynchronous integration events | ChatApplication, Ecommerce |
| **AI & RAG** | Python, FastAPI, document ingestion, PDF/TXT processing, chunking, embeddings, vector retrieval, prompt-based question answering | Mini-RAG |
| **Databases & storage** | SQL Server, MongoDB, PostgreSQL, Redis, Qdrant | ERPSystem, Ecommerce, ChatApplication, Mini-RAG |
| **Frontend integration** | Angular, TypeScript, RxJS, HTML, CSS, Razor Views | ChatApplication, Learnova |
| **DevOps & observability** | Docker, Docker Compose, GitHub Actions, CI/CD, Nginx, Prometheus, Grafana | Mini-RAG, Ecommerce |
| **Testing** | pytest unit and integration testing, xUnit | Mini-RAG, ChatApplication |
| **Cloud practice** | Microsoft Azure — hands-on learning and deployment practice | Personal learning projects |

## Featured Projects

### 1. [Mini-RAG](https://github.com/labpy11/RAG_App)
**AI Engineering · Organization-owned project (labpy11)**

A project-scoped Retrieval-Augmented Generation backend that ingests documents, creates searchable chunks, stores document metadata in MongoDB, and indexes embeddings in Qdrant. Questions are answered using retrieved context scoped to the selected project, with Arabic and English prompt handling.

**Engineering focus**
- FastAPI backend and structured application layers.
- Document processing, chunking, embedding generation, and vector similarity search.
- Provider abstraction for chat and embedding integrations.
- Unit and integration tests with pytest.
- Docker Compose deployment with Nginx, Prometheus, Grafana, and Alertmanager.

[Repository](https://github.com/labpy11/RAG_App)

### 2. [ERPSystem](https://github.com/saadpy111/ERPSystem)
**Backend Engineering · Modular Monolith**

An ERP backend built with ASP.NET Core 9. A single API host composes business modules for Accounting, HR, Identity and Tenant Management, Inventory, Procurement, Reporting, Subscriptions, and Website/Storefront capabilities.

**Engineering focus**
- Modular monolith structure with module-specific projects and dependency registration.
- ASP.NET Core APIs and Entity Framework Core persistence.
- SQL Server, authentication, JWT, and permission-based authorization.
- Tenant-aware data access in supported module contexts.

[Repository](https://github.com/saadpy111/ERPSystem)

### 3. [Ecommerce](https://github.com/saadpy111/Ecommerce)
**Backend Engineering · Microservices**

An ASP.NET Core 9 microservices project composed of Basket, Catalog, Discount, and Order services. It explores synchronous gRPC calls and asynchronous event-driven communication between services.

**Engineering focus**
- Service boundaries and separate application/infrastructure projects.
- RabbitMQ and MassTransit integration events for Basket-to-Order checkout.
- gRPC communication between Basket and Discount.
- Service-specific persistence using Redis, MongoDB, PostgreSQL, and SQL Server.
- Docker Compose for local infrastructure orchestration.

[Repository](https://github.com/saadpy111/Ecommerce)

### 4. [ChatApplication](https://github.com/saadpy111/ChatApplication)
**Backend + Frontend · Real-Time Communication**

A one-to-one chat application with an ASP.NET Core API and Angular client. SignalR handles live messaging and conversation updates alongside authenticated HTTP APIs.

**Engineering focus**
- ASP.NET Core 9, ASP.NET Core Identity, JWT, and SQL Server.
- SignalR messaging, presence, typing indicators, delivery/read receipts, and reactions.
- Angular, TypeScript, and RxJS client integration.
- Backend unit tests with xUnit.

[Repository](https://github.com/saadpy111/ChatApplication) · [Live demo](https://chatapi11.runasp.net/)

### 5. [Learnova](https://github.com/saadpy111/Learnova)
**Collaborative Training Project · E-Learning**

An e-learning platform developed as part of a collaborative training/graduation project. It covers course and lesson management, quizzes, student progress, and role-based workflows.

**Engineering focus**
- ASP.NET Core MVC, Entity Framework Core, and SQL Server.
- Three-tier application structure with Presentation, Business Logic, and Data Access layers.
- Repository and Unit of Work patterns.
- Student, Instructor, and Admin roles.
- Simulated purchasing flow.

[Repository](https://github.com/saadpy111/Learnova)

## Engineering Interests

- Designing maintainable backend systems and clear module boundaries.
- Building service-to-service communication with synchronous APIs and asynchronous messaging.
- Developing RAG pipelines, vector retrieval, and document-grounded applications.
- Containerization, CI/CD, monitoring, and cloud deployment practices.

## Contact

- **Email:** [saadahmadpy@gmail.com](mailto:saadahmadpy@gmail.com)
- **CV:** [View my resume](https://drive.google.com/file/d/1e6c4YQ7NETplJjs50qSpA7ljXYMRJce7/view?usp=drive_link)

---

<p align="center">
  <i>Explore the repositories to see the implementation details, architecture, and technical decisions behind each project.</i>
</p>
