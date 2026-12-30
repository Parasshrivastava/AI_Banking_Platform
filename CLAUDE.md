# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project state

Freshly generated Spring Boot 4.1.4 skeleton (Spring Initializr) for an AI bank fraud detection platform. Only the `@SpringBootApplication` main class (`com.Rps.AI_Banking_Platform.AiBankingPlatformApplication`) and a `contextLoads` test exist — there are no controllers, services, or persistence yet, so every HTTP route currently returns 404.

- Java 21 (`java.version` in `pom.xml`); only dependency is `spring-boot-starter-webmvc` (+ `spring-boot-starter-webmvc-test`).
- Config is YAML: `src/main/resources/application.yaml`. Server runs on the default port 8080.

## Commands

Use the Maven wrapper (`mvnw.cmd` on Windows, `./mvnw` elsewhere); it pins Maven 3.10.2. A global `mvn` 3.10.2 may also be on PATH.

```
./mvnw compile
./mvnw test
./mvnw test -Dtest=AiBankingPlatformApplicationTests            # single class
./mvnw test -Dtest=AiBankingPlatformApplicationTests#contextLoads  # single method
./mvnw spring-boot:run
./mvnw package          # executable jar in target/
```

No linter/formatter is configured.

## Gotchas

- **Docker Compose:** `compose.yaml` has no services, and the `spring-boot-docker-compose` dependency is intentionally commented out in `pom.xml`. Re-enabling that dependency while `compose.yaml` is empty prevents the app from starting (see `HELP.md`). Add a service before uncommenting it.
- **IntelliJ Community 2025.2 + Maven 3.10:** importing with "Use Maven wrapper" fails with `Guice/MissingImplementation ... ArtifactHandlerManager`. IntelliJ must use its Bundled Maven 3, or the wrapper must be pinned to 3.9.x. Command-line builds are unaffected.
- The empty `<licenses>`, `<developers>`, `<scm>` elements in `pom.xml` are deliberate overrides to stop inheriting them from the Spring Boot parent — don't delete them.
