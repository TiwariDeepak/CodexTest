# Repository Guidelines

## Project Structure & Module Organization
This repository contains the backend for the airline reservation system. Maven project files live at the root in `pom.xml`. Application code belongs under `src/main/java/com/airlinereservation/backend`, with packages split by responsibility such as `config`, `domain`, `repository`, and `service`. Runtime configuration lives in `src/main/resources`, including `application.yml` and `log4j2-spring.xml`. Tests belong in `src/test/java`, with test-only configuration in `src/test/resources`.

## Build, Test, and Development Commands
Use Maven with Java 21.

- `JAVA_HOME=$(/usr/libexec/java_home -v 21) mvn spring-boot:run` starts the backend locally.
- `JAVA_HOME=$(/usr/libexec/java_home -v 21) mvn test` runs the JUnit 5 test suite.
- `JAVA_HOME=$(/usr/libexec/java_home -v 21) mvn clean package` builds the application JAR.

If your environment defaults to another JDK, always set `JAVA_HOME` explicitly before running Maven.

## Coding Style & Naming Conventions
Use standard Spring Boot and Java conventions:

- 4-space indentation in Java files.
- Class names in `PascalCase`, methods and fields in `camelCase`, constants in `UPPER_SNAKE_CASE`.
- Keep package names lowercase, for example `com.airlinereservation.backend.service`.
- Prefer constructor injection for Spring beans.

Use Lombok only if it is introduced intentionally across the codebase; do not mix styles casually. Keep configuration keys grouped and readable in YAML.

## Testing Guidelines
The project uses JUnit 5 through `spring-boot-starter-test`. Name test classes with the `*Test` or `*Tests` suffix, for example `BookingServiceTest`. Add unit tests for business logic and Spring context tests only where wiring matters. Keep tests deterministic and independent of a live PostgreSQL instance unless the test explicitly targets database integration.

## Commit & Pull Request Guidelines
There is no established Git history yet, so start with clear commit messages in imperative form, such as `Add booking repository skeleton`. Keep each commit focused on one change. Pull requests should include a short summary, test evidence, configuration notes, and linked issue references when available.

## Configuration Notes
PostgreSQL settings are sourced from `application.yml` via environment variables. Do not commit secrets. Expose metrics through Actuator and Prometheus endpoints, and keep logging changes aligned with Log4j2 configuration.
