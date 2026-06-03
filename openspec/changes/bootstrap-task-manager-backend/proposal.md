# Proposal: Bootstrap Task Manager Backend

## Intent

Create a professional backend-only Spring Boot foundation for a portfolio Task Manager API. The goal is to teach scalable backend fundamentals—Java, Maven, Spring Boot, OOP, testing, and clean layering—without hiding decisions behind premature tooling or patterns.

## Scope

### In Scope
- Bootstrap a Java 21 LTS, Spring Boot 3.x, Maven backend project.
- Add minimal backend dependencies: Spring Web, Validation, Data JPA, H2, and Spring Boot Test.
- Establish initial package, configuration, and test baseline for later API features.

### Out of Scope
- No frontend, UI, or client artifacts.
- No full Task CRUD, authentication, deployment, or CI yet.
- Defer PostgreSQL, Flyway, Lombok, and OpenAPI until they support concrete learning needs.

## Capabilities

### New Capabilities
- `backend-foundation`: Defines the backend project bootstrap, build tool, runtime baseline, minimal dependencies, and test foundation.

### Modified Capabilities
- None.

## Approach

Use Spring Initializr conventions with Maven to reduce bootstrap risk while keeping dependency choices explicit. Target Java 21 LTS and Spring Boot 3.x. Use H2 for local persistence first, avoid Lombok so constructors and object design remain visible, and add only the packages needed to support future feature slices. Keep architecture layered and simple; defer hexagonal patterns until domain complexity justifies them.

## Affected Areas

| Area | Impact | Description |
|------|--------|-------------|
| `pom.xml` | New | Maven, Java 21, Spring Boot 3.x, minimal dependencies, test setup. |
| `src/main/java/com/rivaldo/taskmanager/` | New | Application entry point and future backend package structure. |
| `src/main/resources/application.yml` | New | Local H2, JPA, and runtime configuration. |
| `src/test/java/com/rivaldo/taskmanager/` | New | Context-load test and future test structure. |
| `openspec/config.yaml` | Modified | Later update build/test commands after bootstrap exists. |

## Risks

| Risk | Likelihood | Mitigation |
|------|------------|------------|
| Premature architecture complexity | Medium | Start with simple layers and add patterns only when needed. |
| Tooling ceremony distracts from backend fundamentals | Medium | Defer PostgreSQL, Flyway, Lombok, and OpenAPI. |
| Bootstrap exceeds review budget | Low | Split implementation into reviewable work-unit commits if needed. |

## Rollback Plan

Revert the bootstrap commit or remove generated Maven/Spring files and restore `openspec/config.yaml` test/build fields to their pre-bootstrap empty state.

## Dependencies

- Java 21 JDK.
- Maven or Maven Wrapper generated during bootstrap.
- Internet access for Spring Boot dependency resolution.

## Success Criteria

- [ ] Backend-only Spring Boot project exists with no frontend artifacts.
- [ ] Maven build and test command succeed locally.
- [ ] Minimal dependencies are justified and no deferred tools are added early.
- [ ] Foundation supports later Task API specs without implementing CRUD now.
