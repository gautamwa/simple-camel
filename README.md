# simple-camel

A minimal [Apache Camel](https://camel.apache.org/) application running on [Quarkus](https://quarkus.io/), using YAML DSL for route definitions and [Google Jib](https://github.com/GoogleContainerTools/jib) for container image builds.

## Tech Stack

| Component | Version |
|-----------|---------|
| Java | 17 |
| Quarkus | 3.17.7 |
| Camel Quarkus | 3.17.0 |
| Jib Maven Plugin | 3.4.4 |
| Base Image | eclipse-temurin:17-jre |

## What It Does

Two Camel routes defined in YAML DSL:

- **Timer route** — logs `Hello World from Camel + Quarkus!` every 5 seconds
- **REST route** — `GET /hello` returns `Hello from Camel + Quarkus!`

## Project Structure

```
src/main/resources/
├── routes/
│   └── hello.camel.yaml    # Camel routes (YAML DSL)
└── application.properties   # Quarkus configuration
```

Routes are auto-discovered from `src/main/resources/routes/*.yaml`.

## Prerequisites

- Java 17+
- Docker (for container builds)

Maven wrapper is included — no need to install Maven.

## Run Locally

```bash
./mvnw quarkus:dev
```

The app starts on port 8080. You should see timer logs every 5 seconds:

```
INFO  [hello-timer] Hello World from Camel + Quarkus!
```

Test the REST endpoint:

```bash
curl http://localhost:8080/hello
# Hello from Camel + Quarkus!
```

Quarkus dev mode supports live reload — edit `hello.camel.yaml` and changes apply immediately.

## Build

```bash
./mvnw package
```

Produces a Quarkus fast-jar in `target/quarkus-app/`.

## Container Image

This project uses [Google Jib](https://github.com/GoogleContainerTools/jib) to build container images directly from Maven — no Dockerfile needed.

### Build to local Docker daemon

```bash
./mvnw package jib:dockerBuild
```

Creates `camel-hello:latest` in your local Docker.

### Push to a registry (e.g., Artifactory)

Update the `<to><image>` in `pom.xml` to point to your registry:

```xml
<to>
    <image>your-registry.example.com/docker-local/camel-hello:1.0.0</image>
</to>
```

Then:

```bash
./mvnw package jib:build
```

Jib pushes directly to the registry — no local Docker daemon required. It authenticates via `~/.docker/config.json` or Maven `settings.xml`.

### Run the container

```bash
docker run -p 8080:8080 camel-hello:latest
```

### Platform note

The Jib config is currently set to build `linux/arm64` images (Apple Silicon). For `amd64`, update the `<platform>` block in `pom.xml`:

```xml
<platform>
    <architecture>amd64</architecture>
    <os>linux</os>
</platform>
```

## Adding New Routes

Create a new YAML file in `src/main/resources/routes/`:

```yaml
# src/main/resources/routes/my-route.camel.yaml
- route:
    id: my-route
    from:
      uri: "timer:my-timer?period=10000"
      steps:
        - log:
            message: "My new route!"
```

It will be picked up automatically on next startup (or immediately in dev mode).

## Configuration

Quarkus supports per-environment configuration via profiles:

| File | Purpose |
|------|---------|
| `application.properties` | Default config (all environments) |
| `application-dev.properties` | Dev overrides |
| `application-prod.properties` | Production overrides |

Activate a profile at runtime:

```bash
QUARKUS_PROFILE=prod java -jar target/quarkus-app/quarkus-run.jar
```

Properties can reference environment variables:

```properties
db.host=${DB_HOST:localhost}
api.key=${API_KEY}
```
