# TaskFlow Architecture

## 1. Overview

TaskFlow follows a classic three-tier architecture: a presentation tier (Angular), an application tier (Spring Boot REST API) and a data tier (PostgreSQL). The tiers communicate only through well-defined interfaces: HTTP/JSON between frontend and backend, and JPA/SQL between backend and database.

## 2. System Components

| # | Component | Responsibility |
|---|---|---|
| 1 | Angular frontend | Renders the user interface, handles user input and calls the REST API |
| 2 | Spring Boot backend | Exposes REST endpoints, validates input and applies business logic |
| 3 | Spring Data JPA / Hibernate | Maps Java objects to database tables and performs queries |
| 4 | PostgreSQL | Stores application data permanently |

## 3. Backend Layers

The backend is organised in layers so each class has one clear responsibility:

| Layer | Role |
|---|---|
| Controller | Receives HTTP requests, returns JSON responses and HTTP status codes |
| Service | Contains business logic |
| Repository | Spring Data JPA interface for database access |
| Entity | `Task` class mapped to the database table |

> Adjust class names above to match your actual code if they differ.

## 4. Request Flow

1. The user performs an action in the Angular interface.
2. Angular sends an HTTP request with a JSON body where needed.
3. Spring Boot receives the request in a REST controller.
4. The backend validates and processes the request.
5. Spring Data JPA / Hibernate reads from or writes to PostgreSQL.
6. The backend returns a JSON response with an HTTP status code.
7. Angular updates the interface with the result.

## 5. Architecture Diagram

```mermaid
flowchart LR
    U[Browser / User] --> A[Angular Frontend<br/>Netlify]
    A -- "HTTP + JSON" --> B[Spring Boot REST API<br/>Render]
    B --> J[Spring Data JPA / Hibernate]
    J --> D[(PostgreSQL<br/>Neon)]
```

Plain-text version:

```
Browser → Angular → REST API → Spring Boot → JPA/Hibernate → PostgreSQL
```

Image versions (also usable in the PowerPoint) are stored in the `diagrams/` folder:

![System architecture](../diagrams/architecture.png)

### Request flow

![Request flow](../diagrams/request-flow.png)

The editable Mermaid sources are `diagrams/architecture.mmd` and `diagrams/request-flow.mmd`.

## 6. Deployment

| Part | Platform |
|---|---|
| Frontend | Netlify |
| Backend | Render |
| Database | Neon PostgreSQL |

Database credentials are provided to the backend through environment variables (`DB_URL`, `DB_USERNAME`, `DB_PASSWORD`) and are never committed to the repository.

## 7. Design Decisions

- **REST + JSON:** a simple, widely supported way to decouple frontend and backend.
- **Separate deployments:** frontend and backend can be updated and scaled independently.
- **JPA / Hibernate:** removes boilerplate SQL and keeps the data model in Java.
- **Environment variables for configuration:** keeps secrets out of source control.
- **CORS:** the backend must allow requests from the Netlify frontend origin, since the two are hosted on different domains.
