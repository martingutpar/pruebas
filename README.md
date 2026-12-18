# 📘 Development Guide
## 📑 Index
- [Introduction](#1️⃣-Introduction)
- [Execution Technologies](#2️⃣-Execution-Technologies)
- [Tools](#3️⃣-Tools)
- [Architecture](#4️⃣-Architecture)
- [Quality Control](#5️⃣-Quality-Control)
- [Deployment](#6️⃣-Deployment)
- [Development Process](#7️⃣-Development-Process)
- [Execution & Code Edition](#8️⃣-Execution--Code-Edition)
  
## 1️⃣ Introduction

**PixelForum** is a web application designed as an interactive forum for video game enthusiasts 🎮.  
Its architecture follows a **Single Page Application (SPA)** model , where the client-side interface is dynamically rendered by the browser while the backend provides data through API REST.  

The system is divided into three main layers:  
- 🖥️ **Client (Frontend):** Developed with **Angular**, responsible for the graphical interface and routing without page reloads.  
- 🧠 **Server (Backend):** Implemented with **Spring Boot**, which exposes a REST API that handles business logic, user authentication (JWT), and communication with the database. 
- 🗄️ **Database:** A **MySQL** relational database that stores users, posts, comments, topics and related data.  

In production, the Angular application is built and served by the Spring Boot server as static resources, so client and server are distributed in a **single Docker image**. Deployment is coordinated with **Docker Compose** (application + MySQL), and CI/CD pipelines are configured through **GitHub Actions**.

---

### 📋 Summary Table

| Category | Description |
|----------|-------------|
| 🧩 **Type** | Web SPA + REST API (client–server architecture) |
| 💻 **Technologies** | Java 21, Spring Boot, JPA/Hibernate, JWT, MapStruct, Angular, MySQL |
| 🛠️ **Tools** | Visual Studio Code, Git, GitHub Actions, Docker, Docker Compose |
| ✅ **Quality Control** | Unit, integration & system tests (JUnit 5, Karma/Jasmine, Selenium, RestAssured), static analysis (Sonar), coverage (JaCoCo) |
| 🚀 **Deployment** | Single Docker image published on DockerHub + Docker Compose |
| 🔁 **Development Process** | Iterative & incremental workflow; Git for version control; CI/CD pipelines using GitHub Actions |

---

## 2️⃣ Execution Technologies

- **Angular** — Framework for building the SPA interface and managing client-side routing. It consumes REST endpoints to render data dynamically. 🌐 [Angular](https://angular.dev)
  
- **Java 21** — Runtime used to execute the backend Spring Boot application (JRE 21 in the Docker image). 🌐 [Java](https://www.oracle.com/java/)

- **Spring Boot** — Runtime framework for the backend, managing application lifecycle, dependency injection, security and REST API execution. 🌐 [Spring Boot](https://spring.io)

- **MySQL Server** — Database engine used to persist application data. 🌐 [MySQL](https://www.mysql.com)
  
- **Docker & Docker Compose** — Docker runs the application in a container, and Docker Compose launches it together with the MySQL database as a single environment. 🌐 [Docker](https://www.docker.com) · [Docker Compose](https://docs.docker.com/compose)

---

## 3️⃣ Tools
  
- **Visual Studio Code (VS Code):** Main IDE used for developing both frontend (Angular) and backend (Spring Boot) modules, supporting extensions for Java, Docker, and Git integration. 🌐 [Visual Studio Code](https://code.visualstudio.com)

- **Git** — Version control system used to manage source code, track changes, and collaborate with team members. 🌐 [Git](https://git-scm.com)

- **GitHub** — Platform for hosting Git repositories, managing issues (Kanban board), pull requests, and CI/CD pipelines. 🌐 [GitHub](https://github.com)

- **GitHub Actions:** Automated CI/CD workflows for testing, packaging and publishing. 🌐 [Github actions](https://github.com/features/actions)

- **Maven:** Backend build and dependency management. 🌐 [Maven](https://maven.apache.org)

- **npm / Angular CLI:** Frontend build and dependency management. 🌐 [npm](https://www.npmjs.com)

- **springdoc-openapi / Swagger UI:** Generates the REST API documentation from the code. 🌐 [springdoc](https://springdoc.org)

- **JUnit 5 and Mockito:** Backend unit and integration tests. 🌐 [JUnit](https://junit.org/junit5/) · [Mockito](https://site.mockito.org)

- **Karma and Jasmine:** Frontend unit and integration tests. 🌐 [Karma](https://karma-runner.github.io) · [Jasmine](https://jasmine.github.io)

- **Selenium and RestAssured:** System tests, at UI level and REST API level respectively. 🌐 [Selenium](https://www.selenium.dev) · [RestAssured](https://rest-assured.io)

- **Sonar / JaCoCo:** Static analysis and backend coverage. 🌐 [Sonar](https://www.sonarsource.com) . [JaCoCo](https://www.jacoco.org)

- **Postman:** Manual testing of the REST API. 🌐 [Postman](https://www.postman.com)

---

## 4️⃣ Architecture

### Deployment Architecture

The application follows a **microservices-inspired deployment architecture**, with independent processes for the backend, frontend, and database:
- 🖥️ **Frontend (Angular)** — Runs as a separate process, served via **Node.js**, consuming the backend REST API.
- 🧠 **Backend (Spring Boot)** — Runs as an independent process exposing REST endpoints over **HTTPS**.
- 🗄️ **Database (MySQL)** — Runs as an independent process, accessed by the backend via the **JDBC protocol**.

All services communicate using standard protocols: the frontend and backend interact via **REST over HTTPS** (backend on port **8443**, frontend on port **4200**), while the backend connects to the database using **TCP/IP** (MySQL on port **3306**).

### API REST

The REST API documentation is automatically generated using **springdoc-openapi** and made available via Swagger UI.  
An HTML version is hosted using [raw.githack.com](https://raw.githack.com), providing a live view of the API specification, here:
 🌐 [Api-docs.html](https://rawcdn.githack.com/codeurjc-students/2025-PixelForum/65f151c814cd4a7f095f490b6a65a9393d05e418/docs/api/api-docs.html)

---

## 5️⃣ Quality Control

This section describes the quality assurance strategy applied to **PixelForum**, including automated tests on both backend and frontend, system-level tests, API validation, and static code analysis. All of them run automatically in the CI pipeline.
The goal of these quality controls is to ensure reliability, security, maintainability, and functional correctness across all components of the SPA + REST API architecture.

### 5.1 Server tests (Backend)
The backend (Spring Boot) includes automated tests that validate business logic, data access, and API behavior.

#### ✔️ Types of backend tests
- **Unit tests (JUnit 5 + Mockito):** Validate isolated service logic and utility classes without loading the Spring context. Dependencies such as repositories are mocked to ensure that only the business logic is tested in complete isolation.
- **Integration tests (JUnit 5 + Spring Boot Test):** Validate the interaction between services and repositories within a full Spring context.

#### 📊 Backend testing statistics
```bash
mvn test -Dgroups='unit'
mvn test -Dgroups='integration'
```
> 📌 *TODO: add number of tests and JaCoCo coverage or picture.*

### 5.2 Client tests (Frontend)
The frontend (Angular) includes unit and integration tests that validate UI logic and service communication.

#### ✔️ Types of client tests
- **Unit tests (Karma + Jasmine):** Validate Angular components and services using Angular’s TestBed with mocked dependencies. These tests verify component logic, service behavior, and simplified DOM interactions in isolation, without relying on external modules or real network calls.
- **Integration tests (Karma + Jasmine):** Validate frontend services by performing real HTTP requests against the running backend. These tests ensure that the Angular application communicates correctly with the Spring Boot backend, verifying data flow and real network integration.

#### 📊 Frontend testing statistics
```bash
npm run test:unit
npm run test:integration
```
> 📌 *TODO: add number of tests and coverage or picture.*

### 5.3 System Tests
System tests validate the application as a whole (frontend, backend and database) under real execution conditions. Two technologies are used: **Selenium WebDriver** for UI-level tests and **RestAssured** for API-level system tests.

#### 📊 System testing statistics
```bash
mvn test -Dgroups='e2e'
mvn test -Dgroups='selenium'
```
> 📌 *TODO: add number of tests and coverage or picture.*

### 5.4 Static Code Analysis and Coverage (SonarCloud + JaCoCo)
Code quality is continuously monitored with **SonarCloud**, the cloud version of SonarQube, and **JaCoCo** for test coverage. Both are integrated in the CI pipeline.

#### 🔎 SonarCloud
SonarCloud inspects the source code without executing it (backend and frontend) to detect bugs, code smells, security vulnerabilities (including security hotspots), and duplicated code. The project belongs to the **codeurjc-students** organization:

🌐 [PixelForum on SonarCloud](https://sonarcloud.io/project/overview?id=codeurjc-students_2025-PixelForum)

The analysis is evaluated against a **Quality Gate**: if the code does not meet the required conditions, the check fails and the pull request should not be merged.

#### 📊 Test coverage
Test coverage measures which lines and branches of the code are executed by the tests. The backend and the frontend use different tools:

- **Backend:** coverage is measured with **JaCoCo**. The report is generated when running the backend tests:
```bash
mvn verify
```
  and it is available at `backend/coverage/index.html`.

- **Frontend:** coverage is generated by the Angular test runner (Karma) when running the unit tests with coverage enabled:
```bash
npm run test:coverage
```

> 📌 *TODO: add a screenshot of the SonarCloud dashboard and, optionally, of the JaCoCo report + coverage percentage for backend and frontend.*

---

## 6️⃣ Deployment
 
### 6.1 Packaging and distribution
- **Single Docker image** for client and server: a multi-stage `Dockerfile` builds the Angular application, then the Spring Boot application (embedding the Angular build as static resources) and finally generates a lightweight JRE 21 image.
- **Docker Compose** coordinates the two services: the application (HTTPS on port **443**) and the **MySQL** database, with a healthcheck so the application only starts when the database is ready.
- The image and the compose file are published on DockerHub by the CD pipeline:
  - 🐳 Image: [martingutpar/pixelforum](https://hub.docker.com/r/martingutpar/pixelforum)
  - 📦 Compose file (OCI artifact): [martingutpar/pixelforum-compose](https://hub.docker.com/r/martingutpar/pixelforum-compose)

### 6.2 Image tags
| Tag | Meaning |
|-----|---------|
| `dev` | Latest development version |
| `x.y` (e.g. `0.1`) | Released version |
| `branch-datetime-commit` | Build of a specific branch/commit |
 
### 6.3 Running in production
See the [Execution](../README.md#-Execution) section of the README.
 
---

## 7️⃣ Development Process
The development process follows an iterative and incremental approach, based on the principles of the Agile manifesto, and relies on some best practices from Extreme Programming (XP), such as continuous integration, automated testing and frequent small deliveries, and from Kanban, such as visual task management and limiting work in progress. Scrum has not been applied, since there are no sprints, roles or ceremonies.

### 🧠 Task Management
- Tasks tracked through **GitHub Issues**, organized by phase.  
- Visual workflow managed with a **GitHub Projects** Kanban board.
> 📌 *TODO: add board screenshot.*  todo 🌐 [PixelForum Kanban board](https://github.com/orgs/codeurjc-students/projects/35)

### 🌿 Git
The source code is managed in a single **Git** repository hosted on GitHub, which contains both the backend and the frontend. The branching strategy is:
- `main`: stable branch. It only receives code through pull requests that pass the CI.
- `feature/*`: one branch per new functionality, merged into `main` after review and testing.
- `fix/*`: bug fixes, merged into `main` once solved and tested.

| Metric | Value |
|--------|-------|
| Commits | TODO |
| Branches created | TODO |
| Pull requests | TODO |
| Releases | TODO |

### ⚙️ Continuous Integration / Continuous Delivery
The automated workflows are defined with **GitHub Actions** (`.github/workflows`).

#### Continuous Integration
| Workflow | Trigger | Tasks |
|----------|---------|-------|
| `Basic Quality Control` | Push to any branch except `main` (only if backend or frontend code changes), or manually | Two independent chains of jobs, one per part of the project:<br>• Backend: compilation → unit tests.<br>• Frontend: compilation → unit tests. |
| `Complete Quality Control` | Pull request to `main` (only if backend or frontend code changes), or manually | Backend chain: compilation → unit tests → integration tests → system tests.<br>Frontend chain: compilation → unit tests → integration tests (running the backend with the `test` profile) → system tests with Selenium (running the Angular application). |
| `SonarCloud` | Push or pull request to `main` (only if backend or frontend code changes), or manually | Runs the backend tests with JaCoCo and sends the code analysis and the backend coverage to SonarCloud. |

The jobs of each chain depend on the previous one, so a failing step stops the rest. In this way, the quick `Basic Quality Control` gives feedback during development, and the `Complete Quality Control` and `SonarCloud` workflows verify the pull request before it is merged into `main`.

#### Continuous Delivery
The `Publish Docker image and compose` workflow builds the application image from `docker/Dockerfile`, publishes it on DockerHub, and publishes the Docker Compose file as an OCI artifact pointing to that image. The tags depend on what triggers it:

| Trigger | Published tags | Use |
|---------|----------------|-----|
| Push to `main` (merge of a development branch) | `dev` | Latest development version |
| GitHub release published (e.g. `0.1`) | `0.1`, `0.1.0` and `latest` | Stable release |
| Manual run on any branch or commit | `<branch>-<date>-<time>-<commit>` | Test build of a specific version |

Both the image (`pixelforum`) and the compose file (`pixelforum-compose`) are published with the same tags, and the published compose always references the main tag of its image. The DockerHub credentials are stored as GitHub secrets.

### 🏷️ Versioning
PixelForum uses a version number with the format `MAJOR.MINOR.PATCH`:
- **Release versions (`0.1`, `0.2`, `1.0`):** each one is published when the functionalities planned for a development phase are completed and tested: basic functionalities for `0.1`, intermediate for `0.2` and advanced for `1.0`.
- **Intermediate versions (`0.1.1`, `0.1.2`…):** correspond to the incremental steps developed between two releases, such as new parts of a functionality, fixes and improvements.

Release procedure:
1. The functionalities of the version are developed in `feature/*` and `fix/*` branches, and merged into `main` through pull requests that pass the CI.
2. When the version is complete, it is released: the CD pipeline builds the Docker image and publishes it on DockerHub with the number of that version.
3. The documentation is updated with the new functionalities and the table below.
 
| Version | Date | Description |
|---------|------|-------------|
| 0.1 | TODO/TODO/2026 | Basic functionalities: registration/login, posts, topics, comments and replies, likes, image upload, public profiles, admin moderation, Docker packaging. |
| 0.2 | — | Intermediate functionalities (planned). |
| 1.0 | — | Advanced functionalities (planned). |

---

## 8️⃣ Execution & Code Edition

### 8.1 **Clone the repository:**
To start working with the project, clone the Git repository using the following command:
```bash
git clone https://github.com/username/pixelforum.git
cd 2025-PixelForum
```

### 8.2 **Execution**
To run the application from the source code you need **Java 21**, **Maven**, **Node.js 22** with npm, and **Docker** (or a local MySQL installation) for the database.

#### Backend (Spring Boot)
1. Ensure that the MySQL database is running locally. For example, start the MySQL server and make sure the database dbpixelforum exists, or create it using:
```sql
CREATE DATABASE dbpixelforum;
```
2. Configure your application.properties file with the correct database credentials.
3. Run the Spring Boot backend using Maven:
```bash
cd backend
mvn spring-boot:run
```
The backend server will start at:
[https://localhost:8443](https://localhost:8443)

#### Frontend (Angular)
1. Navigate to the frontend directory:
```bash
cd frontend
```
2. Run the Angular application:
```bash
npm start
```
The frontend will be available at:
[https://localhost:4200](https://localhost:4200)
It will communicate with the backend API at [https://localhost:8443](https://localhost:8443).

### 8.3 Using Development Tools
- **IDE / Editor:** The project can be edited using IntelliJ IDEA or Visual Studio Code. These environments provide syntax highlighting, debugging tools, and integration with Git.
- **Git and GitHub:** work is done in `feature/*` or `fix/*` branches, and merged into `main` with pull requests (see [Git](#-git)).
- **Postman:** used to try the REST API without the frontend. The file [`Postman_collection.json`](Postman_collection.json) contains examples of requests for all the API operations with sample data. To use it:
  1. Start the backend (see [Execution](#82-execution)).
  2. In Postman, click on *Import* and select the file.
  3. Disable *SSL certificate verification* in Postman settings, since the server uses a self-signed certificate.
- **Swagger UI:** the API documentation can also be explored (and tried) at **https://localhost:8443/swagger-ui.html** while the backend is running. TODO ver si pongo el link estatico raro ese tambien

### 8.4 Running Tests
#### Backend
From the `backend` folder:
```bash
mvn test -Dgroups='unit'          # unit tests
mvn test -Dgroups='integration'   # integration tests
mvn test -Dgroups='e2e'           # backend system tests (RestAssured)
```
The coverage report is generated with `mvn verify` (see [5.4](#54-static-code-analysis-and-coverage-sonarcloud--jacoco)).

#### Frontend
From the `frontend` folder:
```bash
npm run test:unit                 # unit tests
npm run test:coverage             # unit tests with coverage report
```
Integration tests need the backend running with the `test` profile:
```bash
cd backend
mvn spring-boot:run -Dspring-boot.run.profiles=test
```
and then, in another terminal:
```bash
cd frontend
npm run test:integration
```
System tests (Selenium) need the Angular application running in test mode:
```bash
cd frontend
npm run start:test
```
and then, in another terminal:
```bash
cd backend
mvn test -Dgroups='selenium'
```
These tests, as well as the unit and integration tests, are also executed automatically by the [CI workflows](#️-continuous-integration--continuous-delivery).

### 8.5 Creating a release
Releases are created from `main` once all the functionalities of the version are merged:
1. Update the version number in the backend (`pom.xml`) and in the frontend (`package.json`), and merge it into `main` through a pull request that passes the CI.
2. In GitHub, go to *Releases* → *Draft a new release*, create a new tag with the release number (e.g. `0.1`) targeting `main`, write the description with the new functionalities and publish it.
3. Publishing the release triggers the `Publish Docker image and compose` workflow, which publishes the Docker image and the compose file on DockerHub with the tags of that version and `latest` (see [Continuous Delivery](#continuous-delivery)).
4. Check in DockerHub that the new tags are available, and update the version table of the [Versioning](#️-versioning) section.

An image of any branch or commit can also be published manually, without creating a release, from the *Actions* tab → *Publish Docker image and compose* → *Run workflow*.










## 4️⃣ Architecture
 
### 4.1 Domain model
Persistent entities of the application, their attributes and relationships:
 
```mermaid
erDiagram
    USER ||--o{ POST : "writes"
    USER ||--o{ COMMENT : "writes"
    USER }o--o{ POST : "likes"
    USER }o--o{ COMMENT : "likes"
    TOPIC ||--o{ POST : "groups"
    POST ||--o{ COMMENT : "has"
    COMMENT ||--o{ COMMENT : "replies"
    POST ||--o{ IMAGE : "includes"
    USER ||--o| IMAGE : "avatar"
 
    USER {
        long id
        string username
        string email
        string passwordHash
        string role
    }
    POST {
        long id
        string title
        string content
        datetime createdAt
        datetime updatedAt
    }
    COMMENT {
        long id
        string content
        datetime createdAt
        datetime updatedAt
    }
    TOPIC {
        long id
        string name
        string description
    }
    IMAGE {
        long id
        string name
    }
```
> 📌 *TODO: adjust attributes/relationships to the final JPA entities (e.g. if images are stored as a separate entity or not).*
 
### 4.2 REST API
The REST API documentation is automatically generated using **springdoc-openapi** and exposed through Swagger UI. An HTML version is hosted using [raw.githack.com](https://raw.githack.com):
🌐 [Api-docs.html](https://rawcdn.githack.com/codeurjc-students/2025-PixelForum/65f151c814cd4a7f095f490b6a65a9393d05e418/docs/api/api-docs.html)
 
> 📌 *TODO: regenerate api-docs.html with the version 0.1 endpoints (comments, likes, images, admin) and update the commit hash in the link.*
 
### 4.3 Server architecture
The backend is organized in layers. Each layer only depends on the one below it:
 
```mermaid
classDiagram
    direction TB
    class RestControllers
    class Services
    class Repositories
    class Entities
    class DTOs
    class Mappers
    class Security
 
    RestControllers --> Services
    RestControllers --> DTOs
    Services --> Repositories
    Services --> Mappers
    Mappers --> DTOs
    Mappers --> Entities
    Repositories --> Entities
    Security --> Services
```
 
| Layer | Responsibility |
|-------|----------------|
| **REST Controllers** | Expose the REST endpoints, validate the input and translate HTTP requests/responses. They contain no business logic. |
| **Services** | Business logic and authorization rules (e.g. only the author or an administrator can edit/delete a post or comment). |
| **Repositories** | Data access with Spring Data JPA against MySQL. |
| **Entities** | JPA persistent classes (domain model). |
| **DTOs & Mappers** | DTOs define what is exchanged with the client; MapStruct mappers convert between entities and DTOs. |
| **Security** | JWT authentication/authorization filters and security configuration. |
 
> 📌 *TODO: replace the generic boxes by the real classes if your tutor asks for it (PostRestController, PostService, PostRepository…), but without attributes or methods.*
 
### 4.4 Client architecture
The Angular application is organized in these layers:
 
```mermaid
classDiagram
    direction TB
    class Components
    class Services
    class Models
    class Routing
    class Guards
 
    Routing --> Components
    Routing --> Guards
    Guards --> Services
    Components --> Services
    Components --> Models
    Services --> Models
```
 
| Layer | Responsibility |
|-------|----------------|
| **Components** | Render the UI and handle user interaction (feed, post detail, comments, profile, login…). |
| **Services** | Communicate with the REST API through `HttpClient` and keep shared state (e.g. authentication). |
| **Models** | TypeScript interfaces matching the DTOs of the API. |
| **Routing & Guards** | Navigation between views and protection of routes depending on the user role. |
 
> 📌 *TODO: adapt to the real components/services (e.g. CommentComponent, CommentListComponent, AuthService, PostService…).*
 
---