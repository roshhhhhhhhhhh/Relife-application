# ReLife

ReLife is a resource-sharing and opportunity platform concept. The repository currently contains two Java application paths:

- **Swing desktop application** in `ReLifeApp/src`, with user, job, saved-job, application, and administrator screens backed by MySQL.
- **Spring Boot REST backend** in `backend`, with APIs for authentication, users, resources, requests, preferences, and skills, plus a resource-matching service integration point.

These are separate implementations in the current repository. The README does not assume that the desktop client is connected to the Spring Boot API.

## Repository structure

```text
.
├── ReLifeApp/
│   ├── src/com/relife/       # Java Swing desktop application
│   └── images/               # UI image assets
├── backend/
│   ├── pom.xml
│   └── src/main/
│       ├── java/org/relife/  # Spring Boot application
│       └── resources/
│           └── application.properties
├── .env.example
├── .gitignore
└── README.md
```

## Technology

| Component | Technology |
| --- | --- |
| Desktop application | Java Swing |
| Backend | Java 17, Spring Boot 3.2.2 |
| Persistence | MySQL, Spring Data JPA / JDBC |
| Backend security dependency | Spring Security, BCrypt password encoder |
| Backend build | Maven |

## Backend setup

### Prerequisites

- JDK 17
- Maven
- MySQL

Create a MySQL database named `relife_app` (or set a different JDBC URL), then configure the environment:

**PowerShell**

```powershell
$env:DB_URL = "jdbc:mysql://localhost:3306/relife_app"
$env:DB_USERNAME = "root"
$env:DB_PASSWORD = "your-local-mysql-password"
$env:MATCHING_SERVICE_URL = "http://localhost:5000"
```

The matching service URL is configurable; the matching service itself is not included in this repository.

Start the backend:

```powershell
cd backend
mvn spring-boot:run
```

The backend uses port `8080` by default.

## Swing desktop application

The desktop source is under `ReLifeApp/src`. It uses a separate MySQL database named `relife_db` by default and expects MySQL Connector/J on the runtime classpath.

Configure its connection before launching:

**PowerShell**

```powershell
$env:RELIFE_DB_URL = "jdbc:mysql://localhost:3306/relife_db"
$env:RELIFE_DB_USERNAME = "root"
$env:RELIFE_DB_PASSWORD = "your-local-mysql-password"
```

The repository does not currently include a Maven or Gradle build definition for the Swing application, so its exact compile/run classpath depends on how MySQL Connector/J is installed locally.

## Build verification

From the `backend` directory:

```powershell
mvn package
```

This command is provided as a verification step. Build and runtime status should be confirmed in the environment where the project is run.

## Security and scope notes

- Keep database passwords and other local secrets in environment variables. Do not commit real values.
- The Swing application's legacy authentication code stores and compares user passwords directly, and its administrator flow is not suitable for production use without further security work.
- The backend currently has permissive request authorization in `SecurityConfig` and development seed accounts in `DataSeeder`. It should not be presented as production-secure until authorization and seed credentials are reviewed.
- No hosted deployment or production-readiness claim is made here.
