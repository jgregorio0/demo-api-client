# demo-api-client

Java demo project for consuming third-party web APIs: client code, its tests against mocked APIs (WireMock), and the agent skills used to design, build and review them.

> **Status:** initial skeleton. The Maven project is set up; application code and tests are not written yet.

## Requirements

- Java 25
- Maven 3.9+

## Build

```bash
mvn compile      # compile
mvn test         # run tests
mvn package      # package
```

Coordinates: `dev.jgregorio.demo.spring:demo-api-client:1.0-SNAPSHOT`.

## Project structure

```text
demo-api-client/
├── src/main/java        # application code
├── src/main/resources   # configuration and resources
├── src/test/java        # tests
├── docs/                # reference documentation
├── .agents/skills/      # AI agent skills (see below)
├── AGENTS.md            # instructions for AI agents
└── pom.xml
```
