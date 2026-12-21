# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Single Helm chart (`charts/planufacture/`) deploying a microservices-based Kubernetes application. The chart manages multiple microservices (UI, domain, gateway, configServer, diomacConnector), an optional AxonServer StatefulSet, secrets, ingress, and CronJobs. MongoDB is external (terraform's shared in-cluster replica set); the chart only references connection-string Secrets.

## Commands

### Lint
```bash
# Requires: helm, python3 (for yamllint/yamale), chart-testing CLI
ct lint --config ct.yaml
```

### Helm Template Rendering (local validation)
```bash
helm template my-release charts/planufacture/ -f values/values-dev.yaml
```

### Install/Upgrade (requires cluster access)
```bash
helm upgrade --install <release-name> charts/planufacture/ \
  -f values/values-dev.yaml \
  --namespace <namespace> \
  --timeout 10m
```

### Test
```bash
helm test <release-name> --namespace <namespace>
```

There is no Makefile or package.json. All CI automation is in GitHub Actions workflows.

## Architecture

### Multi-Service Template Pattern
The core design pattern is a **single deployment template** (`templates/deployment.yaml`) that loops over `values.microServices` to generate one Deployment per service. The same pattern applies to `service.yaml`. Each microservice entry in values can declare `.service`, `.mongo`, `.rabbit`, `.axon` flags to conditionally attach environment variables and dependencies. Per-service `resources` can be set with a fallback to the global `resources` default. Every component ships a default `resources` block in `values.yaml` (memory request = limit, CPU request only, except the domain and Axon Server, which also have a CPU limit); env overrides deep-merge onto it, so an override must set both request and limit for memory. CPU requests are sized to measured use, not peaks (Dec 2026, from 7 days of Prometheus data): every millicore requested is node capacity the cluster autoscaler pays for, and without a CPU limit a pod still bursts into idle CPU. But a request is also the pod's share of CPU when its node is busy, so components others depend on keep more than they use: config-server 50m (every service waits for it at startup, and a drain starts many JVMs on one node at once) and Axon Server 200m (every command and event read). The domain and solver burst past a core; their requests stay at 200m / 100m so a busy node's CPU is shared sensibly without reserving a core per tenant. JVM services also set `javaToolOptions` (rendered as `JAVA_TOOL_OPTIONS` unless the service's `env` already defines it) to raise `MaxRAMPercentage`, because the images set no heap flags and the JVM default is 25% of the limit. The domain's and the solver's also carry `-XX:+UseG1GC`: below 2 processors (Java counts them from the CPU limit) or 1792Mi the JVM picks the Serial collector, whose pauses stall the domain's liveness probe and whose small young generation let the solver reach its memory limit before a full GC. An environment that overrides either service's `javaToolOptions` must keep that flag.

Every microservice Deployment gets `topologySpreadConstraints` from `topologySpread.constraints`: node skew of at most 1 (hard, `DoNotSchedule`, so 2 replicas never share a node) and spread across zones (soft, `ScheduleAnyway`). The template adds the service's own selector labels as `labelSelector` and `matchLabelKeys: [pod-template-hash]` to any constraint that doesn't set them. `microServices.<name>.topologySpreadConstraints` replaces the defaults for one service (`[]` for none), and `topologySpread.enabled: false` drops the defaults (per-service overrides still apply). The Axon Server StatefulSet and the diomac CronJob don't get them. Axon Server instead has a *preferred* pod anti-affinity against every other tenant's Axon Server (any namespace, matched on the fixed pod label `planufacture.tech/component: axonserver`, not `app.kubernetes.io/name`, which follows `nameOverride`) on `kubernetes.io/hostname`, weight `axonserver.spreadAcrossNodesWeight` (default 100, 0 drops it, anything outside 0-100 fails the render), so a node failure or drain doesn't stop several tenants together. It can't be required: each Axon Server is pinned to its EBS volume's zone, and a zone can have fewer nodes than Axon Servers. Adding it changes the pod template, so each tenant's next deploy restarts its Axon Server (about a minute down).

A service is on unless it opts out: only an explicit `enabled: false` switches one off, and templates test this with the `planufacture.componentEnabled` helper rather than checking `.enabled` inline.

### Chat (AI assistant)
`microServices.chat` deploys planufacture-chat (port 9540, Service `planufacture-chat`), off by default. The gateway routes `/chat/**` to it; it has no ingress of its own.
- **Requires mcp:** it answers from mcp's read-only tools, called with the user's own token, so the render fails if `chat` is enabled and `mcp` isn't (`MCP_SERVER_URL` is built from mcp's Service name and port). It also fails while `microServices.chat.image.tag` is unset; `update-helm-chart.yaml` sets it on each release (`service: chat`).
- **`CHAT_ALLOWED_CLIENTS`** comes from `keycloak.existingSecret` / `gateway-client-id`, the same value as the gateway's `GATEWAY_OAUTH2_CLIENT`. It's a security control: the chat forwards tokens to mcp, so it accepts only tokens whose `azp` is the tenant's gateway client. Don't hard-code it or add other clients.
- **Anthropic key (`ANTHROPIC_API_KEY`):** always from a pre-provisioned Secret in the release namespace: `chat.anthropic.existingSecret` / `existingSecretKey`, default `anthropic-credentials` / `anthropic-api-key`. The chart never creates it, and a plain `chat.anthropic.apiKey` fails the render. Restart the chat after rotating the key: it's read only at container start. The render checks live in `planufacture.validateChat`.
- **Record links:** while `uiConnector` is enabled, the chart sets `CHAT_RECORD_LINKS_ENABLED=true` and `CHAT_RECORD_LINKS_INDEX_URL=http://<ui-connector Service>:<port>/connector/llms.txt`. With these set, answers link the records they name (SKUs, orders, trace numbers, resources) to their `/connector/...` pages. The URL points at the in-cluster Service because the gateway's copy needs a login. Without the ui-connector, the links would 404, so neither variable is rendered. Either can be overridden through the chat's `env`, which replaces the chart's value. Needs chat ≥ 0.0.5. Once it has read the page list, the chat logs `Record links: N page lines from <url>`.
- **Other env:** `SPRING_PROFILES_INCLUDE=anthropic` selects the model; `CHAT_REDIS_KEY_PREFIX=<namespace>:` keeps its Redis keys (conversation memory, rate limits, daily cost totals) inside the shared Redis ACL.
- **MongoDB:** database `chat`, URI from `mongodb-credentials` / `chat-connection-string`. terraform's mongodb-incluster module adds that key once `chat` is in `mongodb_services`; enabling `chat` before then fails the pod on the missing key. Archiving is best effort, so the chat stays up if MongoDB is down. `CHAT_ARCHIVE_ENABLED` / `CHAT_ARCHIVE_RETENTION` can be overridden per environment via `env`.
- **Access:** users need the Keycloak realm role `agent` (the chat's default `CHAT_REQUIRED_ROLE`).

### UI connector
`microServices.uiConnector` deploys planufacture/ui-connector (Next.js, port 3000, Service `planufacture-ui-connector`), which stands in for the Diomac connector for customers who don't run Diomac. Off by default.
- **Enabling:** turn it on per environment in that environment's values, together with the gateway's `/connector` route on that environment's config branch. Without the route, `/connector` falls through to ui's catch-all.
- **No ingress of its own:** the gateway routes `/connector` and `/connector/**` to it and does the login, so the pod has no Keycloak client or secrets.
- **Probes** use `/connector/api/health`, not `/`: the app is served under basePath `/connector`, so `/` is a 404. The health route needs no login.
- **Image tag:** `update-helm-chart.yaml` sets `image.tag` on each ui-connector release (service key `uiConnector`). The `0.0.1` placeholder exists because an empty tag falls back to the chart's `appVersion`, which is ui's version, and no ui-connector image has that tag. Unlike ui, its releases don't touch `appVersion`.
- **Memory** is unmeasured (ui peaks ~64Mi); lower it once there are metrics.
- **File ownership:** the image's files belong to UID 1001 (`nextjs`), but the chart runs as 65532. The app files are world-readable, but `/app/.next` isn't writable. The app shouldn't need it (no image optimisation or server-side fetch cache). If the pod logs `EACCES` on `.next/cache`, mount an `emptyDir` at `/app/.next/cache` via the entry's `volumes` / `volumeMounts`.

### Ingress → HTTPRoute (public Envoy Gateway)
ingress-nginx is end-of-life, and tenant hosts are moving to the cluster's public Envoy Gateway (`envoy-gateway-system/public`, in the terraform repo's `modules/eks-addons`; #1070). `httpRoute.enabled: true` with `httpRoute.hosts` (a list of hostnames) renders `templates/httproute.yaml`: one HTTPRoute per host, attached to the Gateway listener named after the host (`sectionName`), sending `/` and everything under it to `httpRoute.backend` (default the gateway microservice, `gateway:9501`).
- **Independent of `ingress` on purpose**, so deleting the Ingress's values once it's off can't take the routes with them. It doesn't read `ingress.hosts`; an empty `hosts` (or ingress-style `- host:` entries) fails the render.
- **No Certificate or timeouts in the chart.** The Gateway holds each host's certificate (DNS-01, terraform), and its traffic policies set the timeouts (1h idle, no total limit, for the GraphQL subscription websockets). A route `timeouts` would override them. There's no body-size limit, unlike the Ingress's 10m.
- **Only the host's own namespace can attach.** Each listener admits routes only from its environment's namespace, so a route for another environment's host is rejected (its status shows `NotAllowedByListeners`).
- **Turning it on moves no traffic for hosts at Squarespace**: they move when terraform points the host's edge record at the Gateway's NLB. Keep the Ingress on until the host has moved and settled, then set `ingress.enabled: false`. **A UA host (`*.ua.planufacture.tech`) is different**: ExternalDNS owns its record, and while the Ingress and the route both claim the name it keeps the record on its current owner, the Ingress. So a UA host moves when `ingress.enabled: false` is deployed (within ExternalDNS's 1-minute interval plus the 300s TTL); test it through the NLB with `curl --resolve` first.

### Context Merging
Templates use a context-merging pattern to pass the current microservice key into shared helpers:
```
{{- $context := merge (dict "key" "service-name") $ }}
{{- include "planufacture.fullname" $context }}
```
This allows `_helpers.tpl` functions to append the service key as a suffix for unique resource naming.

### Helm Hooks
- **test**: Connection test to the UI service

### MongoDB (external)
The chart does not run MongoDB (the in-chart StatefulSet and its `mongo.*` values were removed; no environment used them). Each microservice with `.mongo` must provide `.mongo.existingSecret` and `.mongo.existingSecretKey` pointing to a Secret holding the connection URI, normally `mongodb-credentials`, written by terraform's mongodb-incluster module. The render fails with a clear error if `existingSecret` or `existingSecretKey` is missing, and if a values file still sets `mongo.enabled: true`.

### AxonServer
Event sourcing server with separate PVCs for data, events, and logs. Controlled by `axonserver.enabled`. **Note**: StatefulSet `volumeClaimTemplates` are immutable — storage sizes cannot be changed via `helm upgrade`. Resize existing PVCs with `kubectl patch pvc` instead.

Volume StorageClasses come from `axonserver.storage.className.events|logs|data` (default `gp3-xfs-backup` for events and data, cluster default for logs; empty renders no `storageClassName`). Because the templates are immutable, `stateful-set-axonserver.yaml` `lookup`s the release's existing Axon StatefulSet and, if there is one, keeps each volume's class exactly as it is: every release created before this has none, so their upgrades render unchanged. Only a new StatefulSet takes the values. `lookup` is empty under `helm template` and client-side dry runs, so check an existing release with `helm template <release> charts/planufacture -n <ns> --dry-run=server`. To move an existing environment onto the new template: `kubectl delete sts <release>-planufacture-axonserver --cascade=orphan -n <ns>`, then `helm upgrade` recreates it with the configured classes while the pod and PVCs stay; the existing PVCs keep their class (`gp3`), only PVCs created afterwards get the new one.

### CronJobs
- **Diomac Connector**: Schedule and timezone are configurable via `microServices.diomacConnector.schedule` and `.timeZone`. Diomac is a per-customer integration: set `microServices.diomacConnector.enabled: false` for tenants that don't use it and the CronJob, the `-diomac` Secret (so `diomac.key` is no longer required) and domain's `ADMIN_DIOMAC_API_KEY` are all omitted. Defaults to `true`.
- **Diomac schedule staggering**: every tenant shares the same schedule, so a `*/N` minute field is rewritten to `<offset>-59/N`, with the offset taken from a hash of the release namespace (stable across upgrades). This stops all tenants hitting mongo in the same minute. Pin a tenant's slot with `diomacConnector.scheduleOffset`, or turn rewriting off with `staggerSchedule: false`. `startJitterSeconds` (default 0) adds a `start-jitter` init container that sleeps a random 0..N-1 seconds, to spread tenants that land in the same slot.

### Monitoring
ServiceMonitor resources (Prometheus Operator CRD) are created per microservice while `metrics.enabled: true` (the default) and the cluster has the ServiceMonitor CRD. Each service opts in via `metrics.enabled: true` in its values block. Default scrape path is `/actuator/prometheus` at 30s intervals. Extra labels for Prometheus discovery can be set via `metrics.serviceMonitor.labels`. The actuator endpoints sit behind the services' JWT security, so scrapes authenticate with OAuth2 client credentials (`metrics.serviceMonitor.oauth2`): the per-environment `metrics` Keycloak client, whose id and secret terraform's keycloak-tenants module writes into `keycloak.existingSecret`.

### Environment-Specific Values
- `values/` directory is gitignored — environment values are local only
- Production values are stored as a GitHub secret (`HELM_VALUES`)
- 5 GitHub environments: dearboy, demo, dev, github-pages, staging

## CI/CD Workflows

- **`lint-test.yaml`**: Runs `ct lint --check-version-increment=false` on PRs (version bumping is handled at release time)
- **`release.yaml`**: Auto-bumps chart patch version, then packages and releases chart on pushes to `main` using chart-releaser
- **`update-helm-chart.yaml`**: Triggered by `repository_dispatch` from other repos when a microservice publishes a new version. Uses `yq` to update the image tag in `values.yaml` and updates `appVersion` when the UI service is released. Creates a PR.
- **`deploy-eks.yaml`**: Deploys to AWS EKS via `helm upgrade --install`

## Versioning

Chart version (`0.1.x`) auto-increments its patch number at release time in `release.yaml`. Individual microservice image tags are in `values.yaml` under `microServices.<name>.image.tag`. The `appVersion` in Chart.yaml tracks the UI version and is auto-updated when the UI service is released.

## Conventions

- All first-party container images are in `ghcr.io/planufacture/`
- Third-party images must use the ECR pull-through cache: `503561419401.dkr.ecr.eu-west-1.amazonaws.com/docker-hub/` (e.g. `docker.io/bitnami/redis` becomes `503561419401.dkr.ecr.eu-west-1.amazonaws.com/docker-hub/bitnami/redis`)
- Security context: non-root user (UID 65532) with `capabilities.drop: [ALL]` and `allowPrivilegeEscalation: false` on all containers
- Image pull secret: `planufacture-credentials`
- Spring Cloud Config: services use `SPRING_PROFILES_ACTIVE` and `SPRING_CLOUD_CONFIG_LABEL` for profile-based configuration
- RabbitMQ virtual host and user are set to the release namespace
- Template file naming: `config-map-*.yaml`, `secret-*.yaml`, `stateful-set-*.yaml`, `cronjob-*.yaml`, `job-*.yaml`
