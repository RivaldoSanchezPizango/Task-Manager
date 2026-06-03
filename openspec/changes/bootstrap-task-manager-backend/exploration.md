## Exploration: Initial backend-only Spring Boot bootstrap

### Current State
The project is intentionally almost empty. The root contains only `.gitignore`, `.atl/skill-registry.md`, and OpenSpec scaffolding. `openspec/config.yaml` states the project goal is a backend-only Java Spring Boot Task Manager API, with no Java project, build tool, CI, formatter, linter, or test runner detected yet. `openspec/specs/` and `openspec/changes/archive/` are empty, so there are no existing domain requirements or implementation patterns to preserve.

### Affected Areas
- `pom.xml` or `build.gradle(.kts)` — the bootstrap must choose one build tool and define Spring Boot, Java, dependencies, and test execution.
- `src/main/java/...` — initial backend package structure will establish the learning architecture for controllers, services, domain/model, persistence, and configuration.
- `src/main/resources/application.yml` — runtime profile, datasource, JPA, and API documentation configuration will start here.
- `src/test/java/...` — the bootstrap should add a working test runner and initial context/API test examples.
- `openspec/config.yaml` — later phases should update test/build commands after the Java project exists.

### Approaches
1. **Spring Initializr baseline with Maven** — Generate a standard Spring Boot project, then adjust structure and dependencies deliberately.
   - Pros: Uses official Spring conventions, reduces bootstrap mistakes, is easy for recruiters and learners to recognize, and keeps early complexity low.
   - Cons: Requires pruning defaults and explaining why each dependency exists instead of accepting generator output blindly.
   - Effort: Low

2. **Manual Maven bootstrap** — Write `pom.xml`, wrapper files, and source layout by hand.
   - Pros: Maximum teaching value for understanding Maven and Spring Boot internals.
   - Cons: Higher risk of version/plugin mistakes, slower start, and less value than focusing learning effort on API design, testing, persistence, and clean layering.
   - Effort: Medium

3. **Gradle bootstrap** — Use Spring Initializr or manual setup with Gradle/Kotlin DSL.
   - Pros: Powerful build model and concise DSL; common in some modern JVM teams.
   - Cons: Adds build-tool learning overhead that does not directly improve this first portfolio backend; Maven is more explicit and easier to inspect for dependency learning.
   - Effort: Medium

### Recommendation
Use **Spring Initializr with Maven**, Java **21 LTS**, and Spring Boot **3.x**. This is the best KISS choice for a learning-focused portfolio backend: standard enough to be credible, explicit enough to teach dependencies, and simple enough to avoid build-tool distraction.

Recommended initial dependencies: Spring Web, Spring Validation, Spring Data JPA, H2 Database, and Spring Boot Test. Add PostgreSQL when persistence moves beyond local/in-memory development. Add Flyway when the first stable relational schema is introduced; adding it before meaningful schema decisions creates ceremony without learning value. Avoid Lombok initially so OOP, constructors, immutability, and DTO design stay visible. Add Springdoc/OpenAPI once the first real endpoint contract exists, not during an empty bootstrap.

Recommended package shape: start with a clear layered structure such as `com.rivaldo.taskmanager.task` for the first feature slice, containing `controller`, `service`, `repository`, `model/entity`, and `dto` packages only when each has a real responsibility. Keep it simple and feature-oriented enough to scale, but do not introduce hexagonal ports/adapters before there is domain complexity that justifies them.

Initial testing strategy: enable JUnit 5 through Spring Boot Test, add one context-load test, then add focused unit tests for service behavior and slice/integration tests for web and persistence as features appear. Prefer tests that explain business behavior over tests that only mirror implementation.

### Risks
- Starting with too many architecture patterns can hide fundamentals instead of teaching SOLID and Clean Code.
- Adding Lombok too early can weaken learning around constructors, equality, immutability, and explicit object design.
- Adding PostgreSQL, migrations, and OpenAPI before real endpoints/schema may create unused configuration noise.
- A full bootstrap plus first feature may exceed the 400-line review budget; tasks should split bootstrap, first endpoint, persistence, and docs into reviewable work units if needed.

### Ready for Proposal
Yes — propose a backend-only Spring Boot bootstrap that creates the Maven/Spring Boot foundation, Java 21 setup, minimal dependencies, clean layered package conventions, H2 local persistence, and a working test baseline. The orchestrator should tell the user that the goal is not to build the whole app yet; it is to lay a clean foundation that teaches the right backend concepts without premature complexity.
