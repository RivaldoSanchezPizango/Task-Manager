# Design: Bootstrap Task Manager Backend

## Technical Approach

Create a backend-only Maven Spring Boot 3.x project targeting Java 21 LTS. Use Spring Initializr-compatible structure so the foundation is recognizable, low-risk, and easy to learn from, while keeping dependency choices explicit. This satisfies the `backend-foundation` spec by adding only build/runtime/test baseline, H2-backed local configuration, and a context-load test; Task CRUD, auth, frontend, CI, PostgreSQL, Flyway, Lombok, and OpenAPI remain out of scope.

## Architecture Decisions

| Decision | Choice | Alternatives considered | Rationale |
|---|---|---|---|
| Build tool | Maven | Gradle/Kotlin DSL, manual non-standard build | Maven keeps dependency and lifecycle concepts explicit for learning and is widely recognizable in Spring Boot portfolios. |
| Runtime | Java 21 LTS | Java 17, latest non-LTS | Java 21 is current LTS, supported by Spring Boot 3.x, and gives a stable baseline without chasing short-lived releases. |
| Dependencies | Web, Validation, Data JPA, H2, Test starter | PostgreSQL, Flyway, Lombok, OpenAPI now | Minimal dependencies support API, validation, persistence learning, and tests without adding unused ceremony. |
| Boilerplate | No Lombok initially | Add Lombok from bootstrap | Explicit constructors, accessors, and object design are better for practicing Java/OOP fundamentals. |
| Product scope | Backend-only root project | Add frontend/client folders | The spec explicitly forbids frontend artifacts; keeping the root backend-only protects focus and review size. |
| Package structure | `config`, `common`, and future `task` package | Deep hexagonal packages now | Simple layered packages are enough for an empty bootstrap and can evolve when real domain behavior exists. |

## Data Flow

Bootstrap has no business request flow yet. The only runtime flow is application startup and test verification:

```text
Maven Wrapper -> Spring Boot app -> ApplicationContext
                         |
                         v
                  H2 local datasource
```

Future Task slices should flow through controller -> service -> repository/entity, but those packages should only receive concrete classes when CRUD is specified.

## File Changes

| File | Action | Description |
|---|---|---|
| `pom.xml` | Create | Spring Boot 3.x Maven project, Java 21, minimal dependencies, plugins. |
| `mvnw`, `mvnw.cmd`, `.mvn/wrapper/maven-wrapper.properties` | Create | Maven Wrapper for reproducible local build/test commands. |
| `src/main/java/com/rivaldo/taskmanager/TaskManagerApplication.java` | Create | Spring Boot application entry point. |
| `src/main/java/com/rivaldo/taskmanager/config/.gitkeep` | Create | Reserves configuration package for future real config classes. |
| `src/main/java/com/rivaldo/taskmanager/common/.gitkeep` | Create | Reserves shared cross-cutting package without adding premature abstractions. |
| `src/main/java/com/rivaldo/taskmanager/task/.gitkeep` | Create | Reserves future feature package; no CRUD classes yet. |
| `src/main/resources/application.yml` | Create | Local H2 datasource and JPA baseline; no external DB required. |
| `src/test/java/com/rivaldo/taskmanager/TaskManagerApplicationTests.java` | Create | Context-load test. |
| `README.md` | Create | Backend-only project purpose, prerequisites, commands, and current scope. |
| `.gitignore` | Modify | Keep Java/Maven build outputs ignored while preserving `.atl/`. |
| `openspec/config.yaml` | Modify after bootstrap | Fill `testing.test_command` and `testing.build_command` once commands exist. |

## Interfaces / Contracts

No HTTP or domain API contracts are introduced in this bootstrap. The only contract is operational: `./mvnw test` must run tests and `./mvnw package` must build the backend artifact without external infrastructure.

## Testing Strategy

| Layer | What to Test | Approach |
|---|---|---|
| Unit | None yet | No domain logic exists; do not add empty tests. |
| Integration | Spring context starts with local config | `@SpringBootTest` context-load test. |
| Build | Maven lifecycle and dependency resolution | Run `./mvnw test` and `./mvnw package` (`mvnw.cmd` on Windows). |
| E2E | Not applicable | No endpoints exist yet. |

## Migration / Rollout

No migration required. This is an initial bootstrap with no existing application data or runtime users.

## Open Questions

None.
