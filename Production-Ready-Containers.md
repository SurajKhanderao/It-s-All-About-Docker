# Production-Ready Containers: Security, Optimization, Logging, Metrics & Runtime Best Practices

> A beginner-friendly guide to understanding how containers should be
> built, secured, configured, monitored, and operated in production. It
> combines the concepts discussed in our Docker learning sessions with
> practical examples and interview questions.

------------------------------------------------------------------------

## 1. What is the responsibility of a container?

A container provides an isolated environment in which an application and
its required runtime dependencies can run.

For example, a Node.js container may contain:

-   Application code.
-   Node.js runtime.
-   Required production npm packages.
-   Required configuration supplied at runtime.
-   The minimum files and permissions needed by the application.

The container's main responsibility is to run the application. It should
not become a general-purpose server containing unnecessary tools,
services, packages, or privileges.

### The production principle

**Give the application only what it needs to run, and nothing more.**

This is an application of the **principle of least privilege**.

A production container should ideally:

1.  Use a trusted and minimal image.
2.  Contain only required dependencies.
3.  Run as a non-root user.
4.  Avoid storing secrets inside the image.
5.  Have a read-only root filesystem where practical.
6.  Have only the Linux capabilities it needs.
7.  Have restricted network access where appropriate.
8.  Have CPU and memory limits.
9.  Send logs to stdout/stderr.
10. Expose application metrics for monitoring.
11. Store persistent data outside the container's writable layer.
12. Have health checks and graceful shutdown handling.

A container is not automatically secure just because it is isolated.
Security comes from image design, runtime configuration, host/kernel
security, network controls, and operational practices working together.

------------------------------------------------------------------------

## 2. Understand the container architecture

A useful way to think about production container architecture is to
separate application responsibilities from platform responsibilities.

``` text
                  Users / Other Services
                           |
                           v
                    Load Balancer
                           |
                           v
       +----------------------------------------+
       |             Application Pod            |
       |                                        |
       |  +----------------------------------+  |
       |  |        Application Container    |  |
       |  |                                  |  |
       |  |  Application code                |  |
       |  |  Required runtime                |  |
       |  |  Required dependencies            |  |
       |  |  Non-root user                    |  |
       |  |  Restricted filesystem            |  |
       |  +----------------------------------+  |
       +----------------------------------------+
             |             |              |
          Logs          Metrics       Application data
             |             |              |
             v             v              v
        Fluent Bit     Prometheus     Database / Storage
             |             |
             v             v
        CloudWatch      Grafana
```

The application still **generates** logs and metrics. External systems
collect, store, query, and visualize them.

Do not interpret "outside the container" as "the application never
writes anything." Applications may need temporary files, caches,
uploads, or other writable paths. The goal is to provide only the
required writable locations.

------------------------------------------------------------------------

## 3. Build a secure and minimal Docker image

Image hardening means reducing unnecessary components and insecure
defaults in the image.

### 3.1 Use trusted base images

Choose base images from trusted publishers and official sources.

Examples include official language images and vendor-maintained images.
Prefer a minimal variant when it is compatible with the application.

Examples:

``` dockerfile
FROM node:22-bookworm-slim
```

A smaller image can reduce:

-   Image storage consumption.
-   Registry storage costs.
-   Image push and pull transfer time.
-   Time needed to distribute images to nodes.

A minimal image with fewer unnecessary packages can also reduce the
attack surface.

**Important:** A smaller image does not automatically mean a secure
image. A small image can still contain vulnerable packages or insecure
application code.

### 3.2 Avoid unnecessary packages and tools

Do not install tools in a production image unless the application
actually needs them.

Avoid including unnecessary items such as:

-   Compilers and build tools.
-   Package managers that are not needed at runtime.
-   Debugging utilities.
-   Text editors.
-   Download utilities.
-   Development dependencies.
-   Unused libraries and services.

For example, an application may need Node.js and production
dependencies, but it usually does not need Git, Vim, curl, or a compiler
after the application has been built.

The fewer unnecessary components an image contains, the fewer components
need patching and the smaller the potential attack surface.

### 3.3 Use multi-stage builds

Multi-stage builds separate the build environment from the runtime
environment.

The build stage may need compilers, development dependencies, and build
tools. The final stage should contain only what is needed to run the
application.

Example:

``` dockerfile
# Build stage
FROM node:22-bookworm-slim AS builder

WORKDIR /app
COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

# Runtime stage
FROM node:22-bookworm-slim AS runtime

WORKDIR /app
ENV NODE_ENV=production

COPY package*.json ./
RUN npm ci --omit=dev && npm cache clean --force

COPY --from=builder /app/dist ./dist

USER node

EXPOSE 3000
CMD ["node", "dist/server.js"]
```

This is an illustrative example. The exact files and build commands
depend on the application. Some projects need runtime assets or
generated files copied from the build stage as well.

Benefits:

-   Build tools are not copied into the final image.
-   The final image can be smaller.
-   Image transfer and deployment can be faster.
-   Unnecessary runtime components are removed.

### 3.4 Optimize Dockerfile layers and build cache

Docker builds images using layers. Instructions such as `RUN`, `COPY`,
and `ADD` generally create filesystem layers.

Arrange instructions so that frequently changing application code does
not unnecessarily invalidate dependency-installation layers.

For example:

``` dockerfile
FROM node:22-bookworm-slim

WORKDIR /app

# Copy dependency manifests first
COPY package*.json ./

# Install dependencies
RUN npm ci --omit=dev

# Copy application code afterwards
COPY . .

USER node

CMD ["node", "server.js"]
```

If application source code changes but `package.json` and the lock file
do not, Docker may be able to reuse the dependency-installation layer
from cache.

Good layer ordering can reduce build time. Multi-stage builds and
removing unnecessary files can reduce final image size.

### 3.5 Use `.dockerignore`

A `.dockerignore` file prevents unnecessary files from being sent to the
Docker build context.

Example:

``` dockerignore
.git
node_modules
.env
.env.*
*.log
coverage
tmp
Dockerfile.dev
README.md
```

Adjust the list to your project. Do not exclude files required by the
build.

Why it matters:

-   Reduces build-context size.
-   Avoids copying local development files into images.
-   Helps prevent accidental inclusion of secrets.
-   Can improve build performance.

`.dockerignore` is not a replacement for secret management. Secrets
should never be included in the build context in the first place.

### 3.6 Pin image versions

Avoid relying on a moving `latest` tag in production.

Prefer an intentional version tag, and consider pinning the image by
digest for reproducibility.

Example:

``` dockerfile
FROM node:22-bookworm-slim
```

A digest-pinned reference has this form:

``` dockerfile
FROM node:22-bookworm-slim@sha256:<verified-digest>
```

A digest identifies a specific image content. Update it through a
controlled process when adopting a newer image.

### 3.7 Keep packages and dependencies updated

Use maintained base images and supported runtime versions. Regularly
update application dependencies and operating-system packages, test the
changes, scan the resulting image, and rebuild.

Do not assume that a base image remains secure forever. Vulnerabilities
can be discovered after an image has been published.

------------------------------------------------------------------------

## 4. Secure Dockerfile practices

A Dockerfile defines how an image is built. Developers usually write the
application-specific Dockerfile, while DevOps engineers commonly review,
standardize, optimize, scan, and integrate it into CI/CD. In practice,
this is a shared responsibility.

### 4.1 Run the application as a non-root user

By default, many Docker images run processes as root unless a `USER`
instruction changes that.

Running as root increases the potential impact if the application is
compromised.

Use a non-root user for the application process.

Some official images already provide a non-root user. For example, the
official Node image commonly provides a `node` user.

``` dockerfile
FROM node:22-bookworm-slim

WORKDIR /app

COPY --chown=node:node package*.json ./
RUN npm ci --omit=dev

COPY --chown=node:node . .

USER node

CMD ["node", "server.js"]
```

For a base image that does not provide an appropriate user, create one.
The following is a Debian-based example:

``` dockerfile
RUN groupadd --system appgroup \
    && useradd --system --gid appgroup \
       --create-home --shell /usr/sbin/nologin appuser

WORKDIR /app
COPY --chown=appuser:appgroup . .
USER appuser
```

The exact commands differ between Debian, Alpine, distroless, and other
base images.

### 4.2 Understand `USER` and `COPY --chown`

These instructions do different jobs:

-   `USER appuser` sets the user for subsequent Dockerfile instructions
    and the default runtime process.
-   `COPY --chown=appuser:appgroup ...` sets ownership of copied files.

A non-root process must be able to read the files it needs. If the
application needs to write to a directory, that directory must have
appropriate ownership and permissions or be mounted as writable storage.

### 4.3 Do we need sudo to install packages?

Usually, no.

Dockerfile instructions run as root by default until a `USER`
instruction changes the active user.

A common build pattern is:

1.  Start from the base image.
2.  Install required operating-system packages while running as root.
3.  Create or select the application user.
4.  Set ownership of application files and required directories.
5.  Switch to the non-root user.
6.  Run the application as that user.

Example:

``` dockerfile
FROM debian:bookworm-slim

# Build-time package installation as root
RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates \
    && rm -rf /var/lib/apt/lists/*

RUN groupadd --system appgroup \
    && useradd --system --gid appgroup appuser

WORKDIR /app
COPY --chown=appuser:appgroup . .

USER appuser
CMD ["./application"]
```

If `USER appuser` has already been set and a later build command needs
administrative privileges, the Dockerfile can explicitly switch back to
root and then switch back to the application user. Prefer arranging the
Dockerfile so this is not necessary.

Do not give the production application user sudo access just to install
packages. Installing packages should normally happen while building a
new image, not after the container starts.

**Remember:** Build with the permissions required to construct the
image; run with only the permissions required by the application.

### 4.4 Do not hardcode secrets

Never put passwords, API keys, database credentials, private keys, or
tokens directly into:

-   Dockerfiles.
-   Source code.
-   Image layers.
-   Build arguments used as a substitute for secret storage.
-   Public repositories.

Why? Image layers and build metadata may be inspected. Removing a secret
in a later layer does not guarantee that it is absent from earlier
layers.

Provide secrets at runtime through an appropriate secret-management
mechanism, such as:

-   Kubernetes Secrets, with suitable encryption and access controls.
-   External Secrets Operator connected to AWS Secrets Manager.
-   A cloud secret manager or an approved secrets platform.

For build-time secrets, use a supported BuildKit secret mount rather
than embedding the secret in an image layer.

Example pattern:

``` dockerfile
# syntax=docker/dockerfile:1
FROM some-builder-image AS builder
WORKDIR /app

RUN --mount=type=secret,id=npmrc,target=/root/.npmrc \
    npm ci
```

The secret must be supplied securely by the build process. Do not print
it in build logs.

### 4.5 Use the correct dependency set

Separate build-time and runtime dependencies.

-   Build dependencies are needed to compile or package the application.
-   Runtime dependencies are needed after the application starts.

Install only production dependencies in the final image when the
framework supports that separation.

------------------------------------------------------------------------

## 5. Image vulnerability scanning and image hardening

These are related, but they are not the same thing.

### Image hardening

Hardening means proactively reducing risk by:

-   Using trusted base images.
-   Removing unnecessary packages.
-   Keeping dependencies updated.
-   Running as non-root.
-   Avoiding embedded secrets.
-   Using minimal runtime images.
-   Applying secure defaults.

### Image vulnerability scanning

Scanning checks an image and its components for known security
vulnerabilities and other issues.

Tools include:

-   Trivy.
-   Grype.
-   Docker Scout.
-   Snyk.

A scanner may identify vulnerable operating-system packages, language
dependencies, or other known issues.

A typical CI/CD flow:

``` text
Developer commits code
        |
        v
Build Docker image
        |
        v
Scan image and dependencies
        |
        v
Evaluate findings against policy
        |
        +---- Policy fails ---> Stop pipeline / remediate
        |
        v
Push approved image to registry
        |
        v
Deploy to environment
```

A scan does not automatically fix vulnerabilities. Teams must review
findings, update affected packages or base images, rebuild, and scan
again.

Scanning also has limitations: it cannot prove that an image is
completely secure, and it may not identify every application-level or
runtime risk.

Only claim that you used a specific scanner in a project if you actually
used it in that workflow.

### Additional supply-chain practices

For mature production environments, consider:

-   Generating a Software Bill of Materials (SBOM).
-   Signing images and verifying signatures before deployment.
-   Using trusted registries and access controls.
-   Restricting who can push production images.
-   Promoting the same immutable image between environments instead of
    rebuilding different images for each environment.
-   Recording image provenance and build details.

------------------------------------------------------------------------

## 6. Container filesystem security

### 6.1 What is a read-only root filesystem?

A container has a filesystem view that includes its image files and a
writable container layer by default.

A read-only root filesystem prevents the application from modifying the
container's root filesystem at runtime.

Docker example:

``` bash
docker run -d \
  --name myapp \
  --read-only \
  --tmpfs /tmp \
  -p 3000:3000 \
  myapp:latest
```

Kubernetes example:

``` yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 10001
  readOnlyRootFilesystem: true
```

Why use it?

If an attacker compromises the application, preventing arbitrary writes
to the root filesystem can make it harder to modify application files,
add tools, or persist changes inside the container's writable layer.

It is a defence-in-depth control, not a complete security solution.

### 6.2 Can the application still write files?

Yes, but only to paths that are deliberately made writable.

For example, an application may need to write to:

-   `/tmp` for temporary files.
-   `/app/logs` if it is designed to write file logs.
-   A cache directory.
-   An upload directory.

With a read-only root filesystem, mount a separate writable volume at
the required path.

Kubernetes example:

``` yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-pod
spec:
  containers:
    - name: app
      image: myapp:1.0
      securityContext:
        runAsNonRoot: true
        runAsUser: 10001
        readOnlyRootFilesystem: true
      volumeMounts:
        - name: tmp-volume
          mountPath: /tmp
        - name: app-logs
          mountPath: /app/logs
  volumes:
    - name: tmp-volume
      emptyDir: {}
    - name: app-logs
      emptyDir: {}
```

The root filesystem remains read-only, but the explicitly mounted paths
are writable.

An `emptyDir` is temporary storage associated with the Pod. Its data is
removed when the Pod is removed from the node. Use persistent storage
when data must survive Pod replacement.

Ensure the mounted directory is writable by the application UID.
Depending on the storage driver and permissions, you may need to
configure ownership, `fsGroup`, or the volume's permissions.

### 6.3 Can we make one specific mounted path read-only?

Yes. Kubernetes volume mounts support `readOnly: true`.

``` yaml
volumeMounts:
  - name: config-volume
    mountPath: /app/config
    readOnly: true
```

This makes that mounted path read-only from the container.

### 6.4 Is `chmod 444` the same as a read-only filesystem?

No.

`chmod` changes normal Unix file permissions. For example:

``` bash
chmod 444 config.yaml
```

This removes ordinary write permission from the file's owner, group, and
others.

However, a privileged process or a process with suitable capabilities
may still be able to bypass normal file permissions. A read-only
filesystem or read-only mount is a stronger filesystem-level
restriction.

Use filesystem and mount controls as the main container-hardening
boundary, and use Unix ownership and permissions as an additional layer.

### 6.5 Read-only filesystem does not mean no writable storage

The correct production approach is:

-   Keep application code and system files read-only.
-   Provide writable temporary paths only when required.
-   Use external databases or persistent volumes for data that must
    survive.
-   Avoid relying on the container's writable layer for important data.

------------------------------------------------------------------------

## 7. Logging in containers

### 7.1 Where should application logs go?

A common container best practice is:

**The application writes logs to stdout and stderr instead of managing
log files inside the container.**

For example, a Node.js application can write:

``` javascript
console.log("Application started");
console.error("Database connection failed");
```

-   `stdout` is commonly used for normal application output.
-   `stderr` is commonly used for errors and diagnostic output.

The application generates the log messages. The container runtime
captures the output.

### 7.2 How are logs collected outside the container?

In Kubernetes, the general flow is:

``` text
Application
    |
    | writes to stdout / stderr
    v
Container runtime (for example, containerd)
    |
    | writes container log data on the node
    v
Kubelet / Kubernetes logging interface
    |
    +----------------------+
    |                      |
    v                      v
kubectl logs          Log collector
                           |
                           v
                    CloudWatch / Loki /
                    Elasticsearch, etc.
```

In an EKS cluster, containerd is commonly the container runtime.

A log collector such as Fluent Bit can run on nodes, collect container
logs, enrich them with Kubernetes metadata, and forward them to a
centralized logging system such as CloudWatch.

### 7.3 Does centralized logging make `kubectl logs` useless?

No. They solve different problems.

`kubectl logs` is useful for direct troubleshooting of a particular
Pod/container. A log collector provides centralized collection, search,
retention, and analysis.

Useful commands:

``` bash
# Read logs from a Pod
kubectl logs my-pod

# Follow logs continuously
kubectl logs -f my-pod

# Read logs from a specific container in a multi-container Pod
kubectl logs my-pod -c app

# Read logs from the previous container instance after a restart
kubectl logs my-pod --previous

# Read logs in a specific namespace
kubectl logs my-pod -n production
```

### 7.4 Are logs stored permanently by Kubernetes?

Not necessarily.

Container logs are normally stored on the node and are subject to
runtime and node log rotation/retention. If a Pod or node disappears,
local logs may no longer be available.

For long-term retention, forward logs to centralized storage.

`kubectl logs` depends on the container runtime and kubelet's log
handling. It does not depend on Fluent Bit. Fluent Bit is a separate
collection and forwarding component.

### 7.5 What if the application only supports file logging?

Prefer configuring it to log to stdout/stderr if possible.

If file logging is required, mount a writable volume at the
application's log directory. A writable `emptyDir` is temporary; use a
suitable persistent or external logging solution if the files must
survive Pod replacement.

Avoid writing logs into the image's read-only root filesystem.

------------------------------------------------------------------------

## 8. Application metrics and monitoring

Logs and metrics are different.

  ------------------------------------------------------------------------
  Logs                                Metrics
  ----------------------------------- ------------------------------------
  Describe individual events          Represent measurements over time

  Useful for understanding what       Useful for understanding system
  happened                            behaviour and trends

  Example:                            Example:
  `Database connection failed`        `database_connections_active = 20`

  Often unstructured or               Usually numeric time-series data
  semi-structured text/JSON           
  ------------------------------------------------------------------------

### 8.1 How does an application expose metrics?

An instrumented application can expose metrics through an HTTP endpoint,
commonly `/metrics`.

Example metric names:

``` text
http_requests_total 1500
http_request_duration_seconds 0.25
active_connections 20
```

These are illustrative examples. Real applications should use an
appropriate metrics library and metric types, labels, units, and naming
conventions.

### 8.2 How does Prometheus collect metrics?

Prometheus generally uses a pull model: it periodically scrapes metrics
endpoints exposed by applications and exporters.

``` text
Application
   |
   | exposes /metrics
   v
Prometheus
   |
   | stores time-series data
   v
Grafana
   |
   v
Dashboards and visualizations
```

The application does not normally need to write metrics to a file. It
exposes the metrics endpoint; Prometheus scrapes and stores the
measurements.

Prometheus itself needs persistent storage if its time-series data must
survive Pod replacement.

### 8.3 Logs versus metrics versus traces

These three observability signals answer different questions:

-   **Logs:** What happened?
-   **Metrics:** How much, how often, or how long?
-   **Traces:** Where did a request spend time as it travelled across
    services?

For example, if a user request is slow:

-   Metrics may show that API latency has increased.
-   Traces may show that the database call is slow.
-   Logs may show a database timeout or application error.

### 8.4 What should we monitor?

At a minimum, consider:

-   Request count and request rate.
-   Request latency.
-   Error rate and HTTP status codes.
-   Active connections.
-   CPU and memory consumption.
-   Queue depth, where applicable.
-   Dependency/database health.
-   Application-specific business metrics where appropriate.

Avoid creating unbounded metric labels such as user IDs or request IDs.
High-cardinality metrics can cause excessive memory and storage usage.

------------------------------------------------------------------------

## 9. Container resource limits

A container should not be able to consume unlimited host resources.

Set appropriate CPU and memory requests/limits in Kubernetes.

Example:

``` yaml
resources:
  requests:
    cpu: "100m"
    memory: "128Mi"
  limits:
    cpu: "500m"
    memory: "512Mi"
```

Meaning:

-   A request is the amount Kubernetes uses for scheduling and resource
    planning.
-   A CPU limit restricts the CPU time available to the container.
-   A memory limit sets the memory ceiling; exceeding it can cause the
    container to be terminated with an OOM-related result.

Choose values based on load testing and real application behaviour.
Limits that are too low can cause throttling, restarts, or performance
problems.

Also monitor the node itself. Container limits do not replace node
capacity planning.

------------------------------------------------------------------------

## 10. Linux privileges and runtime security

### 10.1 Drop unnecessary Linux capabilities

Linux capabilities split traditional root privileges into smaller units.

A container may not need most capabilities. Drop those that are
unnecessary and add back only those that the application genuinely
requires.

Kubernetes example:

``` yaml
securityContext:
  capabilities:
    drop:
      - ALL
```

Do not blindly add capabilities. Understand the application's
requirements first.

### 10.2 Disable privilege escalation

Kubernetes example:

``` yaml
securityContext:
  allowPrivilegeEscalation: false
```

This prevents a process from gaining more privileges through mechanisms
such as setuid/setgid execution.

### 10.3 Use seccomp and AppArmor

These controls add restrictions to what processes can do.

-   **seccomp** filters system calls that a process can make to the
    Linux kernel.
-   **AppArmor** applies mandatory access-control profiles to restrict
    program behaviour, such as filesystem and capability access.

They complement non-root execution and capability restrictions. Use
tested profiles that are compatible with the application.

### 10.4 Avoid privileged containers

A privileged container receives significantly expanded access to host
resources and devices. Avoid `privileged: true` unless there is a
well-understood, exceptional requirement.

A normal application container should not need privileged mode.

### 10.5 Rootless containers

Rootless Docker runs the Docker daemon and containers without requiring
a root daemon, using user namespaces and other mechanisms.

This can reduce risks associated with a rootful container runtime. It is
an additional security approach, not a replacement for application-level
hardening and runtime restrictions.

------------------------------------------------------------------------

## 11. Networking and communication between containers/services

### 11.1 Does running as a non-root user stop network communication?

No.

This is an important distinction.

A non-root Linux user can make ordinary network connections. Running as
non-root does not automatically prevent an application from
communicating with:

-   Other microservices.
-   A database.
-   External APIs.
-   Message brokers.

Linux user permissions and network connectivity are separate concepts.

For communication to work, the application needs:

1.  Network reachability.
2.  Correct service address and port.
3.  Firewall or network-policy permission.
4.  Valid application credentials or service identity.
5.  Correct protocol and TLS configuration where required.

### 11.2 How should microservices communicate securely?

Use the controls appropriate to the environment:

-   Expose only required ports.
-   Use service discovery and internal service addresses.
-   Apply Kubernetes NetworkPolicies where supported by the cluster
    network implementation.
-   Use TLS for sensitive traffic.
-   Use authentication and authorization between services.
-   Use database accounts with only the required database permissions.
-   Store credentials securely and inject them at runtime.

A NetworkPolicy controls which network connections are allowed. It does
not replace application authentication or database permissions.

### 11.3 Docker networking versus Kubernetes networking

Docker provides network modes and networks that connect containers.
Kubernetes provides Pod networking and Services, and can use
NetworkPolicies to restrict traffic.

Do not confuse a non-root user with a network firewall. They protect
different boundaries.

------------------------------------------------------------------------

## 12. Ports and application binding

A Dockerfile can document the port the application listens on:

``` dockerfile
EXPOSE 3000
```

`EXPOSE` is documentation/metadata. It does not publish the port to the
host by itself.

Docker example:

``` bash
docker run -p 3000:3000 myapp:latest
```

This maps host port 3000 to container port 3000.

In Kubernetes, a Service generally provides stable network access to
Pods. The application must listen on the correct interface and port. In
a typical containerized application, binding to `0.0.0.0` inside the
container is needed for traffic arriving through the container network;
binding only to `127.0.0.1` may make it reachable only from within that
same network namespace.

Expose only the ports the application actually needs.

------------------------------------------------------------------------

## 13. Persistent data and container lifecycle

A container is replaceable. It may stop, restart, be recreated, or move
to another node.

Do not store important persistent application data only in the
container's writable layer.

Use the right storage approach:

  Data type                   Typical approach
  --------------------------- ---------------------------------------------
  Temporary files             `/tmp`, tmpfs, or Kubernetes `emptyDir`
  Cache                       Temporary volume or dedicated cache service
  Database records            External database or managed database
  Persistent uploaded files   Object storage or persistent volume
  Application logs            stdout/stderr and centralized logging
  Metrics                     Metrics endpoint scraped by Prometheus

Choose storage based on durability, performance, access patterns, and
recovery requirements.

A volume mount can remain writable even when the container's root
filesystem is read-only. Conversely, a volume mount can be explicitly
mounted read-only.

------------------------------------------------------------------------

## 14. Health checks and graceful shutdown

### 14.1 Health checks

A health check helps determine whether an application is functioning.

In Kubernetes, the common probes are:

-   **Startup probe:** Gives a slow-starting application time to
    initialize before liveness/readiness checks take effect.
-   **Readiness probe:** Determines whether the Pod should receive
    traffic.
-   **Liveness probe:** Determines whether the container should be
    restarted because the application is unhealthy.

Example:

``` yaml
startupProbe:
  httpGet:
    path: /health/startup
    port: 3000
  failureThreshold: 30
  periodSeconds: 10

readinessProbe:
  httpGet:
    path: /health/ready
    port: 3000
  periodSeconds: 5

livenessProbe:
  httpGet:
    path: /health/live
    port: 3000
  periodSeconds: 10
```

Use endpoints with clear meanings. A readiness check may include
dependency availability if the application should not receive traffic
without that dependency. Avoid making liveness checks depend on fragile
external services in a way that causes unnecessary restart loops.

### 14.2 Graceful shutdown

When Kubernetes terminates a Pod, the application should stop accepting
new work and finish or safely cancel in-flight requests before exiting.

The application should handle termination signals, commonly `SIGTERM`,
and shut down cleanly within the configured termination grace period.

Use an appropriate process as PID 1 or an init process where needed so
signals and child processes are handled correctly.

For example, prefer exec-form commands:

``` dockerfile
CMD ["node", "server.js"]
```

rather than shell-form commands where signal handling may be less
straightforward.

------------------------------------------------------------------------

## 15. Docker controls versus Kubernetes controls

Keep image-build responsibilities separate from Kubernetes runtime
controls.

  -----------------------------------------------------------------------------------
  Concern                 Docker / image-build    Kubernetes runtime side
                          side                    
  ----------------------- ----------------------- -----------------------------------
  Base image              Choose trusted, minimal Deploy an approved image
                          base image              

  Dependencies            Include only required   Not normally installed into a
                          dependencies            running Pod

  Non-root                Dockerfile `USER`       `runAsNonRoot`, `runAsUser`

  Read-only filesystem    Docker `--read-only`    `readOnlyRootFilesystem: true`

  Writable paths          Volumes/tmpfs           `emptyDir`, PVC, other volumes

  Capabilities            Docker `--cap-drop` /   `securityContext.capabilities`
                          `--cap-add`             

  Privilege escalation    Runtime security        `allowPrivilegeEscalation: false`
                          options                 

  Seccomp                 Runtime security        `securityContext.seccompProfile`
                          profile                 

  Network restrictions    Docker networks and     NetworkPolicies, Services, cluster
                          host controls           networking

  CPU/memory              Docker resource flags   Pod requests and limits

  Pod Security Standards  Not a Dockerfile        Kubernetes admission/security
                          feature                 policy
  -----------------------------------------------------------------------------------

### Kubernetes Pod Security Standards

Kubernetes Pod Security Standards define security profiles:

-   **Privileged:** Broadly unrestricted; intended only for special
    cases.
-   **Baseline:** Prevents known privilege escalations while allowing
    common workloads.
-   **Restricted:** Enforces stronger hardening, including non-root and
    other restrictions.

These are Kubernetes controls, not Docker image-hardening features. Keep
the distinction clear when describing your work or answering interview
questions.

------------------------------------------------------------------------

## 16. Example: A hardened Kubernetes container configuration

This is an illustrative starting point, not a universal copy-paste
manifest. Confirm the UID, writable paths, ports, probes, and resource
values for the actual application.

``` yaml
apiVersion: v1
kind: Pod
metadata:
  name: secure-app
  labels:
    app: secure-app
spec:
  securityContext:
    seccompProfile:
      type: RuntimeDefault

  containers:
    - name: app
      image: example-registry/secure-app:1.0.0
      ports:
        - name: http
          containerPort: 3000

      securityContext:
        runAsNonRoot: true
        runAsUser: 10001
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop:
            - ALL

      resources:
        requests:
          cpu: "100m"
          memory: "128Mi"
        limits:
          cpu: "500m"
          memory: "512Mi"

      volumeMounts:
        - name: tmp
          mountPath: /tmp

      readinessProbe:
        httpGet:
          path: /health/ready
          port: 3000

      livenessProbe:
        httpGet:
          path: /health/live
          port: 3000

  volumes:
    - name: tmp
      emptyDir: {}
```

Important checks before using this:

-   The image must support UID `10001`, and required files must be
    readable by that user.
-   The application must not require write access to other paths. Add
    only the necessary writable mounts.
-   If the application needs a writable cache or upload directory, mount
    a suitable volume there.
-   The application must support the configured health endpoints.
-   NetworkPolicies and secret injection are configured separately.
-   Resource values must be tuned using testing and observed usage.

------------------------------------------------------------------------

## 17. Production container checklist

Use this checklist when reviewing a Dockerfile, image, or Kubernetes
workload.

### Image and build

-   [ ] Use a trusted, maintained base image.
-   [ ] Avoid `latest` for production releases.
-   [ ] Pin image digests where reproducibility requires it.
-   [ ] Remove unnecessary packages, tools, and dependencies.
-   [ ] Separate build and runtime dependencies.
-   [ ] Use multi-stage builds where appropriate.
-   [ ] Optimize Dockerfile layer ordering and caching.
-   [ ] Use `.dockerignore`.
-   [ ] Do not copy secrets into the build context or image.
-   [ ] Keep base images and dependencies updated.
-   [ ] Scan images and remediate findings.
-   [ ] Consider SBOM generation and image signing.

### Runtime security

-   [ ] Run as a non-root user.
-   [ ] Avoid privileged containers.
-   [ ] Drop unnecessary Linux capabilities.
-   [ ] Disable privilege escalation where possible.
-   [ ] Use seccomp and AppArmor profiles where supported.
-   [ ] Use a read-only root filesystem where practical.
-   [ ] Mount only necessary writable directories.
-   [ ] Restrict network access where appropriate.
-   [ ] Apply service authentication and authorization.

### Operations and observability

-   [ ] Send application logs to stdout/stderr where possible.
-   [ ] Forward logs to centralized storage.
-   [ ] Expose application metrics.
-   [ ] Configure dashboards and alerts.
-   [ ] Set CPU and memory requests/limits.
-   [ ] Configure startup, readiness, and liveness probes.
-   [ ] Handle termination signals and graceful shutdown.
-   [ ] Keep persistent data outside the container writable layer.
-   [ ] Review log retention, monitoring storage, and backup
    requirements.

------------------------------------------------------------------------

# 18. Interview questions and answers

Use these answers as a starting point. Explain the concept in your own
words and connect it to a project you have actually worked on.

### Q1. What is the main responsibility of a container?

A container provides an isolated environment to run an application with
its required runtime and dependencies. In production, we keep it minimal
and restrict its permissions and resources so it can do only what the
application needs.

### Q2. Why should we use a minimal base image?

A minimal image contains fewer unnecessary packages and tools. This
reduces image size, registry storage, push/pull transfer time, and the
number of components that need patching. It can also reduce the attack
surface.

### Q3. Does a smaller image always mean a more secure image?

No. A smaller image can still contain vulnerable packages or insecure
application code. We need trusted base images, updated dependencies,
secure configuration, and vulnerability scanning as well.

### Q4. What is a multi-stage Docker build?

It uses separate build and runtime stages. The build stage contains
tools needed to compile or package the application. The final stage
copies only the required runtime artifacts, reducing unnecessary
components in the production image.

### Q5. Why should containers run as non-root?

If an attacker compromises an application running as root, the potential
impact can be greater. Running as a non-root user reduces the privileges
available to the application. It does not remove every risk, so we
combine it with other controls.

### Q6. Does a non-root container need sudo to communicate with a database?

No. Linux user identity and network communication are separate. A
non-root process can make normal network connections if network
reachability, ports, policies, and application/database authentication
allow them.

### Q7. How do you install packages if the application runs as non-root?

Install required packages during image build while the Dockerfile is
running as root. Then create or select a non-root application user, set
file ownership, and switch to that user before the application runs. Do
not normally give the production application user sudo access.

### Q8. What is a read-only root filesystem?

It prevents the application from modifying the container's root
filesystem at runtime. This makes it harder for a compromised process to
alter application or system files. Required writable paths can be
provided using explicit volume mounts or temporary filesystems.

### Q9. If the root filesystem is read-only, where can the application write temporary files?

Mount a writable temporary volume, such as `/tmp` backed by tmpfs in
Docker or `emptyDir` in Kubernetes. If the application needs other
writable paths, mount volumes only at those paths and set correct
permissions.

### Q10. Is `chmod 444` equivalent to a read-only root filesystem?

No. `chmod 444` changes normal file permissions. A privileged process
may bypass ordinary permissions. A read-only filesystem or read-only
mount provides a stronger filesystem-level restriction.

### Q11. Where should application logs be written in a container?

Prefer stdout and stderr. The container runtime captures the output,
allowing tools such as `kubectl logs` and centralized log collectors to
access it without requiring the application to manage log files inside
its root filesystem.

### Q12. If logs are forwarded to CloudWatch, why do we still need `kubectl logs`?

They serve different purposes. `kubectl logs` is useful for immediate
Pod-level troubleshooting. A collector such as Fluent Bit forwards logs
to centralized storage for searching, retention, and analysis across
workloads and nodes.

### Q13. Does `kubectl logs` use Fluent Bit?

No. `kubectl logs` uses the Kubernetes API and kubelet's access to
container runtime logs on the node. Fluent Bit is a separate log
collector that can read node container logs and forward them to a
centralized destination.

### Q14. What happens to logs when a Pod is deleted?

Logs stored only on the node may no longer be available after Pod/node
cleanup or log rotation. Centralized logging is important when logs need
longer retention or must remain available after a Pod is removed.

### Q15. How are application metrics collected?

The application exposes metrics through an endpoint such as `/metrics`.
Prometheus periodically scrapes that endpoint and stores the
measurements as time-series data. Grafana can query Prometheus and
display dashboards.

### Q16. Does an application need to write metrics into a file?

Usually not. It exposes metrics through an endpoint. Prometheus collects
and stores them. Prometheus itself needs storage for its time-series
database.

### Q17. What is the difference between logs and metrics?

Logs describe events, such as a database connection failure. Metrics are
numerical measurements over time, such as request count, error rate, CPU
usage, or latency. Both are useful for troubleshooting and monitoring.

### Q18. Why do we set CPU and memory limits?

They help prevent one container from consuming excessive resources and
affecting other workloads on the node. Values should be based on
application behaviour and testing; overly restrictive limits can cause
throttling or out-of-memory termination.

### Q19. What are Linux capabilities?

Capabilities divide traditional root privileges into smaller
permissions. Instead of giving a container broad privileges, we can drop
unnecessary capabilities and add only those the application actually
needs.

### Q20. What does `allowPrivilegeEscalation: false` do?

It prevents a process from gaining additional privileges through
mechanisms such as setuid/setgid execution. It is one part of runtime
hardening.

### Q21. What are seccomp and AppArmor?

Seccomp filters system calls that a process can make to the kernel.
AppArmor restricts what a program can access or do through mandatory
access-control profiles. Both provide additional runtime protection.

### Q22. Does running as non-root block unwanted network access?

No. Non-root execution controls the process's user privileges, not
network reachability. Use network controls such as Kubernetes
NetworkPolicies, firewall rules, and service-mesh controls where
appropriate. Also use application authentication and authorization.

### Q23. What is the difference between Docker image security and Kubernetes Pod Security Standards?

Docker image security includes choosing trusted base images, minimizing
dependencies, avoiding secrets, and using a non-root image user.
Kubernetes Pod Security Standards are Kubernetes admission/security
policies that govern how Pods may run, including privileged settings and
security contexts.

### Q24. What is the difference between a readiness probe and a liveness probe?

Readiness determines whether a Pod should receive traffic. Liveness
determines whether the container should be restarted because the
application is unhealthy. A startup probe gives slow-starting
applications time to initialize.

### Q25. Why should we not store important data inside the container?

Containers are replaceable. A container can be removed and recreated,
and its writable layer is not suitable as the only copy of important
data. Use a database, object storage, or persistent volume according to
the data's requirements.

### Q26. What does `EXPOSE` do in a Dockerfile?

It documents the port the application is expected to listen on. It does
not publish the port to the host. Docker port publishing or Kubernetes
Services provide network access.

### Q27. Who is responsible for writing a Dockerfile: developer or DevOps engineer?

It is a shared responsibility. Developers understand the application's
runtime and dependencies and often create the initial Dockerfile. DevOps
engineers review and improve it, apply build and security practices,
integrate scanning into CI/CD, and configure deployment/runtime controls
with the platform team.

### Q28. How would you explain your production container security approach?

A good answer:

> I focus on building minimal and trusted images, removing unnecessary
> packages and dependencies, using multi-stage builds where appropriate,
> and scanning images for known vulnerabilities. I make sure the
> application runs as a non-root user, secrets are injected securely at
> runtime, and the root filesystem is read-only wherever the application
> supports it. At runtime, I restrict unnecessary capabilities and
> privilege escalation, define CPU and memory limits, and apply network
> restrictions. For observability, I prefer stdout/stderr for logs and
> expose application metrics for Prometheus to scrape. Persistent data
> is stored outside the container's writable layer.

Only describe practices you have actually implemented or can confidently
explain.

------------------------------------------------------------------------

## 19. Common misunderstandings to avoid

1.  **"A container is secure because it is isolated."**\
    Isolation helps, but a container can still be misconfigured or
    vulnerable.

2.  **"Non-root means the application cannot communicate over the
    network."**\
    Incorrect. Network access and Linux user privileges are separate.

3.  **"Read-only root filesystem means the application cannot write
    anywhere."**\
    Incorrect. Explicit writable mounts can still be used.

4.  **"`kubectl logs` is useless if we use centralized logging."**\
    Incorrect. It remains useful for direct Pod troubleshooting.

5.  **"Prometheus collects application log files."**\
    Incorrect. Prometheus collects metrics. A log collector handles
    logs.

6.  **"A vulnerability scanner makes an image secure."**\
    Incorrect. Scanning detects known issues; teams must assess and
    remediate findings.

7.  **"`EXPOSE` publishes a container port."**\
    Incorrect. It documents the port. Port publishing or Kubernetes
    Services provide access.

8.  **"All files should be writable so the application works."**\
    Incorrect. Keep the root filesystem read-only where practical and
    provide only required writable paths.

9.  **"All application data should live inside the container."**\
    Incorrect. Important persistent data belongs in appropriate external
    or persistent storage.

10. **"Docker and Kubernetes security settings are the same."**\
    Incorrect. Some concepts overlap, but Dockerfile/image controls and
    Kubernetes Pod/runtime controls must be distinguished.

------------------------------------------------------------------------

## 20. Final mental model

Remember these five areas:

  -----------------------------------------------------------------------
  Area                                Main question
  ----------------------------------- -----------------------------------
  Image security                      What did we put into the image?

  Runtime security                    What is the application allowed to
                                      do?

  Resource control                    How much CPU and memory can it use?

  Observability                       How do we know what is happening?

  Data and lifecycle                  Where does data live, and what
                                      happens when the container is
                                      replaced?
  -----------------------------------------------------------------------

A production-ready container is not simply an application packaged into
an image. It is an application packaged with only its required
dependencies, running with minimum privileges, restricted filesystem and
network access, controlled resource consumption, proper observability,
and a reliable data lifecycle.

**The most important principle: build small, run with least privilege,
expose only what is needed, observe everything important, and keep
persistent data outside the container's disposable layer.**
