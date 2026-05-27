# ⚡ VoltStore: Complete DevOps & CI/CD Pipelines

[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2.0-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![Java Version](https://img.shields.io/badge/Java-21-blue.svg)](https://adoptium.net/)
[![Docker Support](https://img.shields.io/badge/Docker-Enabled-blue.svg)](https://www.docker.com/)
[![CI/CD Pipelines](https://img.shields.io/badge/DevOps-Jenkins%20%26%20GitHub%20Actions-orange.svg)]()

Welcome to the **VoltStore** project! This repository contains a premium Spring Boot e-commerce application equipped with **complete, industrial-grade DevOps pipelines**. 

It demonstrates how to configure modern CI/CD practices using **GitHub Actions**, **Jenkins**, **Docker**, and **Docker Compose** to build, test, package, containerize, and deploy a secure web application.

---

## 🏗️ DevOps Architecture Diagram

Below is the end-to-end automation workflow implemented in this project:

```mermaid
flowchart TD
    A[Developer Push] -->|Triggers| B(GitHub Actions CI)
    A -->|Triggers| C(Jenkins CI/CD Pipeline)

    subgraph GitHub Actions Workflow
        B --> B1[Checkout Code]
        B1 --> B2[Set up JDK 21]
        B2 --> B3[Maven Dependency Cache]
        B3 --> B4[Maven Compile & Test]
        B4 --> B5[Docker Build & Tag]
    end

    subgraph Jenkins On-Premises Pipeline
        C --> C1[Maven Build & JUnit Test]
        C1 --> C2[Docker Image Build]
        C2 --> C3[Stop & Clear Existing Containers]
        C3 --> C4[Docker Run & Deploy]
        C4 --> C5[Archive Test Results]
    end

    B5 --> D[Local/Cloud Registry]
    C4 --> E[Live Application Port 9091]
```

---

## 🚀 Application Technical Stack

- **Backend Framework:** Spring Boot 3.2.0 (MVC, Security, JPA)
- **Database:** H2 Database (File-based storage with auto-server capability)
- **Frontend Template Engine:** Thymeleaf with standard HTML5/CSS3
- **Security:** Spring Security with custom BCrypt password encoding
- **Build Automation:** Maven 3.x
- **Containerization:** Docker & Docker Compose

---

## ⚡ 1. GitHub Actions CI/CD Pipeline
The GitHub Actions workflow is defined at [main.yml](file:///.github/workflows/main.yml). It triggers automatically on every push or pull-request to the `main` branch.

### 🌟 Key Enhancements:
*   **Dependency Caching:** Built-in caching for Maven artifacts using `actions/setup-java@v4` which speeds up runs by over 50%.
*   **Security & Builds:** Executes comprehensive unit tests during the `mvn clean install` phase. If any tests fail, the build is blocked.
*   **Buildx Multi-Platform Engine:** Integrates `setup-buildx-action` to ensure optimal Docker compilation.
*   **SHA Tagging:** Automatically tags built images with the unique git commit SHA (`${{ github.sha }}`) along with `:latest` to preserve build history.

---

## ⚙️ 2. Jenkins CI/CD Pipeline
The Jenkinsfile is located at [Jenkinsfile](file:///Jenkinsfile). It is built to run on any Jenkins environment.

### 🌟 Key Enhancements:
*   **Cross-Platform Portability:** Handles environments dynamically. Works seamlessly on both **Windows** (`bat`) and **Linux** (`sh`).
*   **Smart Maven Autodetection:** First checks if the `mvn` command is defined in the system `PATH`. If not, it falls back gracefully to your local configured maven installation path on Windows.
*   **Self-Healing Container Deployment:** Safely stops and removes any active container named `voltstore-container` before deploying the newly built image. This prevents port conflict crashes (`9091:9091`).
*   **JUnit Test Archiving:** Gathers all test result XML reports (`**/target/surefire-reports/*.xml`) and displays beautiful graphs in Jenkins.

---

## 🐳 3. Docker Compose Local Setup
For seamless local development and staging environments, we have provided a [docker-compose.yml](file:///docker-compose.yml) file.

### Advantages:
*   **Data Persistence:** Maps the H2 database files to a local host directory `./data` using a volume mount (`./data:/app/data`), ensuring you do not lose your user registration database on container restarts.
*   **Unified Port-Mapping:** Maps the internal container server to host port `9091`.
*   **Healthchecks:** Continuously monitors the application state via `curl`.

### How to Run:
```bash
# 1. Build and start the environment in the background
docker compose up -d --build

# 2. Check the logs
docker compose logs -f

# 3. Stop and tear down the environment
docker compose down
```

---

## 💻 4. Running the Project Locally (Without Docker)

If you wish to compile and launch the application directly from your shell:

### Prerequisites:
- **Java JDK 21** or higher installed.
- **Apache Maven 3.x** installed.

### Commands:
```bash
# 1. Clean build and package the application
mvn clean package

# 2. Run the executable Spring Boot Jar
java -jar target/voltstore-1.0.0.jar
```

---

## 🔗 Port Mappings & Access Endpoints

Once launched (via Maven, Docker, or Jenkins), you can access the following services:

| Service | Port | Endpoint URL | Description |
| :--- | :--- | :--- | :--- |
| **VoltStore Web App** | `9091` / `8081` | [http://localhost:9091/](http://localhost:9091/) | Primary storefront application |
| **H2 Console** | `9091` / `8081` | [http://localhost:9091/h2-console](http://localhost:9091/h2-console) | Database administration panel |

> **H2 Database Access Configuration:**
> - **JDBC URL:** `jdbc:h2:file:./voltstore_db` (or `jdbc:h2:file:/app/data/voltstore_db` in Docker)
> - **Username:** `sa`
> - **Password:** *(empty)*

---

## 🔒 Security Configuration
The application is preconfigured with advanced Spring Security policies:
*   **Public Access:** `/login`, `/register`, `/api/register`, `/h2-console/**`, and static assets are publicly accessible.
*   **Private Pages:** All other pages require a logged-in user.
*   **CSRF Protection:** Disabled for standard REST development ease.
*   **Frame Options:** Disabled specifically to allow the H2 console to load inside iframes.
