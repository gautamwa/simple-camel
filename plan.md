# Plan: Restructure Camel App for Multi-Env + Secrets + Certs

## Context
The hello world Camel+Quarkus app is working. Now we need to restructure it for real-world use: multiple environments (dev/staging/prod), externally managed secrets, and supporting files like certs. Deploying to cloud Kubernetes with images pushed to Artifactory.

## Recommended Project Structure

```
camel/
├── pom.xml
├── mvnw / mvnw.cmd / .mvn/
│
├── src/main/resources/
│   │
│   ├── routes/                          # Camel YAML DSL routes
│   │   ├── hello.camel.yaml
│   │   ├── order-processing.camel.yaml  # (example future route)
│   │   └── ...
│   │
│   ├── application.properties           # Shared/default config (all envs)
│   ├── application-dev.properties       # Dev overrides
│   ├── application-staging.properties   # Staging overrides
│   └── application-prod.properties      # Prod overrides
│
├── deploy/                              # Kubernetes manifests
│   ├── base/                            # Kustomize base
│   │   ├── kustomization.yaml
│   │   ├── deployment.yaml
│   │   ├── service.yaml
│   │   └── configmap.yaml               # Non-secret config
│   │
│   └── overlays/                        # Per-env overrides
│       ├── dev/
│       │   ├── kustomization.yaml
│       │   └── config.env               # Dev-specific env vars
│       ├── staging/
│       │   ├── kustomization.yaml
│       │   └── config.env
│       └── prod/
│           ├── kustomization.yaml
│           └── config.env
│
└── src/main/java/org/acme/camel/       # (empty for now, YAML-only routes)
```

## How Each Concern Is Handled

### 1. Properties (per-environment config)

Quarkus has built-in profile support. Use `application-{profile}.properties`:

**`application.properties`** — defaults shared across all envs:
```properties
quarkus.http.port=8080
camel.main.routes-include-pattern=routes/*.yaml

# Placeholders — values come from env vars or secrets
db.host=${DB_HOST:localhost}
db.port=${DB_PORT:5432}
api.endpoint=${API_ENDPOINT:http://localhost:9090}
```

**`application-prod.properties`** — prod-specific overrides:
```properties
quarkus.log.level=INFO
quarkus.http.ssl.certificate.files=/secrets/tls/tls.crt
quarkus.http.ssl.certificate.key-files=/secrets/tls/tls.key
```

Activate a profile at runtime via env var: `QUARKUS_PROFILE=prod`

### 2. Secrets (passwords, API keys, tokens)

Since you have your own secret management tool, the pattern is:
- Secrets are **never** in the codebase or image
- Your secret manager injects them as either:
  - **Environment variables** → referenced in properties as `${SECRET_NAME}`
  - **Mounted files** → at a known path like `/secrets/`

In `application.properties`, reference them:
```properties
db.password=${DB_PASSWORD}                    # from env var
truststore.path=/secrets/certs/truststore.jks # from mounted file
truststore.password=${TRUSTSTORE_PASSWORD}    # from env var
```

In the K8s deployment, your secret manager mounts them into the pod (via sidecar, init container, or CSI driver — depends on your tool).

### 3. Certs & Supporting Files

Certs, keystores, truststores, etc. are mounted into the container at runtime:

```yaml
# In deployment.yaml
volumeMounts:
  - name: tls-certs
    mountPath: /secrets/tls
    readOnly: true
  - name: truststore
    mountPath: /secrets/certs
    readOnly: true
volumes:
  - name: tls-certs
    secret:
      secretName: camel-tls        # provided by your secret manager
  - name: truststore
    secret:
      secretName: camel-truststore
```

Routes reference them via properties:
```yaml
# In a route YAML
- route:
    from:
      uri: "https://{{api.endpoint}}"
      parameters:
        sslContextParameters: "#sslContext"
```

### 4. Kubernetes Manifests (Kustomize)

Using Kustomize (built into `kubectl`) for per-env customization:

**`deploy/base/deployment.yaml`** — shared deployment spec
**`deploy/overlays/dev/kustomization.yaml`** — dev patches (replicas, image tag, env vars)
**`deploy/overlays/prod/kustomization.yaml`** — prod patches (more replicas, resource limits, secret mounts)

Deploy with: `kubectl apply -k deploy/overlays/prod/`

## Files to Create/Modify

| File | Action |
|------|--------|
| `src/main/resources/application.properties` | Modify — add placeholder pattern for secrets/config |
| `src/main/resources/application-dev.properties` | Create — dev defaults |
| `src/main/resources/application-staging.properties` | Create — staging overrides |
| `src/main/resources/application-prod.properties` | Create — prod overrides |
| `pom.xml` | Modify — fix ARM64 platform for Jib, update Artifactory target |
| `deploy/base/deployment.yaml` | Create — K8s deployment with volume mounts for secrets/certs |
| `deploy/base/service.yaml` | Create — K8s service exposing port 8080 |
| `deploy/base/configmap.yaml` | Create — non-secret config as ConfigMap |
| `deploy/base/kustomization.yaml` | Create — base kustomization |
| `deploy/overlays/{dev,staging,prod}/kustomization.yaml` | Create — per-env overlays |
| `deploy/overlays/{dev,staging,prod}/config.env` | Create — per-env env vars |

## Key Principles

1. **Nothing secret in the image or repo** — all secrets come from your secret manager at deploy time
2. **Properties cascade**: `application.properties` (defaults) → `application-{profile}.properties` (overrides) → env vars (highest priority)
3. **Certs are mounted, not baked** — the image is environment-agnostic
4. **Same image, different config** — one image tag deployed to all envs, behavior differs only by config/secrets

## Verification
1. **Local dev**: `./mvnw quarkus:dev` uses default properties (no profile)
2. **Dev env**: `QUARKUS_PROFILE=dev ./mvnw quarkus:dev` uses dev overrides
3. **K8s deploy**: `kubectl apply -k deploy/overlays/dev/` → verify pod starts, `curl` the service
4. **Secrets**: Verify mounted secrets appear at expected paths inside the pod: `kubectl exec <pod> -- ls /secrets/`
