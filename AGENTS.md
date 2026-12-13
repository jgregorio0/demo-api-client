# AGENTS.md

Guide for AI agents working in this repository.

## Project

`demo-api-client`: Java API client demo.

- Build: Maven (`pom.xml`, wrapper in `.mvn/`)
- Java 25
- Group/Artifact: `dev.jgregorio.demo.spring:demo-api-client`
- Encoding: UTF-8

## Structure

- `src/main/java`, `src/main/resources`: application code and resources
- `src/test/java`: tests
- `.agents/`: agent resources (skills, etc.)

## Commands

```bash
mvn compile      # compile
mvn test         # run tests
mvn package      # package
```

## Conventions

- Documentation and communication language: English.
- Keep the existing code style and make minimal, focused changes.
- Add or update tests when changing behavior.
