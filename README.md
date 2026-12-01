# Saad Ahmed

### Full Stack Software Engineer | Building End-to-End Software & AI-Powered Applications

I build software across the full application lifecycle — from user-facing experiences and backend services to data, integrations, and deployment.

My focus is on **solving problems and delivering complete, maintainable software**, not limiting my engineering identity to a single language or framework. I enjoy working across application architecture, backend engineering, frontend development, real-time and distributed systems, and applied AI.

I value clear design, practical trade-offs, readable code, and continuous learning.

## Engineering Capabilities

| Area | What I work on |
|---|---|
| **Full Stack Development** | Building end-to-end web applications, connecting frontend experiences to backend services, implementing user workflows, and integrating data-driven features. |
| **Backend Engineering** | Designing REST APIs, implementing business logic, authentication and authorization, data access, validation, and maintainable service boundaries. |
| **Frontend Engineering** | Developing responsive application interfaces, integrating APIs, managing client-side state, and building interactive real-time experiences. |
| **Software Architecture** | Applying modular monolith, microservices, and layered approaches; separating responsibilities; designing module boundaries and service contracts. |
| **Integration & Distributed Systems** | Implementing real-time communication, synchronous service-to-service calls, asynchronous messaging, and integration events. |
| **AI Engineering** | Building document ingestion and retrieval workflows, embedding-based search, and context-grounded question answering with RAG. |
| **Data Engineering & Persistence** | Working with relational, document, cache, and vector data stores; modeling application data and implementing persistence layers. |
| **Delivery & Operations** | Containerizing applications, composing local environments, working with CI/CD, and adding monitoring and observability. |

## Technical Toolkit

These are tools and technologies I have applied in projects or hands-on practice. They describe the range of my work, not a claim of expert-level proficiency in every tool.

| Category | Technologies | Project evidence |
|---|---|---|
| **Languages** | C#, Python, TypeScript, JavaScript, SQL | ERPSystem, Ecommerce, ChatApplication, Mini-RAG, Learnova |
| **Backend & APIs** | ASP.NET Core, ASP.NET Core MVC, FastAPI, REST APIs, Entity Framework Core, ASP.NET Core Identity | ERPSystem, Ecommerce, ChatApplication, Mini-RAG, Learnova |
| **Frontend** | Angular, RxJS, TypeScript, Razor Views, HTML, CSS | ChatApplication, Learnova |
| **Architecture & Application Design** | Modular Monolith, Microservices, Layered Architecture, Dependency Injection, Repository, Unit of Work, MediatR | ERPSystem, Ecommerce, Learnova |
| **Communication & Integration** | SignalR, gRPC, RabbitMQ, MassTransit, Integration Events | ChatApplication, Ecommerce |
| **Databases & Storage** | SQL Server, PostgreSQL, MongoDB, Redis, Qdrant | ERPSystem, Ecommerce, ChatApplication, Mini-RAG |
| **AI & Retrieval** | Retrieval-Augmented Generation, Document Processing, Chunking, Embeddings, Vector Search, Prompt Templates | Mini-RAG |
| **Testing & Quality** | pytest, Unit Testing, Integration Testing, xUnit | Mini-RAG, ChatApplication |
| **DevOps & Observability** | Docker, Docker Compose, GitHub Actions, CI/CD, Nginx, Prometheus, Grafana | Mini-RAG, Ecommerce |
| **Cloud** | Microsoft Azure — hands-on learning and deployment practice | Personal learning projects |

## Selected Projects

The projects below show different parts of my engineering work: full-stack application development, backend architecture, distributed communication, and AI-powered systems.

### [Mini-RAG](https://github.com/labpy11/RAG_App)
**AI Engineering · Organization-owned project — labpy11**

A project-scoped Retrieval-Augmented Generation backend. It ingests documents, extracts and chunks their content, stores application metadata in MongoDB, and indexes embeddings in Qdrant. Questions are answered using retrieved context from the selected project, with English and Arabic prompt handling.

**What this demonstrates**
- Designing a document ingestion and RAG pipeline.
- Building API and business logic with FastAPI and Python.
- Working with embedding providers, vector search, and project-scoped retrieval.
- Separating persistence, provider, and application responsibilities.
- Adding unit/integration tests and a containerized observability stack.

**Technologies:** Python · FastAPI · MongoDB · Qdrant · Embeddings · Docker Compose · Prometheus · Grafana · pytest

[Explore the organization repository](https://github.com/labpy11/RAG_App)

### [ERPSystem](https://github.com/saadpy111/ERPSystem)
**Full Stack / Backend Engineering · Modular Monolith**

An ERP backend organized as a modular monolith. A single ASP.NET Core API host composes business modules for Accounting, HR, Identity and Tenant Management, Inventory, Procurement, Reporting, Subscriptions, and Website/Storefront capabilities.

**What this demonstrates**
- Structuring a large business application around module boundaries.
- Composing independently organized module projects into one API host.
- Implementing REST endpoints, persistence, authentication, and authorization.
- Working with tenant-aware data access and shared application infrastructure.
- Balancing modularity with the operational simplicity of a single deployable application.

**Technologies:** C# · ASP.NET Core 9 · Entity Framework Core · SQL Server · JWT · ASP.NET Core Identity

[Explore the repository](https://github.com/saadpy111/ERPSystem)

### [Ecommerce](https://github.com/saadpy111/Ecommerce)
**Backend Engineering · Microservices**

A microservices learning project made up of Basket, Catalog, Discount, and Order services. It explores how separate services coordinate through synchronous calls and asynchronous integration messaging.

**What this demonstrates**
- Defining service responsibilities and application boundaries.
- Using gRPC for synchronous communication between Basket and Discount.
- Publishing checkout integration events through RabbitMQ and MassTransit.
- Using different persistence technologies according to service needs.
- Orchestrating services and infrastructure for local development with Docker Compose.

**Technologies:** C# · ASP.NET Core 9 · gRPC · RabbitMQ · MassTransit · Redis · MongoDB · PostgreSQL · SQL Server · Docker Compose

[Explore the repository](https://github.com/saadpy111/Ecommerce)

### [ChatApplication](https://github.com/saadpy111/ChatApplication)
**Full Stack Development · Real-Time Web Application**

A one-to-one chat application with an ASP.NET Core backend and an Angular client. It combines authenticated APIs with SignalR to deliver real-time messaging and conversation updates.

**What this demonstrates**
- Building and integrating a backend API and frontend application.
- Implementing real-time messaging with SignalR.
- Supporting presence, typing indicators, delivery/read receipts, search, edits, and reactions.
- Implementing authentication with Identity and JWT.
- Working with SQL Server persistence and backend unit tests.

**Technologies:** ASP.NET Core 9 · Angular · TypeScript · SignalR · SQL Server · Entity Framework Core · JWT · xUnit

[Repository](https://github.com/saadpy111/ChatApplication) · [Live demo](https://chatapi11.runasp.net/)

### [Learnova](https://github.com/saadpy111/Learnova)
**Collaborative Training Project · E-Learning Application**

An e-learning platform developed as part of a collaborative training/graduation project. It includes course and lesson workflows, quizzes, student progress, role-based access, and a simulated purchasing flow.

**What this demonstrates**
- Developing MVC application workflows.
- Structuring a three-tier application across presentation, business logic, and data access.
- Working with relational data, Entity Framework Core, and SQL Server.
- Implementing role-based functionality for students, instructors, and administrators.
- Collaborating on a larger application as part of a training project.

**Technologies:** ASP.NET Core MVC · C# · Entity Framework Core · SQL Server · Razor Views · JavaScript · CSS

[Explore the collaborative project](https://github.com/saadpy111/Learnova)

## How I Approach Software Engineering

- **Start with the problem:** understand users, requirements, constraints, and expected behavior before choosing tools.
- **Choose architecture deliberately:** use the simplest structure that supports the system's current needs and expected evolution.
- **Build complete workflows:** consider frontend behavior, API contracts, persistence, validation, and operational concerns together.
- **Keep learning:** explore new tools and approaches when they solve a real engineering problem.

## Current Focus

- Expanding full-stack engineering skills across frontend, backend, and application design.
- Building reliable APIs and maintainable distributed systems.
- Improving RAG pipelines, retrieval quality, and evaluation.
- Strengthening cloud, automation, deployment, and observability skills.

## Contact

- **Email:** [saadahmadpy@gmail.com](mailto:saadahmadpy@gmail.com)
- **CV:** [View my resume](https://drive.google.com/file/d/1e6c4YQ7NETplJjs50qSpA7ljXYMRJce7/view?usp=drive_link)

---

<p align="center">
  <i>Explore the repositories to see the implementation details, engineering decisions, and different areas of software development behind each project.</i>
</p>
