# iPaaS Container Build Strategy

## Context
Building an iPaaS where thousands of Camel workflows need their own container images, built continuously. Some workflows only differ in YAML routes/config, others need different Camel components (kafka, ftp, sql, etc.). Need a strategy that scales.

## The Core Insight: Two-Tier Approach

Don't build everything from scratch every time. Split into:

1. **Base images** (pre-built, cached) — one per dependency profile
2. **Workflow images** (built on-demand, fast) — just add routes + config on top of a base

```
Tier 1: Base Images (built rarely — minutes are OK)
┌─────────────────────────────────────────────────┐
│ base-common        → core, timer, log, rest     │
│ base-messaging     → + kafka, jms, amqp         │
│ base-file          → + ftp, sftp, file, aws-s3   │
│ base-database      → + sql, jdbc, jpa           │
│ base-full          → everything                  │
│ base-custom-{hash} → user-specified components   │
└─────────────────────────────────────────────────┘
        ↓ cached in Artifactory

Tier 2: Workflow Images (built per-workflow — must be seconds)
┌─────────────────────────────────────────────────┐
│ FROM base-messaging                             │
│ ADD routes/*.yaml → /app/routes/                │
│ ADD application.properties → /app/config/       │
│ ADD certs/ → /secrets/                          │
└─────────────────────────────────────────────────┘
        ↓ pushed to Artifactory
```

Tier 2 builds are **fast** (~2-5 seconds) because they just add a thin layer of YAML + config on top of a fat cached base.

---

## Options Comparison

### Option 1: Jib Core (Recommended for Tier 2)

**Best for:** Workflow image builds (Tier 2) at scale

```
API server receives workflow definition
    → selects appropriate base image
    → calls Jib Core to add routes + config as a layer
    → pushes to Artifactory
    → returns image tag
```

**Pros:**
- No Docker daemon needed — runs in any JVM process
- Talks directly to registry API (fast push, layer dedup)
- Full programmatic control from Java
- Layer caching is automatic — unchanged base layers never re-pushed
- Can run inside K8s pods trivially

**Cons:**
- Java-only library
- For Tier 1 (base image builds with Maven), you'd still use the Maven plugin or a separate build pipeline

**Speed:** ~2-5 seconds for Tier 2 (adding routes to cached base)

---

### Option 2: Kaniko (Best for building inside K8s)

**Best for:** Tier 1 base image builds inside Kubernetes

```
K8s Job with Kaniko container
    → reads a generated Dockerfile
    → builds image inside a pod (no Docker daemon)
    → pushes to registry
```

**Pros:**
- Runs inside K8s without Docker daemon or privileged mode
- Uses standard Dockerfiles (familiar, debuggable)
- Good for Tier 1 base image builds where you need `mvn package`

**Cons:**
- Slower than Jib for Tier 2 (has to process Dockerfile layers)
- Each build is a K8s Job — overhead for thousands of builds
- No native Java API (you'd shell out or create K8s Jobs)

**Speed:** ~30-60 seconds for a full build, ~10-15 seconds with good caching

---

### Option 3: Pre-built Base + ConfigMap Injection (No build at all)

**Best for:** Workflows that only differ in routes + config (no dependency changes)

```
One fat base image with ALL Camel components
    → deploy with different ConfigMaps/Secrets per workflow
    → routes injected via volume mount at /app/routes/
```

**Pros:**
- Zero build time for new workflows
- Simplest operationally — just `kubectl apply`
- One image to scan, patch, and maintain

**Cons:**
- Image is bloated (all components even if workflow uses 2)
- Doesn't work when custom dependencies are needed
- Startup may be slower due to unused component initialization

**Speed:** 0 seconds (no image build)

---

### Option 4: Buildpacks (Cloud Native Buildpacks)

**Best for:** If you want auto-detection and don't mind the overhead

**Pros:**
- Auto-detects Java/Quarkus and builds optimized images
- Rebasing (security patches to base OS without full rebuild)

**Cons:**
- Slowest option (~60-120 seconds per build)
- Less control over layering
- Overkill for "add YAML to base image"

**Not recommended** at thousands-of-builds scale.

---

## Recommended Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     iPaaS Control Plane                      │
│                                                              │
│  Workflow API                                                │
│      │                                                       │
│      ├─→ Does workflow need custom deps?                     │
│      │       │                                               │
│      │    NO ↓                          YES ↓                │
│      │    Select matching               Trigger Tier 1 build │
│      │    base image                    (Kaniko Job in K8s   │
│      │       │                           or CI/CD pipeline)  │
│      │       │                               │               │
│      │       ↓                               ↓               │
│      │    ┌──────────────────────────────────────┐           │
│      │    │  Tier 2: Jib Core (in API server)    │           │
│      │    │  - FROM base image                   │           │
│      │    │  - ADD workflow routes + config       │           │
│      │    │  - PUSH to Artifactory               │           │
│      │    │  - ~2-5 seconds                      │           │
│      │    └──────────────────────────────────────┘           │
│      │                    │                                   │
│      │                    ↓                                   │
│      │    Deploy to K8s (with secrets/certs mounted)         │
│      │                                                       │
│  Base Image Builder (runs on schedule or on-demand)          │
│      │                                                       │
│      ├─→ Nightly: rebuild base images with latest patches    │
│      ├─→ On-demand: new component combo requested            │
│      └─→ Push to Artifactory with content-hash tags          │
└─────────────────────────────────────────────────────────────┘
```

### Why this hybrid:
- **Jib Core for Tier 2** — fast, no daemon, perfect for the hot path (thousands/day)
- **Kaniko/CI for Tier 1** — heavier builds happen rarely (new base image combos)
- **ConfigMap injection** — for the simplest case (same base, just different routes), skip the build entirely

### Base Image Selection Logic

```
workflow.components = [kafka, log, timer]

1. Check if a pre-built base image covers these components
   → base-messaging covers kafka + log + timer ✓
   → Use base-messaging:latest

2. If no match, check if a custom base exists
   → Hash the sorted component list: sha256("kafka,log,timer") = abc123
   → Check Artifactory for base-custom-abc123
   → If exists, use it

3. If no cached base, trigger Tier 1 build
   → Kaniko/CI builds a new base with exactly these components
   → Tag as base-custom-abc123
   → Then proceed to Tier 2
```

## Summary

| Scenario | Solution | Build Time |
|----------|----------|------------|
| Routes + config only, common components | ConfigMap injection (no build) | 0s |
| Routes + config only, specific base needed | Jib Core Tier 2 | 2-5s |
| New component combination | Kaniko Tier 1 → Jib Core Tier 2 | 60s + 5s |
| Nightly security patching | CI/CD rebuilds all base images | Background |
