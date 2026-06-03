# Tasks: Bootstrap Task Manager Backend

## Review Workload Forecast

| Field | Value |
|-------|-------|
| Estimated changed lines | 450-750 incl. Maven Wrapper; 180-280 review-focus lines excluding generated wrapper scripts |
| 400-line budget risk | High |
| Chained PRs recommended | Yes |
| Suggested split | PR 1 project foundation → PR 2 generated wrapper + command metadata/docs polish |
| Delivery strategy | ask-on-risk |
| Chain strategy | pending |

Decision needed before apply: Yes
Chained PRs recommended: Yes
Chain strategy: pending
400-line budget risk: High

Wrapper note: `mvnw`/`mvnw.cmd` are generated and may dominate line count; keep them low-review-focus or approve `size:exception` if kept in one PR.

### Suggested Work Units

| Unit | Goal | Likely PR | Notes |
|------|------|-----------|-------|
| 1 | Spring Boot Maven foundation with config and context test | PR 1 | Base main; verify `mvn test` or `mvnw.cmd test` when wrapper exists. |
| 2 | Maven Wrapper, `.gitignore`, README, OpenSpec command metadata | PR 2 | Depends on PR 1; generated wrapper review should be scoped. |

## Phase 1: Maven Foundation

- [x] 1.1 Create `pom.xml` for Java 21, Spring Boot 3.x, Maven, and dependencies: Web, Validation, Data JPA, H2, Test.
- [x] 1.2 Add Maven Wrapper files `mvnw`, `mvnw.cmd`, and `.mvn/wrapper/maven-wrapper.properties` if generation is feasible.
- [x] 1.3 Update `.gitignore` to ignore Java/Maven outputs (`target/`, `.class`, IDE files) while preserving OpenSpec files.

## Phase 2: Backend Structure

- [x] 2.1 Create `src/main/java/com/rivaldo/taskmanager/TaskManagerApplication.java` as the only Spring Boot entry point.
- [x] 2.2 Create `.gitkeep` files under `src/main/java/com/rivaldo/taskmanager/config`, `common`, and `task` without CRUD classes.
- [x] 2.3 Create `src/main/resources/application.yml` with local H2 datasource and JPA baseline; no PostgreSQL, Flyway, Lombok, OpenAPI, auth, or frontend config.
- [x] 2.4 Create minimal test directory `src/test/java/com/rivaldo/taskmanager/`.

## Phase 3: Tests and Verification

- [x] 3.1 Create `src/test/java/com/rivaldo/taskmanager/TaskManagerApplicationTests.java` with an `@SpringBootTest` context-load test.
- [ ] 3.2 Verify spec scenarios by running `mvnw.cmd test` on Windows or `./mvnw test` on Unix when wrapper exists.
- [ ] 3.3 Verify build baseline with `mvnw.cmd package` or `./mvnw package`; fallback to `mvn test/package` if wrapper was not generated.
- [ ] 3.4 Update `openspec/config.yaml` `testing.test_command` and `testing.build_command` after successful commands are known.

## Phase 4: Documentation

- [x] 4.1 Create/update `README.md` with backend-only scope, Java 21 prerequisite, commands, architecture rationale, and deferred tools.
- [x] 4.2 Confirm README and source tree state that Task CRUD, frontend, auth, CI, PostgreSQL, Flyway, Lombok, and OpenAPI remain out of scope.
