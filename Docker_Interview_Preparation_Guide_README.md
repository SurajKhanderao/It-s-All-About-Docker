# Docker Interview Preparation Guide

### Level 1 to Level 4 \| Direct, Deep-Dive and Scenario-Based Questions

This guide is designed for a DevOps engineer preparing for practical
Docker interviews. The answers use simple language and focus on how to
structure an answer, not just memorise definitions.

## How to answer Docker questions in an interview

Use this simple pattern:

1.  **Define it:** Explain the concept in one or two sentences.
2.  **Explain why:** Say what problem it solves.
3.  **Explain how:** Mention the important mechanism or command.
4.  **Give an example:** Connect it to a real project or a command you
    have used.
5.  **Mention a trade-off:** For advanced questions, explain one
    limitation or production consideration.

For scenario questions, use this order: **check the symptom → collect
evidence → identify the likely cause → make a safe change → verify →
prevent recurrence.** Avoid saying that you would immediately restart or
delete resources before checking evidence.

------------------------------------------------------------------------

# 1. Direct Questions

## Level 1 -- Junior / Entry Level

### 1. What is Docker? How does it differ from virtual machines?

**How to think** - Start with the problem: applications need their
runtime, libraries and dependencies. - Explain that a container packages
the application and its dependencies. - Compare the isolation boundary
and resource overhead with a VM.

**Possible interview answer**

Docker is a platform used to build, package and run applications in
containers. A container includes the application and the dependencies it
needs, so it behaves consistently across supported environments.

A virtual machine runs a complete guest operating system on a
hypervisor. A container shares the host machine's kernel and uses
isolation features such as namespaces and cgroups. Containers are
generally lighter and start faster, while VMs provide a separate guest
OS kernel and a stronger isolation boundary.

**Example:** I can package a Java application with its required JRE in a
Docker image and run the same image in development, testing and
production.

### 2. Explain the core components of Docker.

**How to think** - Separate the command-line interface, daemon, images,
containers and registry. - Explain how a request travels from the CLI to
the daemon. - Mention that modern Docker commonly uses containerd and an
OCI runtime underneath.

**Possible interview answer**

The main components are:

-   **Docker Client:** The `docker` command-line tool used by a user or
    automation.
-   **Docker Daemon (`dockerd`):** The background service that manages
    images, containers, networks and volumes.
-   **Docker Engine API:** The interface through which the client
    communicates with the daemon.
-   **Docker Image:** A read-only template used to create containers.
-   **Docker Container:** A running or stopped instance created from an
    image.
-   **Docker Registry:** A service that stores and distributes images,
    such as Docker Hub or a private registry.

When I run `docker run`, the client sends a request to the daemon. The
daemon obtains the image if necessary, creates the container and starts
it.

### 3. What is a Docker image, and how is it different from a container?

**How to think** - Image = packaged, reusable template. - Container =
runtime instance created from that image. - Mention the writable
container layer.

**Possible interview answer**

A Docker image is an immutable, layered package containing the
application, runtime, libraries and configuration needed to start it. A
container is an instance of that image.

When a container starts, Docker adds a writable layer on top of the
image's read-only layers. Multiple containers can be created from the
same image, and they can have separate writable layers.

**Example:** One `nginx` image can be used to create several Nginx
containers.

### 4. What are Docker volumes? Why are they used?

**How to think** - Container writable data is not a good place for
important persistent data. - Volumes keep data outside the container's
lifecycle. - Explain named volumes versus bind mounts.

**Possible interview answer**

Docker volumes are used to persist data independently of a container. If
I remove and recreate a container, data stored in a named volume can
remain available.

A **named volume** is managed by Docker. A **bind mount** maps a
specific host path into a container. Volumes are commonly used for
database files and other data that must survive container replacement.

Useful commands:

``` bash
docker volume create app-data
docker run -d --name db -v app-data:/var/lib/mysql mysql:8
docker volume ls
docker volume inspect app-data
```

I would also plan backups; persistence alone does not provide backup or
disaster recovery.

### 5. What is the default logging driver in Docker?

**How to think** - State the common default. - Explain where logs can be
read. - Note that daemon configuration can change the default.

**Possible interview answer**

The default logging driver for Docker Engine is generally `json-file`,
unless the daemon has been configured with another default. It stores
container stdout and stderr output as JSON log records on the host.

I can view logs using:

``` bash
docker logs <container>
docker logs -f <container>
```

For production, I would configure log rotation or use a centralized
logging driver/platform so that local log files do not grow without
limit and logs can be searched centrally.

### 6. How do you check the list of running containers?

**How to think** - Give the command for running containers. -
Distinguish it from listing all containers.

**Possible interview answer**

I use:

``` bash
docker ps
```

To list both running and stopped containers:

``` bash
docker ps -a
```

For only container IDs:

``` bash
docker ps -q
```

### 7. What is a Dockerfile? What is its purpose?

**How to think** - It is a text file containing image build
instructions. - Explain repeatability and version control. - Mention
common instructions.

**Possible interview answer**

A Dockerfile is a text file that defines how to build a Docker image. It
allows us to keep image-building steps in source control and build the
image consistently through a local machine or CI/CD pipeline.

Common instructions include `FROM`, `WORKDIR`, `COPY`, `RUN`, `ENV`,
`EXPOSE`, `USER`, `ENTRYPOINT` and `CMD`.

Example:

``` dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
USER 10001
CMD ["python", "app.py"]
```

### 8. What are the main networking modes in Docker?

**How to think** - Name the common network drivers. - Explain the main
use case of each. - Do not confuse `EXPOSE` with publishing a port.

**Possible interview answer**

The common Docker network drivers are:

-   **Bridge:** The usual choice for containers communicating on one
    Docker host. User-defined bridge networks provide DNS-based
    container-name discovery.
-   **Host:** The container shares the host network namespace, so it
    does not get a separate container IP in the usual way.
-   **None:** Disables normal network connectivity for the container.
-   **Overlay:** Connects containers across Docker hosts, commonly in
    Swarm.
-   **Macvlan:** Gives a container a presence on the physical network
    with its own MAC address, when the network supports it.

For example, I would usually put application and database containers on
a user-defined bridge network.

### 9. What is the command to build a Docker image from a Dockerfile?

**How to think** - Give the basic build command. - Explain build context
and tag.

**Possible interview answer**

I use:

``` bash
docker build -t myapp:1.0 .
```

`-t` assigns the image name and tag. The final `.` is the build context,
which is the directory sent to the builder. I use a `.dockerignore` file
to exclude unnecessary files such as `.git`, local build output and
secrets from the context.

### 10. How do you stop all running containers with a single command?

**How to think** - Use `docker ps -q` to get running container IDs. -
Pipe them to `docker stop`. - Consider the case where no containers are
running.

**Possible interview answer**

A common command is:

``` bash
docker stop $(docker ps -q)
```

It gets IDs of running containers and passes them to `docker stop`. In a
script, I would handle an empty list safely:

``` bash
ids=$(docker ps -q)
if [ -n "$ids" ]; then
  docker stop $ids
fi
```

------------------------------------------------------------------------

## Level 2 -- Intermediate

### 1. Explain the difference between `CMD` and `ENTRYPOINT` in a Dockerfile.

**How to think** - `ENTRYPOINT` defines the main executable. - `CMD`
supplies default arguments or a default command. - Explain how runtime
arguments affect each.

**Possible interview answer**

`ENTRYPOINT` defines the executable that the container runs. `CMD`
provides default arguments to the entrypoint, or provides the default
command when no entrypoint is defined.

Example:

``` dockerfile
FROM alpine
ENTRYPOINT [" ping"]
CMD ["-c", "4", "127.0.0.1"]
```

A cleaner real example would use `ENTRYPOINT ["ping"]`. The default
command runs four pings. If I run the container with different
arguments, those arguments replace the default `CMD` values while the
entrypoint remains.

I generally prefer the exec form (`["executable", "arg"]`) because it
avoids an unnecessary shell process and handles signals more
predictably.

### 2. How does Docker manage isolation between containers?

**How to think** - Explain Linux kernel namespaces and cgroups. -
Distinguish isolation from resource control. - Mention filesystem and
network separation.

**Possible interview answer**

On Linux, Docker uses kernel features to isolate containers. Namespaces
provide separate views of resources such as process IDs, networking,
mounts, hostnames and IPC. Control groups, or cgroups, account for and
limit resources such as CPU and memory.

Container filesystems are assembled from image layers plus a writable
layer. Linux security mechanisms such as capabilities, seccomp and
AppArmor or SELinux can add further restrictions.

Containers share the host kernel, so they are not the same isolation
boundary as full virtual machines.

### 3. What are some common Docker commands for debugging container issues?

**How to think** - Group commands by purpose: state, logs, process,
configuration, network and filesystem. - Explain what evidence each
command provides.

**Possible interview answer**

I normally start with:

``` bash
docker ps -a
docker logs <container>
docker logs --tail 100 -f <container>
docker inspect <container>
docker stats
docker top <container>
docker exec -it <container> sh
docker events
docker network inspect <network>
docker image inspect <image>
```

`ps` shows state and exit information, `logs` shows application output,
`inspect` provides detailed configuration and events, and `stats` shows
live resource usage. I use `exec` only when the container is running and
has a suitable shell.

### 4. How do you create and attach a container to a custom network?

**How to think** - Create a user-defined network. - Attach a new or
existing container. - Explain DNS by container name.

**Possible interview answer**

I create a network and run containers on it:

``` bash
docker network create app-net
docker run -d --name backend --network app-net my-backend:1.0
docker run -d --name frontend --network app-net my-frontend:1.0
```

The containers can communicate using container names, subject to the
application listening on the correct interface and port. To attach an
existing container:

``` bash
docker network connect app-net <container>
```

I would avoid exposing internal-only ports to the host unless external
access is required.

### 5. What is the purpose of the `docker-compose` command?

**How to think** - Explain multi-container application definition. -
Mention services, networks, volumes and configuration. - Current command
is generally `docker compose` (space).

**Possible interview answer**

Docker Compose lets us define and manage a multi-container application
using a YAML file, usually `compose.yaml` or `docker-compose.yml`. We
can define services, images or build instructions, ports, environment
variables, networks, volumes and health checks in one place.

Useful commands:

``` bash
docker compose up -d
docker compose ps
docker compose logs -f
docker compose down
```

It is useful for local development, testing and smaller deployments. For
large production environments, teams may use an orchestrator such as
Kubernetes.

### 6. How can you see the logs of a container in real-time?

**How to think** - Use follow mode. - Add tail or timestamps if useful.

**Possible interview answer**

I use:

``` bash
docker logs -f <container_name>
```

To show only the latest 100 lines and continue following:

``` bash
docker logs --tail 100 -f --timestamps <container_name>
```

This reads the container's configured logging output. If the application
writes only to a file inside the container, I would configure it to
write to stdout/stderr or use an appropriate log collection method.

### 7. What are Docker tags, and why are they important?

**How to think** - A tag is a human-readable image reference label. -
Explain version identification and deployment consistency. - Mention
mutable tags such as `latest`.

**Possible interview answer**

A tag identifies a particular image reference, for example
`myapp:1.4.2`. Tags help teams publish and deploy named versions.

In production, I prefer a unique version tag such as a release number or
Git commit SHA rather than relying on `latest`, because `latest` can
point to different image content over time. For stronger immutability,
deployments can use an image digest.

### 8. Explain the role of `EXPOSE` in a Dockerfile.

**How to think** - It documents the port the application listens on. -
It does not publish the port by itself. - Explain `-p`.

**Possible interview answer**

`EXPOSE` documents the port that the application is expected to listen
on inside the container. It does not make the port accessible from the
host by itself.

For host access, I publish a port:

``` dockerfile
EXPOSE 8080
```

``` bash
docker run -d -p 8080:8080 myapp:1.0
```

The application must also listen on an appropriate interface, commonly
`0.0.0.0`, rather than only `127.0.0.1` inside the container.

### 9. What is the difference between `docker run` and `docker exec`?

**How to think** - `run` creates and starts a new container from an
image. - `exec` starts an additional process inside an existing running
container.

**Possible interview answer**

`docker run` creates a new container from an image and starts its main
process. `docker exec` runs another command inside a container that is
already running.

Examples:

``` bash
docker run -d --name web nginx:stable
docker exec -it web sh
```

I use `exec` for temporary inspection or troubleshooting, not as a
replacement for defining the correct startup command in the image.

### 10. What happens when you delete an image currently in use by a container?

**How to think** - Distinguish removing an image reference from stopping
a container. - Explain Docker's protection of images used by
containers. - Mention forced removal carefully.

**Possible interview answer**

Docker normally prevents an image from being removed while a container
references it. I must remove the dependent container first, or use a
suitable cleanup process.

A forced image removal may remove the image reference even when a
stopped container still depends on its image data, but it does not mean
a running container is automatically stopped. I would avoid force
removal in production without understanding the impact.

------------------------------------------------------------------------

# 2. Conceptual / Deep-Dive Questions

## Level 3 -- Advanced

### 1. How does Docker ensure portability of applications?

**How to think** - Application and dependencies are packaged together. -
Images are built from repeatable instructions. - Portability still
depends on architecture, kernel and external services.

**Possible interview answer**

Docker improves portability by packaging an application with its
runtime, libraries and required files into an image. The same image can
be run in different environments that support the required container
runtime and platform.

For example, a Java application image can run on a developer laptop, a
test server or an AWS EC2 host without manually installing the same Java
dependencies each time.

Portability is not absolute: CPU architecture, operating-system kernel
features, external services, secrets, configuration and persistent data
still need to be handled correctly.

### 2. What is the difference between `COPY` and `ADD` in a Dockerfile? Provide examples.

**How to think** - Both place files in the image. - `COPY` is the
straightforward choice. - `ADD` has extra features, so use it only when
needed.

**Possible interview answer**

`COPY` copies files or directories from the build context into the
image. `ADD` can do that too, and also supports features such as
extracting supported local tar archives and fetching remote resources in
supported builder contexts.

Examples:

``` dockerfile
COPY app.jar /app/app.jar
ADD package.tar.gz /opt/
```

I prefer `COPY` for normal file copying because its behaviour is clear.
If I need to download a dependency, I usually use a controlled build
step with checksum verification rather than relying on a remote `ADD`.

### 3. How do layers in Docker images work, and how does Docker cache layers?

**How to think** - Most Dockerfile build instructions create filesystem
changes represented as layers. - Layers are reused when the relevant
instruction and inputs match the cache rules. - Ordering affects cache
efficiency. - Not every Dockerfile instruction creates a filesystem
layer.

**Possible interview answer**

Docker images are built as a sequence of filesystem layers. The layers
are read-only and can be shared between images. A container adds a
writable layer on top.

During a build, Docker can reuse cached results when an instruction and
its relevant inputs have not changed. If an early layer changes, later
dependent steps may need to be rebuilt.

For better caching, I copy dependency manifests first, install
dependencies, and then copy frequently changing source code:

``` dockerfile
COPY package*.json ./
RUN npm ci
COPY . .
```

Instructions such as `WORKDIR`, `ENV` and `CMD` affect image
configuration and do not necessarily create filesystem layers. BuildKit
may also optimise how build steps are executed.

### 4. Explain Docker networking in detail. How do bridge, host and overlay networks differ?

**How to think** - Explain the scope: one host versus multiple hosts. -
Describe address translation and isolation at a high level. - Match each
driver to a use case.

**Possible interview answer**

Docker networking allows containers to communicate with each other and
with external systems.

-   **Bridge:** A virtual network on one Docker host. User-defined
    bridge networks support name-based discovery between containers.
-   **Host:** The container shares the host network namespace. It can
    reduce network isolation and has no separate container network stack
    in the normal sense.
-   **Overlay:** A virtual network that can connect services or
    containers across multiple Docker hosts, commonly used with Swarm.
-   **None:** No normal network connectivity is configured.

For a single-host Compose application, I would normally use a
user-defined bridge network. For a multi-host Swarm service, an overlay
network may be appropriate.

### 5. What is the significance of `docker-compose.override.yml`?

**How to think** - Explain base configuration plus environment-specific
overrides. - Mention automatic loading behaviour and explicit file
selection. - Avoid committing local secrets.

**Possible interview answer**

`docker-compose.override.yml` is commonly used to override or extend the
main Compose configuration, often for local development. For example,
the base file may define the application service, while the override
file adds source-code bind mounts, debug settings or development ports.

Compose commonly loads the default override file alongside the base file
when present. We can also specify files explicitly:

``` bash
docker compose -f compose.yaml -f compose.prod.yaml up -d
```

I keep environment-specific settings clear and avoid storing secrets in
source control.

### 6. What are common security concerns when using Docker, and how can they be mitigated?

**How to think** - Cover image supply chain, privileges, secrets,
network and host access. - Give practical controls rather than saying
only "scan the image". - Mention runtime monitoring and patching.

**Possible interview answer**

Common Docker security risks include vulnerable base images, running as
root, excessive Linux capabilities, privileged containers, exposed
Docker socket, leaked secrets and unpatched hosts.

I reduce these risks by: - Using trusted, minimal and regularly updated
base images. - Scanning images with tools such as Trivy. - Running as a
non-root user where possible. - Dropping unnecessary capabilities and
avoiding `--privileged`. - Not copying credentials into images;
injecting secrets securely at runtime. - Restricting network access and
published ports. - Keeping Docker Engine and the host patched. - Using
read-only filesystems where practical and setting CPU/memory limits. -
Protecting access to the Docker socket because it can provide powerful
host-level control.

### 7. What is an `ENTRYPOINT` script, and when should you use it instead of `CMD`?

**How to think** - It is a startup script, not a special Docker
feature. - It can perform initial setup before launching the main
process. - It must finish by replacing itself with the application
process.

**Possible interview answer**

An entrypoint script is a script configured as the container's startup
executable. It is useful when the container needs a small amount of
initial setup, such as checking configuration, generating a config file
from environment variables or adjusting permissions.

Example:

``` dockerfile
COPY docker-entrypoint.sh /usr/local/bin/
RUN chmod +x /usr/local/bin/docker-entrypoint.sh
ENTRYPOINT ["/usr/local/bin/docker-entrypoint.sh"]
CMD ["my-server"]
```

At the end of the script, I use `exec "$@"` so the application becomes
PID 1 and receives termination signals correctly. I keep startup scripts
simple and avoid putting lengthy deployment logic in them.

### 8. What is the purpose of multi-stage builds? Provide a real-world example.

**How to think** - Separate build tools from runtime requirements. -
Copy only the final artifact into the runtime image. - Explain security
and size benefits.

**Possible interview answer**

Multi-stage builds use more than one `FROM` stage in a Dockerfile. The
first stage builds or compiles the application. The final stage contains
only the files required to run it.

Example for a Java application:

``` dockerfile
FROM maven:3.9-eclipse-temurin-17 AS build
WORKDIR /src
COPY pom.xml .
COPY src ./src
RUN mvn -DskipTests package

FROM eclipse-temurin:17-jre
WORKDIR /app
COPY --from=build /src/target/app.jar /app/app.jar
USER 10001
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

The runtime image does not need Maven or the source tree. This can
reduce image size and the number of tools and packages available in
production. The exact image size depends on the application and chosen
base images.

### 9. How does Docker Swarm ensure high availability?

**How to think** - Explain manager nodes and Raft state. - Explain
desired state and task rescheduling. - Mention replicas, health and
failure domains.

**Possible interview answer**

Docker Swarm provides orchestration through manager and worker nodes.
Managers maintain cluster state, and manager consensus uses the Raft
protocol. A service can be configured with multiple replicas.

If a task or node fails, Swarm attempts to reconcile the service with
its desired state by scheduling replacement tasks on available nodes.
For availability, I would use multiple managers, multiple worker nodes,
health checks, replicated services and load balancing.

Swarm cannot make an application highly available if the application or
its data layer has a single point of failure. I would also plan storage,
backups and node distribution carefully.

### 10. Explain how Docker Content Trust (DCT) secures container images.

**How to think** - Explain image signing and verification. - Distinguish
trust in publisher from vulnerability scanning. - Mention current
ecosystem and support considerations.

**Possible interview answer**

Docker Content Trust was a mechanism based on Notary that allowed
publishers to sign image tags and consumers to verify signatures before
trusting them. This helps protect against pulling an image that has not
been signed by an expected publisher.

Signing does not prove that an image is vulnerability-free; it
establishes integrity and publisher authenticity under the configured
trust model. In a modern supply-chain process, I would also consider
current signing and verification approaches such as Sigstore/cosign,
provenance attestations and vulnerability scanning. I would check the
registry and tooling support before selecting a solution because DCT
availability and workflows have changed over time.

------------------------------------------------------------------------

## Level 4 -- Expert

### 1. How would you design a Dockerized CI/CD pipeline for a microservices application?

**How to think** - Start from source control and independent service
builds. - Include quality, security and test gates. - Explain immutable
image promotion and deployment. - Include rollback and observability.

**Possible interview answer**

I would create an independent pipeline for each microservice, or a
pipeline that detects which services have changed.

A typical flow is:

1.  Developer pushes code and opens a pull request.
2.  Run unit tests, linting and code-quality checks.
3.  Build the Docker image using a controlled Dockerfile and BuildKit.
4.  Scan the image and dependencies with a tool such as Trivy.
5.  Generate an SBOM and, where supported, sign the image and publish
    provenance.
6.  Push the image to a registry such as Amazon ECR using an immutable
    tag based on the commit SHA.
7.  Deploy the same tested image to a test environment.
8.  Run integration and smoke tests.
9.  Promote the same image digest to production after approval.
10. Monitor deployment health and roll back to a previous known-good
    version if necessary.

I would not rebuild a different image for each environment.
Environment-specific configuration and secrets should be supplied at
deployment time.

### 2. Explain how CPU and memory resource limits are managed in Docker. How would you configure them?

**How to think** - Explain cgroups as the underlying resource-control
mechanism. - Distinguish CPU quota from memory limits. - Explain what
happens when memory is exceeded. - Mention monitoring and right-sizing.

**Possible interview answer**

Docker uses Linux cgroups to control and account for container
resources. CPU limits restrict how much CPU time a container can use.
Memory limits restrict the memory available to a container.

Example:

``` bash
docker run -d --name api \
  --cpus="1.5" \
  --memory="512m" \
  --memory-swap="512m" \
  my-api:1.0
```

The container is limited to about 1.5 CPUs and 512 MB of memory. If it
exceeds its memory limit, it may be killed by the OOM killer. I would
check `docker stats`, application metrics and host events before
changing limits. Limits should be based on observed usage and load
testing, not guesses.

### 3. Discuss the differences between Kubernetes and Docker Swarm.

**How to think** - Both orchestrate containers, but compare ecosystem
and operational complexity. - Cover scheduling, networking, scaling and
extensibility. - Avoid saying Kubernetes is simply "Docker".

**Possible interview answer**

Docker Swarm and Kubernetes are container orchestration platforms.

-   **Swarm** is integrated with Docker Engine and is generally simpler
    to set up and operate for smaller environments.
-   **Kubernetes** has a larger ecosystem and more extensive APIs and
    controllers for workloads, networking, storage, policy and
    automation.
-   Kubernetes supports declarative desired-state management,
    scheduling, self-healing, service discovery and horizontal scaling
    through its control plane and controllers.
-   Swarm also supports desired-state services, replicas, service
    discovery and rescheduling, but has a smaller ecosystem.

I would choose based on scale, operational skills, ecosystem
requirements and platform needs. In many cloud-native production
environments, Kubernetes is selected for its ecosystem and
extensibility.

### 4. How would you troubleshoot a container that exits immediately after starting?

**How to think** - Do not restart repeatedly without evidence. - Check
exit code, logs, command and configuration. - Check dependencies,
permissions and resource constraints.

**Possible interview answer**

First, I identify the container state and exit code:

``` bash
docker ps -a
docker inspect <container>
docker logs <container>
```

Then I check: - Whether the main process starts and remains in the
foreground. - Whether `ENTRYPOINT` or `CMD` is correct. - Whether
required environment variables, files and permissions exist. - Whether
the application can reach its dependencies. - Whether it exited due to
an error, signal or OOM kill.

If necessary, I can run a temporary diagnostic container with the same
image and inspect its configuration. After fixing the root cause, I
recreate the container and verify logs, health and connectivity.

### 5. What are Docker plugins? How do they extend Docker's functionality?

**How to think** - Plugins provide external functionality through
Docker's plugin system. - Give common plugin areas. - Explain that
modern integrations may also use other mechanisms.

**Possible interview answer**

Docker plugins extend Docker Engine with additional capabilities.
Examples include volume plugins for external storage, network plugins
for networking integrations and authorization plugins for access-control
decisions. Logging plugins can also send container logs to external
systems.

For example, a volume plugin may allow Docker to use storage provided by
an external storage platform. Before using a plugin, I would check
compatibility, maintenance status, permissions and failure behaviour.
Not every Docker integration is a Docker plugin; some use standard APIs
or external agents.

### 6. How can you secure inter-container communication in a Docker setup?

**How to think** - Use network segmentation and least privilege. -
Expose only required ports. - Encrypt traffic where needed and
authenticate services. - Separate application secrets from images.

**Possible interview answer**

I would place containers on user-defined networks based on their
communication requirements. For example, a frontend may communicate with
an API, while only the API can reach the database. I would avoid
publishing the database port to the host if it is not required.

For sensitive traffic, I would use TLS and service authentication. I
would also restrict host firewall rules, protect credentials using a
secret-management system, and avoid sharing the Docker socket. Network
segmentation reduces unnecessary access, but it does not replace
application-level authentication and authorization.

### 7. What are the best practices for writing Dockerfiles in production?

**How to think** - Cover reproducibility, size, security and runtime
behaviour. - Mention build context and caching. - Explain non-root
execution and signal handling.

**Possible interview answer**

My production Dockerfile checklist is:

-   Use a trusted, maintained and minimal base image appropriate for the
    application.
-   Pin versions or digests where reproducibility is important.
-   Use multi-stage builds to keep build tools out of the runtime image.
-   Use `.dockerignore` to remove unnecessary build-context files.
-   Order instructions to make caching effective.
-   Copy only required files and avoid embedding secrets.
-   Run as a non-root user.
-   Use exec-form `ENTRYPOINT` and `CMD`.
-   Add health checks when they provide meaningful application health
    information.
-   Keep the container focused on one main responsibility.
-   Scan images, generate an SBOM and rebuild regularly to receive
    security updates.
-   Set resource limits and use a read-only filesystem where practical.

I would test the final image, not just the Dockerfile, before release.

### 8. How does Docker handle persistent storage? Discuss bind mounts vs. named volumes.

**How to think** - Both store data outside the container's writable
layer. - Compare who manages the path and portability. - Mention backup
and permissions.

**Possible interview answer**

Docker supports persistent storage through volumes and bind mounts.

A **named volume** is managed by Docker and is usually the preferred
option for application data that Docker should manage:

``` bash
docker volume create database-data
docker run -v database-data:/var/lib/mysql mysql:8
```

A **bind mount** maps a specific host path into the container:

``` bash
docker run -v /opt/app/config:/app/config:ro myapp:1.0
```

Bind mounts are useful for development, configuration and cases where a
known host path is required. Named volumes are generally easier to
manage independently of host directory layout. In both cases, I must
consider permissions, backup, restore, encryption and storage
availability.

### 9. How can you integrate Docker with a centralized logging system like ELK or Fluentd?

**How to think** - Prefer application logs on stdout/stderr. - Collect,
enrich, ship, store and search logs. - Plan buffering, retention and
sensitive-data handling.

**Possible interview answer**

I would configure applications to write structured logs to stdout and
stderr. A logging agent or Docker logging driver can collect and forward
those logs to a central platform.

For example, Fluentd or Fluent Bit can collect container logs, add
metadata such as container and service names, and send them to
Elasticsearch. Kibana can then be used to search and visualise the logs.

I would define consistent fields such as timestamp, service,
environment, severity and correlation ID. I would also configure
buffering, retry behaviour, retention, access control and masking of
sensitive information. The exact design depends on whether the
environment uses a logging driver, node-level agent or a managed logging
service.

### 10. Describe the process of debugging a multi-container application running with Docker Compose.

**How to think** - Start with the overall Compose state. - Follow
service dependencies and logs. - Check network, ports, health and
configuration. - Reproduce and verify one issue at a time.

**Possible interview answer**

I start by checking all services:

``` bash
docker compose ps
docker compose logs --tail 100
```

Then I inspect the failing service:

``` bash
docker compose logs -f <service>
docker compose config
docker inspect <container>
docker network ls
docker network inspect <project-network>
```

I check whether the service is healthy, whether its environment
variables are correct, whether it listens on the expected interface and
port, and whether it can resolve and reach dependent services by their
Compose service names.

I also check volume mounts, file permissions, resource usage and
dependency readiness. `depends_on` controls startup ordering, but
readiness should be handled with health checks and suitable application
retry logic. After the fix, I verify the complete request path across
services.

------------------------------------------------------------------------

# 3. Scenario-Based Questions

## Level 1 -- Junior / Entry Level

### 1. A container is running but is inaccessible via its exposed port. How would you debug the issue?

**How to think** - A running container does not guarantee a working
application. - Check port publishing, process listening address,
firewall and network path. - Test from inside the container first, then
from outside.

**Possible interview answer**

I would troubleshoot layer by layer:

1.  Check whether the container is running: `docker ps`.
2.  Check published ports: `docker port <container>` and
    `docker inspect <container>`.
3.  Check application logs: `docker logs <container>`.
4.  Confirm the application is listening inside the container on the
    expected port and on `0.0.0.0`, not only `127.0.0.1`.
5.  Test the service from inside the container or from another container
    on the same network.
6.  Check host firewall, cloud security groups and routing if the
    application works internally but not externally.

I would remember that `EXPOSE` is documentation;
`-p hostPort:containerPort` publishes a port.

### 2. Your Docker daemon is unresponsive. How would you identify and resolve the issue?

**How to think** - First determine whether the CLI, daemon or host is
the problem. - Check service state, logs, disk, memory and socket. -
Avoid deleting Docker data as an early troubleshooting step.

**Possible interview answer**

I would first check whether the host itself is healthy and whether the
Docker service is running:

``` bash
sudo systemctl status docker
sudo journalctl -u docker -n 200 --no-pager
df -h
df -i
free -h
```

I would check the Docker socket and daemon configuration, and look for
disk exhaustion, memory pressure, storage-driver problems or containerd
issues. If the daemon is genuinely stuck and it is safe to do so, I
would restart Docker during an approved maintenance window:

``` bash
sudo systemctl restart docker
```

Then I would verify:

``` bash
docker info
docker ps
```

I would preserve logs and investigate the root cause rather than
deleting `/var/lib/docker`, which can destroy container and image data.

### 3. A developer asks for a container with Python installed. How would you create one?

**How to think** - Choose an official Python image and a suitable
version. - Decide whether they need an interactive environment or an
application image. - Avoid using an unpinned `latest` version in
repeatable workflows.

**Possible interview answer**

For a quick interactive Python environment:

``` bash
docker run --rm -it python:3.12-slim python
```

For a project, I would create a Dockerfile, copy the dependency file,
install dependencies and then copy the application code. I would use a
`.dockerignore` file and run the application as a non-root user where
possible.

------------------------------------------------------------------------

## Level 2 -- Intermediate

### 1. You have multiple containers running on the same host. How would you ensure they communicate securely?

**How to think** - Segment networks by application or trust boundary. -
Allow only required communication. - Add authentication and encryption
for sensitive data.

**Possible interview answer**

I would create user-defined bridge networks and attach only the
containers that need to communicate. For example, the frontend and API
can share one network, while the database is on a backend network that
is not exposed to the host.

I would publish only the required public ports, use TLS for sensitive
traffic, store credentials outside images and apply application-level
authentication. I would also keep the Docker host patched and restrict
access to the Docker socket.

### 2. You are asked to create a Docker Compose file for a Flask application with PostgreSQL. How would you structure it?

**How to think** - Define separate services. - Use a named volume for
database persistence. - Use environment variables or secrets for
configuration. - Add health checks and service readiness handling.

**Possible interview answer**

I would define one service for Flask and another for PostgreSQL. Both
services would be on a private Compose network. The database would use a
named volume so data survives container replacement.

Example:

``` yaml
services:
  web:
    build: .
    ports:
      - "5000:5000"
    environment:
      DATABASE_URL: postgresql://app:${DB_PASSWORD}@db:5432/appdb
    depends_on:
      db:
        condition: service_healthy
    networks:
      - app-net

  db:
    image: postgres:16
    environment:
      POSTGRES_DB: appdb
      POSTGRES_USER: app
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - postgres-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d appdb"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - app-net

volumes:
  postgres-data:

networks:
  app-net:
```

For a real production setup, I would not commit `.env` containing the
database password. I would use a proper secret manager, pin image
versions or digests, and configure backups and resource limits. The
Flask application must listen on `0.0.0.0:5000` inside the container.

### 3. A containerized application requires frequent log analysis. How would you manage and aggregate logs from multiple containers?

**How to think** - Standardise log output. - Collect centrally and add
metadata. - Make logs searchable and define retention.

**Possible interview answer**

I would configure the application to write structured logs to stdout and
stderr. A collection agent such as Fluent Bit or Fluentd can gather logs
from containers and forward them to a central platform such as
Elasticsearch, OpenSearch or a managed logging service.

I would include service name, environment, timestamp, severity and
request or trace ID. I would configure rotation or retention, access
control, alerting and masking for sensitive fields. This avoids logging
into each host individually during an incident.

### 4. A Docker image size is too large. What steps can you take to reduce its size?

**How to think** - Measure before changing anything. - Identify large
layers and unnecessary build context. - Separate build-time and runtime
dependencies. - Validate functionality and security after optimisation.

**Possible interview answer**

First, I inspect the image and its layers:

``` bash
docker image ls
docker history --no-trunc myapp:tag
```

Then I would: 1. Use a suitable minimal and trusted base image. 2. Use
multi-stage builds so compilers and build tools are not in the final
image. 3. Copy only required application artifacts. 4. Add
`.dockerignore` to exclude `.git`, local caches, test output and other
unnecessary files. 5. Remove package-manager caches in the same build
step where they are created. 6. Avoid installing unnecessary packages
and avoid copying temporary files. 7. Use dependency installation
options that avoid retaining caches where appropriate.

After each change, I would rebuild, compare image sizes, run tests and
scan the resulting image. I would not choose an unsafe or unsupported
base image just to achieve a smaller number.

### 5. How would you handle container failures in a production environment?

**How to think** - Protect service availability first. - Use health
checks, restart policies and orchestration. - Investigate root cause and
preserve evidence. - Consider stateful versus stateless services.

**Possible interview answer**

I would first assess customer impact and whether multiple replicas are
available. I would inspect container state, logs, events, resource usage
and dependency health.

For a stateless service, a restart policy or orchestrator can replace
failed instances. I would use health checks and readiness-aware load
balancing so unhealthy containers do not receive traffic. For stateful
services, I would be more careful because restarting or rescheduling may
affect data and storage attachment.

After restoring service, I would identify the root cause, review
resource limits and application metrics, and add monitoring or alerts to
prevent recurrence. I would not treat automatic restarts as the complete
solution.

------------------------------------------------------------------------

## Level 3 -- Advanced

### 1. A containerized application has memory leaks. How would you identify and resolve the issue?

**How to think** - Confirm whether memory use grows over time. -
Separate application memory from container and host pressure. -
Correlate metrics, logs and workload. - Fix the leak; do not just
increase the limit.

**Possible interview answer**

I would monitor memory over time using:

``` bash
docker stats
docker inspect <container>
```

I would compare container memory with application-level metrics and
check whether memory steadily increases under a repeatable workload. I
would inspect logs for OOM events and exit code 137, while remembering
that exit code 137 alone does not prove an OOM kill.

Then I would use the language-specific profiler or heap-dump tools to
identify retained objects or leaks. I would fix the application issue,
run load and soak tests, and set a suitable memory limit with enough
headroom. Increasing the limit may reduce immediate failures, but it
does not fix a leak.

### 2. You need to deploy a high-availability web application using Docker Swarm. Describe the steps.

**How to think** - Build a cluster with manager and worker nodes. -
Deploy replicated services behind routing/load balancing. - Distribute
tasks and remove single points of failure. - Plan persistent data and
backups separately.

**Possible interview answer**

I would:

1.  Provision multiple hosts across appropriate failure domains.
2.  Initialise Swarm on a manager and join additional manager and worker
    nodes.
3.  Keep an odd number of managers, commonly three or five, to support
    quorum.
4.  Build, scan and push the application image to a registry.
5.  Create an overlay network for service communication.
6.  Deploy the web service with multiple replicas and resource limits.
7.  Configure health checks, secrets, configs and update/rollback
    policies.
8.  Place a load balancer in front of the service and monitor node and
    application health.
9.  Use an external or properly clustered data service with backups.

I would test node failure, service replacement and rollback. Multiple
web replicas alone do not make the whole application highly available if
the database or load balancer remains a single point of failure.

### 3. A container is crashing due to a misconfigured environment variable. How would you debug and fix it?

**How to think** - Compare expected configuration with actual runtime
configuration. - Inspect logs and deployment configuration. - Avoid
exposing secret values in terminal output or incident tickets.

**Possible interview answer**

I would check the application logs and exit status first:

``` bash
docker ps -a
docker logs <container>
docker inspect <container>
```

I would compare the environment variable names and expected formats with
the Dockerfile, Compose file or deployment configuration. I would check
for missing values, spelling mistakes, incorrect URLs, invalid ports or
quoting issues.

I would correct the source configuration, recreate the container and
verify that the application starts and connects to its dependencies. I
would avoid printing secret values in logs or sharing them in tickets.
If a secret was exposed, I would rotate it.

### 4. An image built on your local machine works fine but fails in production. How would you debug it?

**How to think** - Check whether the exact same image was deployed. -
Compare architecture, configuration, permissions, network and runtime. -
Inspect production logs and events. - Reproduce production conditions
safely.

**Possible interview answer**

I would first confirm that production is running the exact image digest
tested locally, not a different tag that may have changed.

Then I would compare: - CPU architecture and operating-system
compatibility. - Environment variables and secret injection. - File
permissions and runtime user. - Mounted volumes and configuration
files. - Network access, DNS and external dependencies. - Resource
limits and available memory/CPU. - Docker Engine or runtime differences.

I would inspect production logs, container state and events. If
possible, I would reproduce the production configuration in a test
environment without copying production secrets. Once fixed, I would
rebuild or correct the configuration, test it and promote the verified
artifact.

### 5. You are tasked with integrating Docker into an existing CI/CD pipeline. What steps would you take?

**How to think** - Understand the current application build and release
process. - Containerise it and test locally. - Automate build, scan,
push and deployment. - Make releases traceable and reversible.

**Possible interview answer**

I would first understand the application's runtime, dependencies, ports,
startup command and persistent data needs. Then I would create and test
a Dockerfile and `.dockerignore`.

In the pipeline I would: 1. Run unit tests and code-quality checks. 2.
Build the image with a reproducible process. 3. Scan the image for
vulnerabilities and secrets. 4. Tag it with a unique commit or release
identifier. 5. Push it to a private registry. 6. Deploy the same image
to a test environment. 7. Run integration and smoke tests. 8. Promote it
to production with approval. 9. Monitor the rollout and keep a rollback
path.

I would also update operational documentation, secrets handling,
logging, health checks and resource configuration.

------------------------------------------------------------------------

## Level 4 -- Expert

### 1. You are tasked with designing a microservices architecture for an e-commerce platform. How would Docker be part of your solution?

**How to think** - Identify business services and their boundaries. -
Containerise services independently. - Add routing, messaging, data
ownership, security and observability. - Explain that Docker packages
workloads; an orchestrator manages them.

**Possible interview answer**

I would split the platform into services such as product catalogue,
customer, cart, order, payment and notification, based on clear business
responsibilities. Each service would have its own Dockerfile and
independently versioned image.

A container orchestrator such as Kubernetes could deploy and scale these
services. An ingress controller or API gateway would route external
requests. Internal services would communicate through authenticated APIs
or messaging, and each service would own its data where practical.

I would use a CI/CD pipeline to build, scan, sign and publish immutable
images. Secrets would come from a secret manager, and logs, metrics and
traces would be collected centrally. I would design for retries,
timeouts, idempotency and graceful failure, especially around payment
and order workflows.

### 2. A customer's application uses Docker but faces scaling issues with stateful services. How would you solve this?

**How to think** - Identify which component is stateful and why it
cannot scale horizontally. - Separate stateless compute from persistent
data. - Consider replication, partitioning, consistency and storage. -
Do not simply add replicas to a single-writer database.

**Possible interview answer**

I would first identify the bottleneck and understand the state model.
Web/API containers should ideally be stateless so they can scale
horizontally behind a load balancer.

For stateful services such as databases, I would use a database
architecture designed for replication, failover and backup. Depending on
the workload, this could involve read replicas, partitioning or
sharding, connection pooling and caching. I would use persistent storage
with appropriate performance and availability characteristics.

I would also check whether the application stores session or
uploaded-file data locally inside containers. That data should move to a
shared session store or object storage where appropriate. Scaling must
preserve data consistency and recovery requirements.

### 3. How would you monitor Docker containers in a multi-host setup, ensuring logs and metrics are centralized?

**How to think** - Use host-level and container-level metrics. - Collect
logs from every host. - Centralise dashboards and alerting. - Monitor
the monitoring pipeline itself.

**Possible interview answer**

I would deploy monitoring agents on each Docker host. For metrics, I
could use Prometheus with node-level and container-level exporters,
depending on the environment, and Grafana for dashboards. I would
monitor CPU, memory, filesystem, network, container restarts, health and
application-level metrics.

For logs, I would use Fluent Bit or Fluentd to collect stdout/stderr
logs and forward them to a central logging platform such as
Elasticsearch/OpenSearch or a managed service.

I would add alerts for resource saturation, repeated restarts, unhealthy
services, disk pressure and missing telemetry. I would also monitor the
collectors and central logging/metrics systems so a failure in
observability is visible.

### 4. You are asked to migrate an existing VM-based application to Docker. What steps and considerations are required?

**How to think** - Discover dependencies and current operating
behaviour. - Separate application from host configuration and data. -
Containerise incrementally and test equivalence. - Plan rollout,
rollback and operations.

**Possible interview answer**

I would begin with discovery: application components, OS dependencies,
startup scripts, ports, scheduled jobs, filesystem paths, certificates,
secrets, integrations and data flows.

Then I would: 1. Identify which components can be containerised
independently. 2. Create Dockerfiles and externalise configuration. 3.
Move persistent data out of the container filesystem. 4. Build and test
images in a development environment. 5. Add health checks, logging,
metrics and resource limits. 6. Scan and harden images. 7. Test
performance, security, integration and failure recovery. 8. Deploy to
staging and compare behaviour with the VM version. 9. Roll out gradually
with a documented rollback plan.

I would not blindly copy the entire VM filesystem into an image. I would
also check licensing, kernel dependencies, storage, network requirements
and operational ownership.

### 5. In a disaster recovery scenario, how would you ensure containerized applications can quickly recover?

**How to think** - Recovery requires more than rebuilding containers. -
Identify RTO and RPO. - Protect images, configuration, secrets and
persistent data. - Automate restoration and test it.

**Possible interview answer**

I would define the recovery time objective (RTO) and recovery point
objective (RPO) with the business. Then I would ensure that application
images are stored in a reliable registry, deployment manifests and
configuration are version-controlled, and secrets can be restored
securely.

Persistent data needs regular backups, replication where required and
tested restore procedures. I would document infrastructure recreation,
network and DNS changes, identity access, storage recovery and
application deployment steps.

For faster recovery, I would automate infrastructure provisioning and
deployment, keep known-good image digests, and use a secondary region or
site if the business requirements justify the cost. I would regularly
run disaster-recovery exercises and measure actual recovery time and
data loss.

------------------------------------------------------------------------

# 4. Practical Command Cheat Sheet

  Task                                       Command
  ------------------------------------------ -------------------------------------------------
  Show running containers                    `docker ps`
  Show all containers                        `docker ps -a`
  Show images                                `docker image ls`
  Build an image                             `docker build -t app:1.0 .`
  Run a container                            `docker run -d --name app -p 8080:8080 app:1.0`
  View logs                                  `docker logs app`
  Follow logs                                `docker logs -f app`
  Execute a command in a running container   `docker exec -it app sh`
  Inspect a container                        `docker inspect app`
  View resource usage                        `docker stats`
  View container processes                   `docker top app`
  Stop a container                           `docker stop app`
  Remove a stopped container                 `docker rm app`
  Remove an image                            `docker rmi app:1.0`
  List networks                              `docker network ls`
  Create a network                           `docker network create app-net`
  Inspect a network                          `docker network inspect app-net`
  List volumes                               `docker volume ls`
  Inspect an image's build history           `docker history app:1.0`
  Start Compose services                     `docker compose up -d`
  View Compose logs                          `docker compose logs -f`
  Stop Compose services                      `docker compose down`

------------------------------------------------------------------------

# 5. Important Interview Reminders

-   **Do not confuse image and container:** an image is the template; a
    container is the runtime instance.
-   **Do not say `EXPOSE` publishes a port:** use `-p` or `--publish` to
    publish a port.
-   **Do not say every Dockerfile instruction creates a filesystem
    layer:** some instructions change image configuration rather than
    filesystem contents.
-   **Do not assume a running container means the application is
    healthy:** check health, logs and connectivity.
-   **Do not store secrets in Dockerfiles or image layers:** inject them
    securely at runtime.
-   **Do not rely on `latest` for controlled production releases:** use
    traceable tags and preferably digests.
-   **Do not treat restart policies as a fix for application bugs:**
    investigate the root cause.
-   **Do not assume containers provide full VM-level isolation:**
    containers share the host kernel.
-   **Do not confuse persistence with backup:** volumes need a backup
    and restore strategy.
-   **Do not claim a percentage image-size reduction unless you measured
    the before-and-after image sizes.**

## How to practise

For each question: 1. First answer it aloud in 30--60 seconds without
reading. 2. Use the "How to think" bullets to check whether your
reasoning is complete. 3. Practise the sample answer in your own words
rather than memorising it word for word. 4. For scenario questions, run
the relevant commands in a lab and explain what each command proves. 5.
Prepare one real example from your own project for image optimisation,
image scanning, container debugging, networking and CI/CD.

**Interview goal:** show that you understand the concept, can use the
relevant commands, can explain the evidence you would collect, and can
make a safe change without creating a bigger production issue.
