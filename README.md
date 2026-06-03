# Task Manager Backend

This repository contains the backend-only Spring Boot foundation for a portfolio Task Manager API. The current phase creates a clean Java 21, Maven, Spring Boot baseline without implementing Task CRUD yet.

## Quick path

1. Install Java 21.
2. Run tests with `mvnw.cmd test` on Windows or `./mvnw test` on Unix-like shells.
3. Build the backend with `mvnw.cmd package` on Windows or `./mvnw package` on Unix-like shells.

## Current scope

| Area | Decision |
|------|----------|
| Application type | Backend-only Spring Boot API foundation. |
| Java version | Java 21 LTS. |
| Build tool | Maven with Maven Wrapper. |
| Local database | In-memory H2 for local startup and persistence learning. |
| Tests | Spring Boot context-load baseline. |

## Architecture baseline

The project starts with simple Spring Boot layering because there is no business behavior yet. Packages are reserved for future configuration, shared code, and Task feature work, but no controller, service, repository, or entity is implemented in this bootstrap.

This keeps the design KISS: add abstractions when real Task behavior creates pressure for them, not before.

## Commands

| Goal | Windows | Unix-like shells |
|------|---------|------------------|
| Run tests | `mvnw.cmd test` | `./mvnw test` |
| Build artifact | `mvnw.cmd package` | `./mvnw package` |
| Start locally | `mvnw.cmd spring-boot:run` | `./mvnw spring-boot:run` |

## Deferred intentionally

The following are intentionally out of scope for this phase:

- Task CRUD behavior
- Frontend or client application
- Authentication
- CI/CD
- PostgreSQL
- Flyway
- Lombok
- OpenAPI

Those tools and features should be introduced only when a concrete learning or product requirement justifies them.
