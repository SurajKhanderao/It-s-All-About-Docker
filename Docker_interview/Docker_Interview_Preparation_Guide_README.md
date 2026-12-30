# Docker Interview Preparation -- 3--4 Years DevOps Engineer

A curated interview guide based on the supplied **Docker Practice
Questions** sheet. The original sheet contains 160 questions. This
version filters out most entry-level recall questions and prioritises
the concepts, troubleshooting skills, security practices and production
scenarios that are realistic for a DevOps engineer with around 3--4
years of experience.

The answers are written in simple interview-friendly language. Use them
as a structure, not as scripts to memorise.

## How to answer at the 3--4 year level

For a direct question: 1. Define the concept clearly. 2. Explain how it
works internally at a practical level. 3. Explain when you would use it.
4. Give a command or project example. 5. Mention a limitation or
production consideration.

For a scenario: 1. Confirm the impact and scope. 2. Collect evidence
before changing anything. 3. Narrow down the cause layer by layer. 4.
Apply the smallest safe fix. 5. Verify the result and add prevention.

At this experience level, interviewers usually expect you to explain not
only *what* a command does, but also *why* you would use it and what
could go wrong.

------------------------------------------------------------------------

# 1. Container fundamentals and runtime

## 1. What exactly happens when you run `docker run`?

**How to think** - Separate the client, daemon, image, container
lifecycle and runtime. - Explain what happens if the image is not
local. - Mention that exact implementation details can vary by Docker
version and configuration.

**Possible interview answer**

When I run `docker run`, the Docker CLI sends a request to the Docker
daemon through the Engine API. The daemon checks whether the image is
available locally. If it is not available, Docker pulls it from the
configured registry.

The daemon then creates the container configuration, filesystem and
network settings. Docker uses containerd to manage the container
lifecycle, and an OCI runtime such as `runc` creates the container
process using Linux kernel features such as namespaces and cgroups.

Finally, the container's configured entrypoint process starts. The
container remains running while its main process is running.

Useful commands:

``` bash
docker run -d --name web -p 8080:80 nginx:stable
docker inspect web
docker logs web
```

## 2. Which Linux kernel features make containers possible?

**How to think** - Namespaces isolate what a process can see. - Cgroups
control and account for resource consumption. - Mention additional
security controls.

**Possible interview answer**

Linux containers are made possible mainly through namespaces and control
groups.

-   **Namespaces** isolate views of system resources, such as processes,
    network interfaces, mount points, hostnames, IPC and user IDs.
-   **Cgroups** control and account for resource usage such as CPU and
    memory.
-   **Capabilities** split root privileges into smaller permissions.
-   **Seccomp** can restrict which system calls a process can make.
-   **AppArmor or SELinux** can apply additional mandatory
    access-control policies.

Namespaces provide isolation of visibility, while cgroups help control
resource consumption. These mechanisms work together; a container is not
a separate operating-system kernel.

## 3. What is the difference between `containerd` and `runc`?

**How to think** - containerd manages lifecycle and runtime
coordination. - runc creates and runs an OCI container. - Docker Engine
provides a higher-level interface.

**Possible interview answer**

`containerd` is a container runtime daemon that manages container
lifecycle operations such as image transfer, storage and starting or
stopping containers.

`runc` is a low-level OCI runtime. It creates and runs a container
process according to the OCI runtime specification, using Linux kernel
features.

In a typical Docker Engine flow, Docker communicates with containerd,
and containerd invokes an OCI runtime such as runc when it needs to
create the container process. They have different responsibilities
rather than being two names for the same component.

## 4. Kubernetes no longer uses Docker Engine through dockershim. Do Docker-built images still work in Kubernetes?

**How to think** - Distinguish Docker Engine from Docker image format. -
Explain OCI image compatibility. - Mention that Kubernetes uses
CRI-compatible runtimes.

**Possible interview answer**

Yes. Kubernetes removed the built-in dockershim integration, but that
does not mean Kubernetes stopped supporting images built with Docker.

Docker-built images generally follow the OCI image format, which is
supported by container runtimes such as containerd and CRI-O. Kubernetes
communicates with runtimes through the Container Runtime Interface, or
CRI.

So I can build an image with Docker, push it to a registry, and deploy
that image in Kubernetes, provided the image format and platform are
compatible.

## 5. What is the difference between `docker stop` and `docker kill`?

**How to think** - `stop` allows graceful shutdown first. - `kill` sends
a signal immediately by default. - Explain the timeout and
data-integrity reason.

**Possible interview answer**

`docker stop` sends the container's main process a `SIGTERM` signal
first. It waits for the configured grace period and then sends `SIGKILL`
if the process has not exited.

`docker kill` sends `SIGKILL` by default, so the process does not get
the normal graceful-shutdown opportunity. A different signal can be
specified with `--signal`.

I prefer `docker stop` for normal operations because applications may
need to close connections, flush logs or finish requests before exiting.

## 6. Why can a container running a shell script exit immediately?

**How to think** - A container is tied to its main process. -
Backgrounding a child process does not keep the container alive if PID 1
exits. - Explain `exec` and foreground process behaviour.

**Possible interview answer**

A container runs while its main process, usually PID 1 inside the
container, is running. If the startup script launches an application in
the background and then exits, the container can stop.

For example, this is problematic:

``` sh
my-server &
```

A better entrypoint script ends by replacing the shell with the
application:

``` sh
exec my-server
```

This keeps the application as the main process and helps it receive
termination signals correctly.

## 7. What is the difference between `docker create`, `docker start` and `docker run`?

**How to think** - `create` prepares but does not start. - `start`
starts an existing created container. - `run` combines creation and
starting.

**Possible interview answer**

`docker create` creates a container from an image but does not start it.
`docker start` starts an existing stopped container. `docker run` is
effectively the common operation of creating a container and starting
it.

Example:

``` bash
docker create --name test nginx:stable
docker start test
```

I use `docker run` for the normal create-and-start workflow and `create`
when I specifically need to prepare a container before starting it.

## 8. What is the difference between `docker exec` and `docker attach`?

**How to think** - `exec` starts a new process in a running container. -
`attach` connects to the existing main process's streams. - Explain why
`exec` is usually better for troubleshooting.

**Possible interview answer**

`docker exec` starts a new process inside an already running container.
For example:

``` bash
docker exec -it web sh
```

`docker attach` connects my terminal to the standard input, output and
error streams of the container's existing main process.

For troubleshooting, I normally use `exec` because I can open a shell
without taking over the main process's terminal. I use `attach` when I
specifically need to interact with the existing process.

------------------------------------------------------------------------

# 2. Images, layers and build cache

## 9. What creates a new layer in a Docker image?

**How to think** - Filesystem-changing build steps create filesystem
layers. - Metadata instructions change image configuration. - Avoid
saying every Dockerfile instruction creates a layer.

**Possible interview answer**

A Docker image is made up of read-only filesystem layers. Instructions
that change the filesystem, such as `RUN`, `COPY` and `ADD`, generally
create filesystem layers.

Instructions such as `ENV`, `WORKDIR`, `USER`, `CMD` and `ENTRYPOINT`
primarily change image configuration and do not necessarily create
filesystem layers.

This distinction matters when optimising image size and understanding
why deleting a file in a later layer does not remove the bytes stored in
an earlier layer.

## 10. Why does deleting files in a later `RUN` instruction not reduce the final image size as expected?

**How to think** - Image layers are immutable. - A later layer records a
deletion using filesystem overlay behaviour. - The earlier layer still
contains the original data.

**Possible interview answer**

Docker image layers are immutable. If I add a large file in one `RUN`
instruction and delete it in a later `RUN`, the later layer records the
deletion, but the original file remains stored in the earlier layer.

For example, this does not remove the earlier layer's bytes:

``` dockerfile
RUN apt-get update
RUN apt-get install -y some-package
RUN apt-get remove -y some-package
```

The better approach is to avoid installing unnecessary packages or to
create and clean temporary files in the same `RUN` instruction. For
build tools, I would use a multi-stage build so they are not included in
the final runtime image.

## 11. How would you prove that a secret deleted in a later image layer may still be recoverable?

**How to think** - Deleting a secret from the final filesystem view is
not enough. - Image layers can be inspected separately. - The correct
remediation is credential rotation, not just rebuilding.

**Possible interview answer**

If a secret was copied into an image layer, deleting it in a later layer
does not guarantee that the secret is removed from the image history.
Someone with access to the image may be able to inspect or extract the
earlier layer.

For investigation, I can save the image and inspect its layers:

``` bash
docker save myapp:tag -o image.tar
mkdir image-extract
tar -xf image.tar -C image-extract
```

I would search the extracted layer contents carefully in a controlled
environment. If a real credential was exposed, I would revoke or rotate
it immediately, remove the affected image from distribution where
possible, rebuild without the secret and review registry access. The
important point is that deleting a file later is not secret remediation.

## 12. What is Docker build cache, and when is it invalidated?

**How to think** - Docker evaluates build steps in order. - A cache miss
can invalidate dependent later steps. - The instruction and its inputs
matter.

**Possible interview answer**

Docker build cache stores the results of previous build steps so
unchanged steps can be reused.

If an instruction or an input used by that instruction changes, Docker
may not be able to reuse that step's cache. Once a step is rebuilt,
later dependent steps may also need to run again.

For example, if I copy all application source before installing
dependencies, every source-code change may invalidate the dependency
installation step. I avoid this by copying dependency files first:

``` dockerfile
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
```

This way, dependency installation can be reused when only application
source code changes.

## 13. What is the Docker build context, and why is `.dockerignore` important?

**How to think** - Build context is the set of files available to the
builder. - Large contexts slow builds. - Sensitive files can
accidentally enter the context and be copied.

**Possible interview answer**

The build context is the directory or set of files supplied to the
Docker build. The builder can access files from that context when
processing `COPY` and local `ADD` instructions.

A `.dockerignore` file excludes unnecessary files from the build
context. It improves build performance and reduces the chance of
accidentally including secrets, local configuration or repository
history.

Example:

``` dockerignore
.git
.env
*.pem
*.key
__pycache__/
.pytest_cache/
node_modules/
dist/
```

I review `.dockerignore` together with the Dockerfile, especially when
the Dockerfile uses `COPY . .`.

## 14. What is the difference between an image tag and an image digest?

**How to think** - Tags are human-readable references and can be
moved. - Digests identify content. - Use digests when exact artifact
identity is important.

**Possible interview answer**

A tag such as `myapp:1.4.0` is a named reference to an image. A registry
administrator or build process may be able to move that tag to different
image content.

A digest, such as `sha256:...`, identifies specific image content. If I
deploy by digest, I know exactly which artifact I am deploying.

For production releases, I use unique tags and preferably record or
deploy the digest so that the tested artifact is the same artifact that
reaches production.

## 15. Why is the `latest` tag risky in production?

**How to think** - `latest` is not guaranteed to be the newest tested
release. - It can point to different content over time. -
Reproducibility and rollback become harder.

**Possible interview answer**

The `latest` tag is just a tag name. It does not guarantee that the
image is the newest stable or approved version.

If a pipeline pushes a new image using `latest`, a later deployment may
pull different content without a clear version change. Nodes may also
have different cached copies depending on pull behaviour.

I prefer unique release tags, commit-based tags and immutable digests.
This makes deployments traceable and rollback safer.

## 16. How do you identify which layer is making an image large?

**How to think** - Start with image size and history. - Use a
layer-inspection tool for deeper analysis. - Identify the cause before
changing the Dockerfile.

**Possible interview answer**

I first check the image size and build history:

``` bash
docker image ls
docker history --no-trunc myapp:tag
```

`docker history` shows the image's build history and the size attributed
to each layer. For more detailed filesystem analysis, I can use a tool
such as `dive`.

I look for large copied directories, package caches, compilers, build
dependencies and unnecessary artifacts. Then I optimise the Dockerfile
and compare the before-and-after sizes.

## 17. What does `docker system df` show, and how do you use it when disk space is low?

**How to think** - Measure before pruning. - Images, containers, volumes
and build cache are separate. - Volume deletion can destroy persistent
data.

**Possible interview answer**

`docker system df` shows disk usage by Docker images, containers, local
volumes and build cache. It also indicates how much space may be
reclaimable.

I use it before cleanup:

``` bash
docker system df
docker system df -v
```

Then I review unused resources and clean only what is safe:

``` bash
docker container prune
docker image prune
docker builder prune
```

I am careful with volumes because they may contain database or
application data. I do not run broad prune commands in production
without understanding what they will remove.

------------------------------------------------------------------------

# 3. Dockerfile authoring and runtime behaviour

## 18. Explain `ARG` versus `ENV`. Why should secrets not be passed through `ARG`?

**How to think** - `ARG` is primarily for build-time configuration. -
`ENV` becomes part of image configuration and is available at runtime. -
Neither is a safe secret store.

**Possible interview answer**

`ARG` defines a build-time variable that can be supplied during
`docker build`. `ENV` defines an environment variable that is stored in
the image configuration and is available when the container runs.

Example:

``` dockerfile
ARG APP_VERSION
ENV APP_MODE=production
```

I would not pass passwords or tokens through `ARG` because build
arguments may be exposed through build metadata, history or other build
records. I also avoid storing secrets in `ENV` because they can be
visible through image inspection or container configuration.

For build-time secrets, I use BuildKit secret mounts. For runtime
secrets, I use a secret manager or an orchestrator's secret mechanism.

## 19. What is the difference between exec form and shell form of `CMD` or `ENTRYPOINT`?

**How to think** - Exec form is a JSON array. - Shell form runs through
a shell. - PID 1 and signal handling are the practical differences.

**Possible interview answer**

Exec form uses a JSON array:

``` dockerfile
CMD ["python", "app.py"]
```

Shell form uses a command string:

``` dockerfile
CMD python app.py
```

The shell form normally runs through `/bin/sh -c`, which can mean the
shell becomes PID 1 and the application is a child process. This can
cause signal-handling problems if the shell does not forward signals as
expected.

I generally prefer exec form so the application receives termination
signals directly and can shut down gracefully.

## 20. Why combine `apt-get update` and `apt-get install` in one `RUN` instruction?

**How to think** - Package indexes can become stale. - Docker cache can
reuse an old update step. - Clean package lists in the same layer.

**Possible interview answer**

If `apt-get update` and `apt-get install` are in separate build steps,
Docker may reuse a cached package-index layer even when I expect package
metadata to be refreshed.

I combine them:

``` dockerfile
RUN apt-get update \
    && apt-get install -y --no-install-recommends curl ca-certificates \
    && rm -rf /var/lib/apt/lists/*
```

This ensures the package index is refreshed in the same build step as
installation and removes package-list files from that layer. I also pin
or control package versions when reproducibility is required.

## 21. What does `HEALTHCHECK` do, and what happens when it fails?

**How to think** - It records container health status. - It does not
automatically restart a container just because it becomes unhealthy. -
Orchestrators and external automation may act on health.

**Possible interview answer**

A Docker `HEALTHCHECK` runs a command periodically to determine whether
the application inside the container is healthy. Docker reports states
such as `starting`, `healthy` and `unhealthy`.

Example:

``` dockerfile
HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
  CMD curl -f http://localhost:8080/health || exit 1
```

If the check fails enough times, Docker marks the container as
unhealthy. Docker Engine does not automatically restart a container
solely because its health status becomes unhealthy. A deployment
platform or external automation may use that status to take action.

The health check should test application readiness or health, not merely
whether a process exists.

## 22. Why can a `HEALTHCHECK` using curl fail in a slim or distroless image?

**How to think** - Minimal images may not contain diagnostic tools. -
The health check command runs inside the image. - Choose a check that is
available and appropriate.

**Possible interview answer**

A slim or distroless image may not include `curl`, `wget` or even a
shell. If the health check depends on a tool that is not installed, the
health check fails even if the application is working.

I would either use an application-provided health-check binary, include
a small required tool when appropriate, or configure health checking
externally through the orchestrator. I would not add a large set of
debugging packages to the production image just for convenience.

## 23. Why should a Dockerfile use a non-root `USER`, and why can a numeric UID be useful?

**How to think** - Reduce the impact of a compromised process. - File
ownership must match the runtime user. - Numeric IDs avoid dependence on
username lookup in some environments.

**Possible interview answer**

Running as a non-root user follows the principle of least privilege. If
an attacker compromises the application, the process has fewer
permissions than a root process inside the container.

I often create or select a dedicated user and set ownership before
switching users:

``` dockerfile
WORKDIR /app
COPY --chown=10001:10001 app.jar /app/app.jar
USER 10001:10001
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

A numeric UID can be useful because some orchestrators and security
policies work directly with user IDs, and minimal images may not contain
a username database. I still need to ensure mounted files and writable
directories have compatible permissions.

## 24. Why should application logs go to stdout and stderr?

**How to think** - Container platforms collect standard output and
error. - Logs inside the container writable layer can disappear with the
container. - Central collection is easier when output is standardised.

**Possible interview answer**

I prefer applications to write logs to stdout and stderr because Docker
and container platforms can collect those streams through their logging
system.

If the application writes only to a file inside the container, logs may
be lost when the container is removed, and an additional agent or volume
setup is required to collect them.

For production, I use structured logs and centralised collection, with
suitable retention and sensitive-data masking.

------------------------------------------------------------------------

# 4. Multi-stage builds and image optimisation

## 25. What problem does a multi-stage build solve?

**How to think** - Build dependencies are not always runtime
dependencies. - Keep the compiler and build tools in an earlier stage. -
Copy only the final artifact into the runtime stage.

**Possible interview answer**

A multi-stage build separates the build environment from the runtime
environment. The first stage contains tools needed to compile or package
the application. The final stage contains only the runtime and
application artifact.

For a Java application, Maven and the JDK can be used in the build
stage, while the final stage contains a JRE and the generated JAR.

This reduces image size and attack surface because production does not
need the compiler, build cache or source files.

## 26. How does `COPY --from` work?

**How to think** - It copies files from another build stage or image. -
A named stage makes the Dockerfile easier to understand. - Only the
required output should be copied.

**Possible interview answer**

`COPY --from` copies files from a previous build stage or another image
into the current stage.

Example:

``` dockerfile
FROM maven:3.9-eclipse-temurin-17 AS build
WORKDIR /src
COPY . .
RUN mvn -DskipTests package

FROM eclipse-temurin:17-jre
WORKDIR /app
COPY --from=build /src/target/app.jar /app/app.jar
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

The final stage receives the JAR but not the Maven installation or the
complete build environment.

## 27. Why is multi-stage building better than installing and then removing build tools?

**How to think** - Removing a file in a later layer does not remove
earlier layer bytes. - Multi-stage builds leave build-stage layers out
of the final image. - This also reduces the runtime attack surface.

**Possible interview answer**

If I install a compiler in one layer and remove it in a later layer, the
compiler's bytes may still exist in the earlier image layer. The final
visible filesystem may not contain it, but the image can still be large.

With a multi-stage build, I create the compiler and build dependencies
in one stage, then copy only the required output into a separate final
stage. The build-stage layers are not part of the final image.

## 28. What are the trade-offs between full, slim, Alpine and distroless images?

**How to think** - Compare size, compatibility, debugging and available
packages. - Do not select only by image size. - Test native
dependencies.

**Possible interview answer**

-   **Full images** usually contain more operating-system packages and
    tools, making compatibility and debugging easier, but they are
    larger.
-   **Slim images** remove many unnecessary packages while keeping a
    conventional distribution base. They are often a practical balance.
-   **Alpine images** are small and use musl libc rather than glibc.
    Some native application dependencies or prebuilt wheels may not be
    compatible, and packages may need to be compiled.
-   **Distroless images** contain only the application runtime and its
    dependencies, without a normal shell or package manager. They reduce
    the available attack surface but make interactive debugging harder.

I select the image based on compatibility, support, security and
operational needs, then measure the final result.

## 29. What is the risk of using Alpine for a Python application?

**How to think** - Alpine uses musl libc. - Many prebuilt Python wheels
target glibc-based distributions. - Source compilation can increase
build time and complexity.

**Possible interview answer**

Alpine uses musl libc, while many Python binary wheels are built for
glibc-based distributions and follow manylinux compatibility rules. Some
dependencies may not have a compatible wheel for Alpine.

As a result, pip may compile packages from source, which can require
compilers and development libraries. This can increase build time and
introduce compatibility issues.

I would test all native dependencies before choosing Alpine. A Python
slim image can be a better operational choice even if it is somewhat
larger.

## 30. What is a distroless image, and what do you lose by using one?

**How to think** - Minimal runtime contents. - No normal shell or
package manager. - Debug using external or temporary tooling.

**Possible interview answer**

A distroless image contains the application and the runtime libraries it
needs, without a conventional operating-system userland, shell or
package manager.

It can reduce the number of packages available to an attacker and reduce
image size. The trade-off is that normal interactive debugging commands
may not be available inside the container.

I would rely on application logs, metrics and traces, and use a separate
debug image or ephemeral debug container when deeper inspection is
required.

## 31. How do you debug a distroless container that has no shell?

**How to think** - Do not assume you can install tools inside the
running image. - Use logs, inspect and runtime metadata first. - Use a
debug image or orchestrator-supported ephemeral debugging.

**Possible interview answer**

I would first inspect the container state, logs, exit code, environment
configuration and resource usage:

``` bash
docker ps -a
docker logs <container>
docker inspect <container>
docker stats
```

If I need tools such as a shell, `ps` or network utilities, I would use
a separate debug image with the same network or process context where
supported. In Kubernetes, an ephemeral debug container can be used with
`kubectl debug`.

I keep the production image minimal and avoid adding debugging tools
permanently just to troubleshoot one incident.

## 32. How do you build an image for a different CPU architecture?

**How to think** - Use Buildx and specify target platforms. - Understand
native versus emulated builds. - Verify that dependencies support the
target architecture.

**Possible interview answer**

I can use Docker Buildx to build for one or more target platforms:

``` bash
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t myrepo/myapp:1.0 \
  --push .
```

Buildx can create a multi-platform manifest so the registry can serve
the correct image variant to each architecture. Depending on the build,
I may use native builder nodes or emulation.

I would verify that base images and application dependencies support
both architectures and test the image on the target platform.

## 33. What happens if you run an arm64 image on an amd64 node?

**How to think** - The CPU architecture must match unless emulation is
configured. - An incompatible executable can produce
`exec format error`. - Multi-platform images solve this when correctly
published.

**Possible interview answer**

If the image contains binaries built only for arm64 and the host is
amd64, the container may fail with an `exec format error`, unless a
suitable emulation layer is configured.

I would inspect the image architecture:

``` bash
docker image inspect myapp:tag --format '{{.Architecture}}'
```

Then I would build and publish a multi-platform image with Buildx or
build a separate image for the target architecture. I would verify the
architecture selected by the registry and runtime.

------------------------------------------------------------------------

# 5. Networking

## 34. What is the difference between the default bridge and a user-defined bridge network?

**How to think** - Both are single-host bridge networks. - User-defined
bridge provides better isolation and name resolution. - Prefer
user-defined networks for application containers.

**Possible interview answer**

The default bridge network is created automatically by Docker.
Containers on it can communicate using IP addresses, but automatic
name-based DNS discovery is limited compared with user-defined bridge
networks.

A user-defined bridge network provides automatic DNS resolution by
container name or network alias and gives better control over which
containers are connected.

Example:

``` bash
docker network create app-net
docker run -d --name api --network app-net my-api:1.0
docker run -d --name frontend --network app-net my-frontend:1.0
```

The frontend can resolve the API using the container name `api`.

## 35. How does one container reach another by name?

**How to think** - Containers need to share a suitable user-defined
network. - Docker provides embedded DNS for service/container
discovery. - The application must listen on the correct port and
interface.

**Possible interview answer**

On a user-defined bridge network, Docker provides embedded DNS so
containers can resolve other connected containers by name or network
alias.

For example, if the API container is named `api`, another container on
the same network can connect to `http://api:8080`.

I would verify that both containers are attached to the same network,
that DNS resolution works and that the application is listening on the
expected port.

## 36. Can two containers both listen on port 8080?

**How to think** - Each container normally has its own network
namespace. - The same internal port can be used by different
containers. - Host port publishing must avoid conflicts.

**Possible interview answer**

Yes. Containers normally have separate network namespaces, so two
containers can both listen on their own internal port 8080.

The conflict can happen when I try to publish both containers to the
same host IP and host port. For example, two containers cannot both bind
host port 8080 on the same address at the same time.

I can publish them on different host ports or put them behind a reverse
proxy or load balancer.

## 37. What does `-p` do, and what do the two port numbers mean?

**How to think** - The first is the host port. - The second is the
container port. - The application must be listening inside the
container.

**Possible interview answer**

The `-p` option publishes a container port on the host:

``` bash
docker run -d -p 8080:80 nginx:stable
```

Here, host port 8080 forwards traffic to port 80 inside the container.
The host port can be different from the container port.

`EXPOSE` in a Dockerfile does not publish a port. The application also
needs to listen on the correct container interface and port.

## 38. What does host network mode do, and what do you give up?

**How to think** - Container shares host network namespace. - Separate
network isolation is lost. - Port conflicts and platform differences
matter.

**Possible interview answer**

With host networking, the container shares the host's network namespace
rather than receiving a separate container network stack in the normal
way.

This can reduce network overhead for some use cases, but it reduces
network isolation. The container can use host ports directly, so port
conflicts can occur. It also means normal port publishing with `-p` is
not used in the same way.

I would use host networking only when there is a clear requirement and
the security implications are understood.

## 39. A container can access the internet, but external systems cannot reach it. Why?

**How to think** - Outbound NAT does not automatically provide inbound
access. - Check port publishing, bind address and firewall. - `EXPOSE`
is not enough.

**Possible interview answer**

Docker bridge networking commonly allows outbound traffic through host
networking and NAT. That does not automatically make the container
reachable from outside the host.

I would check whether the port is published:

``` bash
docker port <container>
docker inspect <container>
```

Then I would confirm the application listens on `0.0.0.0` inside the
container and check host firewall rules, cloud security groups and
routing. If the application is only bound to `127.0.0.1` inside the
container, external traffic may not reach it.

## 40. How can a container reach a service running on the host machine?

**How to think** - The host address depends on platform and Docker
setup. - `host.docker.internal` is supported in common Docker Desktop
environments. - On Linux, configure host-gateway mapping where
appropriate.

**Possible interview answer**

The approach depends on the operating system and Docker configuration.
Docker Desktop commonly provides the hostname `host.docker.internal`.

On Linux, I can often add:

``` bash
docker run --add-host=host.docker.internal:host-gateway myapp:1.0
```

Then the container can use `host.docker.internal` to reach a service on
the host, provided the service is listening on an address reachable from
the container and the host firewall allows it.

------------------------------------------------------------------------

# 6. Storage and data

## 41. What happens to data written inside a container when the container is removed?

**How to think** - Data in the container writable layer is tied to that
container. - Volumes and bind mounts have a separate lifecycle. -
Explain the difference between remove and stop.

**Possible interview answer**

Data written to the container's writable layer remains while that
container exists, including when it is stopped. When the container is
removed, that writable-layer data is removed with it.

Data stored in a named volume or bind mount is stored outside the
container's writable layer and can survive container removal.

For important data such as database files, I use persistent storage and
a tested backup and restore process.

## 42. What is the difference between a named volume and a bind mount?

**How to think** - Docker manages named volumes. - Bind mounts use a
specific host path. - Consider portability, permissions and backup.

**Possible interview answer**

A named volume is managed by Docker and is useful for persistent
application data:

``` bash
docker volume create app-data
docker run -v app-data:/var/lib/app myapp:1.0
```

A bind mount maps a specific host path into the container:

``` bash
docker run -v /opt/app/config:/app/config:ro myapp:1.0
```

I use named volumes for data that Docker should manage and bind mounts
for development files or host-managed configuration. Both require
permission management and backups.

## 43. When would you use a tmpfs mount?

**How to think** - Temporary data should not be persisted to the
container writable layer. - tmpfs is memory-backed and host-managed. -
It is useful for scratch data and some sensitive temporary files.

**Possible interview answer**

I use tmpfs when a container needs temporary writable storage that
should not be persisted as normal container filesystem data. It is
useful for temporary files, caches or sensitive scratch data.

Example:

``` bash
docker run --tmpfs /tmp:rw,noexec,nosuid,size=64m myapp:1.0
```

The data is not durable and is lost when the container stops or the host
loses the relevant memory state. I would not use tmpfs for data that
must survive restarts.

## 44. What is the risk of mounting the Docker socket inside a container?

**How to think** - The socket gives access to the Docker daemon API. -
Daemon access is highly privileged. - A compromised container may
control other containers or the host.

**Possible interview answer**

Mounting `/var/run/docker.sock` into a container is dangerous because
the container can communicate with the Docker daemon. A process with
unrestricted daemon access can often create privileged containers, mount
host paths or otherwise gain control over the host.

I would avoid mounting the Docker socket unless absolutely necessary.
For CI builds, I would consider alternatives such as a remote BuildKit
builder, rootless BuildKit or another isolated image-building service.
If socket access is unavoidable, I would tightly restrict who can access
the container and the daemon.

------------------------------------------------------------------------

# 7. Security and image hardening

## 45. Why is running a container as root a security concern?

**How to think** - Container root is not automatically host root, but it
is still powerful. - Misconfiguration and kernel vulnerabilities can
increase impact. - Combine non-root with other controls.

**Possible interview answer**

Running as root gives the application broad privileges inside the
container. Although container root is normally constrained by namespaces
and other kernel controls, a container escape vulnerability or excessive
privileges can increase the impact on the host.

I prefer a dedicated non-root user, drop unnecessary capabilities, avoid
privileged mode, use seccomp and AppArmor or SELinux where available,
and apply resource limits. Non-root is one layer of defence, not a
complete security boundary.

## 46. What does a read-only root filesystem do, and what can break?

**How to think** - Prevent writes to the container root filesystem. -
Applications may need writable temporary or runtime directories. -
Provide explicit writable mounts only where required.

**Possible interview answer**

A read-only root filesystem prevents processes in the container from
modifying the container's root filesystem. This reduces persistence
opportunities if the application is compromised and makes runtime
behaviour more predictable.

However, applications may need to write temporary files, caches, PID
files or application data. I would identify those paths and provide
narrowly scoped writable volumes or tmpfs mounts.

Example:

``` bash
docker run --read-only \
  --tmpfs /tmp:rw,noexec,nosuid,size=64m \
  myapp:1.0
```

I would test the application with the read-only setting before enabling
it in production.

## 47. What are Linux capabilities, and why would you drop unnecessary capabilities?

**How to think** - Capabilities divide traditional root privileges into
smaller units. - Containers do not usually need every capability. -
Start with least privilege and add only a justified capability.

**Possible interview answer**

Linux capabilities split the privileges traditionally associated with
root into smaller permissions. A container may receive a default set of
capabilities, but many applications do not need all of them.

I can drop all capabilities and add back only those the application
requires:

``` bash
docker run --cap-drop=ALL --cap-add=NET_BIND_SERVICE myapp:1.0
```

This reduces the permissions available to a compromised process. I would
test the application because some workloads may genuinely require
specific capabilities.

## 48. What does `no-new-privileges` prevent?

**How to think** - Prevent gaining additional privileges through exec. -
Consider setuid/setgid binaries. - It complements, rather than replaces,
non-root execution.

**Possible interview answer**

The `no-new-privileges` security option prevents a process from gaining
additional privileges through mechanisms such as setuid or setgid
executables when it executes another program.

I can enable it with:

``` bash
docker run --security-opt no-new-privileges:true myapp:1.0
```

It is a useful hardening control, especially together with non-root
execution and reduced capabilities.

## 49. Why is `--privileged` dangerous?

**How to think** - It grants much broader host-related access than a
normal container. - It weakens isolation and expands the impact of
compromise. - Prefer specific capabilities and device access.

**Possible interview answer**

The `--privileged` flag gives a container extensive permissions and
device access and relaxes several of Docker's normal security
restrictions. It can significantly weaken isolation between the
container and host.

Instead of using privileged mode, I would identify the exact requirement
and grant only the required capability, device or mount. I would use
privileged mode only for a carefully reviewed use case, such as certain
low-level system workloads.

## 50. Why should CPU and memory limits be configured?

**How to think** - Prevent noisy-neighbour behaviour. - Protect host
stability. - Limits need to be based on measured workload behaviour.

**Possible interview answer**

Without resource limits, one container can consume a large amount of CPU
or memory and affect other workloads on the same host.

I would configure CPU and memory limits based on load testing and
monitoring:

``` bash
docker run -d \
  --cpus="1.5" \
  --memory="512m" \
  --memory-swap="512m" \
  myapp:1.0
```

If a container exceeds its memory limit, it may be killed by the OOM
killer. I would monitor usage and tune limits rather than choosing
arbitrary values.

## 51. What is the difference between an OS package vulnerability and an application dependency vulnerability?

**How to think** - OS packages come from the base image distribution. -
Application dependencies come from language package ecosystems. -
Remediation paths are different.

**Possible interview answer**

An OS package vulnerability affects packages installed in the base
image, such as OpenSSL, curl or system libraries. These are normally
fixed by updating the relevant operating-system package or moving to a
patched base image.

An application dependency vulnerability affects libraries used by the
application, such as Maven, npm or Python packages. These are normally
fixed by upgrading the dependency and rebuilding the application.

A scanner can report both types, so I need to identify the affected
package and its origin before deciding how to remediate it.

## 52. What does Trivy inspect when scanning a container image?

**How to think** - It identifies installed packages and dependencies. -
It compares inventory against vulnerability databases. - It can scan
more than OS packages.

**Possible interview answer**

Trivy analyses the image filesystem and metadata to identify installed
operating-system packages and supported application dependencies. It
builds an inventory and compares package versions with vulnerability
information from its databases.

Depending on the scan configuration, Trivy can also detect
misconfigurations, secrets and other security issues.

I use the report to identify the affected package, installed version,
fixed version and severity. I do not assume every finding is in my
application code; many can come from the base image.

## 53. Why can moving from a full base image to a slim image reduce the CVE count without fixing a vulnerability?

**How to think** - The package may no longer be present. - Fewer
installed packages mean fewer packages to scan. - Absence is not the
same as patching.

**Possible interview answer**

A full base image contains more operating-system packages and tools. A
slim image removes packages that are not required by the runtime.

If a vulnerable package is not present in the slim image, the scanner
may no longer report that package. This reduces the number of findings,
but it does not mean the vulnerability was patched.

I still verify application functionality, compatibility and the security
of the remaining packages.

## 54. What is an SBOM, and why is it useful?

**How to think** - SBOM means Software Bill of Materials. - It records
components and versions in an artifact. - It helps identify exposure
when new vulnerabilities are published.

**Possible interview answer**

An SBOM is a Software Bill of Materials. It is an inventory of software
components, libraries and versions included in an application or image.

It helps organisations understand what is inside an artifact. If a new
vulnerability is announced, teams can search their SBOMs to identify
which applications contain the affected component.

I would generate an SBOM as part of CI/CD and store it alongside the
image and build metadata.

## 55. Why is scanning only at build time insufficient?

**How to think** - Vulnerability databases change after an image is
built. - A previously clean image can become vulnerable. - Combine
build-time and continuous scanning.

**Possible interview answer**

A build-time scan checks the image against the vulnerability information
available at that time. New vulnerabilities may be published later, even
when the image itself has not changed.

I would scan during CI, periodically rescan images stored in the
registry, monitor new CVEs and rebuild affected images using patched
base images or dependencies. I would also maintain an inventory of
deployed image digests so I know which workloads need attention.

## 56. What is the shared-kernel risk with containers, and what can you use if stronger isolation is required?

**How to think** - Containers share the host kernel. - Kernel
vulnerabilities can affect the isolation boundary. - Consider stronger
isolation technologies.

**Possible interview answer**

Containers share the host operating-system kernel. If a serious kernel
vulnerability allows an attacker to escape a container, the host and
other workloads may be affected.

For workloads that need stronger isolation, I would consider sandboxed
container runtimes such as gVisor or Kata Containers, or microVM-based
approaches such as Firecracker, depending on the platform and
compatibility requirements.

I would also keep the host kernel patched, minimise privileges and
isolate workloads by trust level.

## 57. What should you do if a credential was committed into an image and later deleted?

**How to think** - Assume the credential may still be recoverable. -
Rotate first. - Rebuild and clean distribution history. - Investigate
exposure.

**Possible interview answer**

I would treat the credential as compromised. Deleting the file in a
later image layer does not guarantee that the secret is removed from
earlier layers.

My steps would be: 1. Revoke or rotate the exposed credential
immediately. 2. Identify where the image was pushed or shared. 3.
Rebuild the image without the secret. 4. Remove affected tags or images
from the registry where possible, while recognising that copies may
already exist. 5. Review access logs and determine whether the
credential may have been used. 6. Add secret scanning and build controls
to prevent recurrence.

Secrets should be injected at runtime through a secret manager or secure
deployment mechanism.

## 58. What is image signing, and what does it protect against?

**How to think** - Signing helps establish image authenticity and
integrity. - Verification checks that the artifact comes from a trusted
identity. - Signing does not prove the image is vulnerability-free.

**Possible interview answer**

Image signing allows a publisher to sign an image or its digest. A
deployment or verification process can check the signature and confirm
that the image was published by an expected trusted identity and has not
been substituted.

Tools such as cosign from the Sigstore ecosystem can support image
signing and verification.

Signing does not mean the image is secure or free of vulnerabilities. I
would combine signing with vulnerability scanning, SBOMs, provenance and
registry access controls.

## 59. What is tag immutability in a container registry?

**How to think** - Prevent an existing tag from being overwritten. -
Improve traceability and reproducibility. - Still prefer digest-based
deployment for exact identity.

**Possible interview answer**

Tag immutability is a registry setting that prevents an existing image
tag from being overwritten with different image content.

It helps prevent accidental or unauthorised replacement of an image
under a tag that a deployment already uses. I would enable immutable
tags for release repositories and use image digests for the strongest
reference to exact content.

------------------------------------------------------------------------

# 8. Registries and image distribution

## 60. What is the difference between `docker save` and `docker push`?

**How to think** - `save` exports an image archive. - `push` uploads an
image to a registry. - Mention the matching import command.

**Possible interview answer**

`docker save` exports an image and its layers into a tar archive:

``` bash
docker save myapp:1.0 -o myapp.tar
```

That archive can be transferred to another machine and imported with:

``` bash
docker load -i myapp.tar
```

`docker push` uploads an image to a container registry:

``` bash
docker push registry.example.com/team/myapp:1.0
```

I use save/load for offline transfer or controlled environments. I use a
registry for normal CI/CD distribution.

## 61. What happens when you push an image whose base layers already exist in the registry?

**How to think** - Registries store content-addressed layers. - Existing
blobs can be reused. - Only missing content needs to be uploaded.

**Possible interview answer**

Docker images use content-addressed layers. When I push an image, the
registry can identify layers it already has by their digest.

If a layer already exists, Docker does not need to upload the same layer
content again. It uploads the missing layers and the image manifest or
index information needed to reference them.

This saves bandwidth and storage and makes pushes more efficient when
images share common base layers.

## 62. How does authentication to Amazon ECR work?

**How to think** - AWS identity authenticates the user or workload. -
ECR provides a temporary registry login token. - Prefer IAM roles over
static AWS keys.

**Possible interview answer**

For Amazon ECR, the user or CI workload first authenticates to AWS using
an IAM identity, ideally a role with only the required permissions.

Then it obtains a temporary registry password and logs in to ECR:

``` bash
aws ecr get-login-password --region eu-west-1 \
  | docker login \
      --username AWS \
      --password-stdin <account-id>.dkr.ecr.eu-west-1.amazonaws.com
```

The token is temporary. In CI/CD, I prefer OIDC role assumption or an
attached workload role instead of storing long-lived AWS access keys.

## 63. What is an image lifecycle policy, and why is it needed?

**How to think** - Registries accumulate old and untagged images. -
Retain releases needed for rollback and compliance. - Expire only images
that are safe to remove.

**Possible interview answer**

An image lifecycle policy automatically expires or removes images based
on rules such as age, tag pattern or the number of recent images to
retain.

It helps control registry storage costs and removes old artifacts that
are no longer needed. I would design the policy to preserve production
releases, rollback versions and images required for audit or compliance.
I would test the policy before enabling deletion.

## 64. Why should production deployments reference an image digest rather than only a tag?

**How to think** - Tags can move. - Digests identify exact image
content. - The same artifact should be tested and deployed.

**Possible interview answer**

A tag is a mutable name, while a digest identifies specific image
content. If a deployment references only a tag, the tag could point to
different content later.

Using a digest ensures that the deployment uses the exact artifact that
was tested and approved. In CI/CD, I would build once, scan and test the
image, then promote the same digest through environments.

------------------------------------------------------------------------

# 9. Troubleshooting scenarios

## 65. A container exits immediately after `docker run`. How do you investigate?

**How to think** - Check the exit status and logs first. - Validate the
startup command and runtime configuration. - Check permissions,
dependencies and resource events.

**Possible interview answer**

I would start with:

``` bash
docker ps -a
docker logs <container>
docker inspect <container>
```

I would check the exit code, error output, configured command and
entrypoint. Then I would verify required environment variables, mounted
files, permissions and dependency connectivity.

I would also check whether the main process is exiting normally, whether
the application is running in the background and whether it was killed
due to resource pressure. After identifying the root cause, I would fix
the configuration or image and recreate the container.

## 66. `docker logs` shows nothing. What could be wrong?

**How to think** - The app may log to a file instead of stdout/stderr. -
Output may be buffered. - Check the logging driver and application
startup.

**Possible interview answer**

There are several possibilities:

-   The application writes logs to a file inside the container rather
    than stdout or stderr.
-   The application buffers output, so logs are not flushed immediately.
-   The container may not have produced any output.
-   The configured logging driver or log collection path may have an
    issue.

For Python, I can enable unbuffered output:

``` dockerfile
ENV PYTHONUNBUFFERED=1
```

I would also check the application logging configuration and Docker
logging driver:

``` bash
docker inspect <container> --format '{{.HostConfig.LogConfig.Type}}'
```

## 67. A normal user gets `permission denied` when running Docker commands. What do you check?

**How to think** - Check access to the Docker daemon socket. - Explain
the docker group security implications. - Do not blindly change socket
permissions.

**Possible interview answer**

I would check whether the Docker daemon is running and inspect the
socket permissions:

``` bash
sudo systemctl status docker
ls -l /var/run/docker.sock
id
```

On many Linux installations, access is controlled through the `docker`
group. A user can be added to that group, but membership effectively
grants powerful control over the Docker daemon and can provide
root-equivalent access to the host.

After group membership changes, the user may need to start a new login
session. I would not use `chmod 666` on the Docker socket because that
would allow all local users to access the daemon.

## 68. An application works with `docker run` but cannot connect to itself inside the container. What do you check?

**How to think** - Check which interface the app binds to. - `127.0.0.1`
is container-local. - Other containers need the service to listen on an
address reachable through the container network.

**Possible interview answer**

I would check the application's bind address. If the application listens
only on `127.0.0.1`, it accepts connections only through the container's
loopback interface.

For communication from other containers or through a published port, the
application normally needs to listen on `0.0.0.0` inside the container.

I would verify the listening socket and test connectivity from inside
the container and from another container on the same network.

## 69. Two containers on the same host cannot resolve each other by name. What do you check?

**How to think** - Check network membership. - Check default bridge
versus user-defined bridge. - Check aliases and DNS configuration.

**Possible interview answer**

I would check whether both containers are attached to the same
user-defined network:

``` bash
docker network ls
docker network inspect app-net
docker inspect <container>
```

Automatic container-name DNS resolution is supported on user-defined
bridge networks. If the containers are only on the default bridge, name
resolution may not work as expected.

I would connect both containers to a user-defined network and test name
resolution again.

## 70. A Docker build is slow and transfers a huge context at the beginning. What do you fix?

**How to think** - The context is too large. - Exclude unnecessary
files. - Keep the build context focused.

**Possible interview answer**

I would inspect the directory passed to `docker build` and add or
correct `.dockerignore`.

For example:

``` dockerignore
.git
node_modules/
.venv/
__pycache__/
*.log
.env
build/
dist/
```

I would also check whether the pipeline is building from the repository
root when a smaller application directory could be used. A smaller
context reduces transfer time and avoids accidentally sending
credentials or local files to the builder.

## 71. A container works as root but crashes after adding `USER`. What do you investigate?

**How to think** - The process may not have permission to read or write
required paths. - Check copied-file ownership, mounted volumes and
runtime directories. - Use `COPY --chown` or explicit ownership changes.

**Possible interview answer**

I would inspect the application logs and identify which file or
directory operation is failing. The application may need permission to
read its JAR or configuration, or write to a log, cache or temporary
directory.

I would set file ownership during the build:

``` dockerfile
COPY --chown=10001:10001 app.jar /app/app.jar
USER 10001:10001
```

I would also check host bind-mount permissions because ownership inside
the image does not automatically change ownership of host-mounted files.

## 72. A container crashes when you enable `--read-only`. How do you fix it?

**How to think** - Find the path the application tries to write to. - Do
not make the whole root filesystem writable again without
investigation. - Add narrow writable mounts.

**Possible interview answer**

I would inspect the application logs to identify which path requires
write access. Common paths include `/tmp`, cache directories, upload
directories or application-generated files.

Then I would provide writable storage only for those paths, for example:

``` bash
docker run --read-only \
  --tmpfs /tmp:rw,noexec,nosuid,size=64m \
  myapp:1.0
```

If the data must persist, I would use a named volume or bind mount
instead of tmpfs. I would retest the application with the root
filesystem remaining read-only.

## 73. An image works on your laptop but fails on a server with `exec format error`. What is the likely cause?

**How to think** - Compare CPU architectures. - Inspect the image
platform and binary architecture. - Build the correct platform or a
multi-platform manifest.

**Possible interview answer**

A common cause is an architecture mismatch. For example, the image may
contain an arm64 executable but the server is amd64.

I would inspect the image architecture:

``` bash
docker image inspect myapp:tag --format '{{.Os}}/{{.Architecture}}'
```

Then I would rebuild for the server's architecture or publish a
multi-platform image using Buildx. I would also check whether the
entrypoint script has a valid interpreter and line endings, because
those can cause related startup errors.

## 74. A Docker host disk is full. What is your cleanup approach?

**How to think** - Check filesystem and Docker usage. - Identify whether
logs, images, volumes or build cache are responsible. - Protect
persistent data.

**Possible interview answer**

I would first check host disk usage and Docker's breakdown:

``` bash
df -h
df -i
docker system df
docker system df -v
```

Then I would inspect large images, stopped containers, unused networks,
build cache and log files. I would remove only confirmed-unused
resources.

For example:

``` bash
docker container prune
docker image prune
docker builder prune
```

I would not delete volumes blindly because they may contain important
application or database data. I would also review log rotation so
container logs do not fill the disk again.

## 75. A container exits with code 137. What does it mean?

**How to think** - 137 commonly means the process received SIGKILL. -
OOM is a common cause, but not the only one. - Confirm with events,
state and host metrics.

**Possible interview answer**

Exit code 137 commonly represents termination by signal 9, `SIGKILL`. A
frequent cause is that the container exceeded its memory limit and was
killed by the OOM killer, but I would not assume that without evidence.

I would inspect:

``` bash
docker inspect <container>
docker stats
journalctl -k
```

I would check the container's OOMKilled state, memory limit, host memory
pressure and application usage. If it is an OOM issue, I would
investigate a leak or workload spike and tune the application or memory
limit based on measurements.

## 76. A container is running but the application is hung. What does Docker do?

**How to think** - Running state is not the same as application
health. - A health check can mark it unhealthy. - Docker does not
automatically restart it only because it is unhealthy.

**Possible interview answer**

Docker can report the container as running even if the application is
hung or unable to serve requests. A health check can detect the issue
and mark the container as unhealthy.

However, Docker Engine does not automatically restart a container just
because the health check fails. I would use health checks with an
orchestrator or external automation that can remove unhealthy instances
from traffic or replace them.

I would also investigate application logs, thread or process state,
resource usage and dependency health.

## 77. How do you find what changed in a container filesystem after it started?

**How to think** - `docker diff` compares the container writable layer
with the image. - It does not replace application-level tracing. - Use
it to identify unexpected writes.

**Possible interview answer**

I use:

``` bash
docker diff <container>
```

It lists files and directories that were added, changed or deleted in
the container's writable layer compared with the original image.

This can help identify unexpected runtime writes or configuration
changes. It does not show the contents of every file or changes made
inside mounted volumes, so I use it alongside logs and other inspection
tools.

------------------------------------------------------------------------

# 10. Docker Compose and operational boundaries

## 78. What problem does Docker Compose solve?

**How to think** - Multiple related containers are described together. -
Configuration is declarative and repeatable. - Compose is useful for
local development and suitable single-host workflows.

**Possible interview answer**

Docker Compose lets me define a multi-container application in a YAML
file. I can describe services, networks, volumes, environment variables,
health checks and build configuration together.

Instead of running many separate `docker run` commands, I can start the
application with:

``` bash
docker compose up -d
```

This makes local development and testing more repeatable. Compose is not
a full multi-host orchestrator like Kubernetes.

## 79. What does `depends_on` guarantee, and what does it not guarantee?

**How to think** - Basic `depends_on` controls startup order. -
Readiness needs a health check and a suitable condition. - Applications
should still handle temporary dependency failures.

**Possible interview answer**

Basic `depends_on` controls the order in which Compose starts services.
It does not automatically guarantee that a dependency is ready to accept
application requests.

With a health check, I can use a readiness condition:

``` yaml
depends_on:
  db:
    condition: service_healthy
```

Even then, the application should implement retries and handle temporary
database or network failures because dependencies can become unavailable
after startup.

## 80. Can Docker Compose perform a zero-downtime rolling update?

**How to think** - Compose is mainly a single-host application tool. -
It does not provide the same rollout controller as Kubernetes. - Explain
what is needed for safe replacement.

**Possible interview answer**

Docker Compose does not provide a general Kubernetes-style rolling
update controller with health-based rollout management and automatic
traffic shifting.

When Compose recreates a service, there may be an interruption depending
on the application and deployment setup. For higher availability, I
would use an orchestrator or a deployment architecture with multiple
instances behind a load balancer and a controlled replacement process.

## 81. What are Docker restart policies?

**How to think** - Know the four common policies. - Explain the
difference between `always` and `unless-stopped`. - Restart policies do
not fix application defects.

**Possible interview answer**

Docker supports these common restart policies:

-   `no`: Do not automatically restart the container. This is the
    default.
-   `on-failure`: Restart when the container exits with a non-zero
    status, optionally with a retry limit.
-   `always`: Restart the container when it exits, and restart it when
    the daemon starts.
-   `unless-stopped`: Similar to `always`, but a container explicitly
    stopped by an operator remains stopped when the daemon restarts.

Example:

``` bash
docker run -d --restart unless-stopped --name api myapp:1.0
```

Restart policies improve recovery from process or daemon restarts, but
they do not replace root-cause analysis or application health
management.

## 82. Does a failed `HEALTHCHECK` trigger a Docker restart policy?

**How to think** - Health status and process exit status are
different. - Restart policies react to container exit, not merely
unhealthy status. - External orchestration can take action on health.

**Possible interview answer**

No. A failed health check marks the container as unhealthy, but Docker's
restart policy is based on the container process exiting. An unhealthy
container can continue running.

If I need unhealthy containers to be removed from traffic or replaced, I
would use an orchestrator or external automation that understands health
status.

## 83. What does Docker not provide when a container crashes or a host fails?

**How to think** - A restart policy is local to the Docker host. -
Docker Engine is not a multi-host scheduler. - Host recovery, persistent
storage and failover need additional systems.

**Possible interview answer**

Docker restart policies can restart containers on the same host when the
process exits or the daemon restarts. They do not automatically move a
container to another host if the Docker host itself fails.

For multi-host scheduling, service discovery, desired-state
reconciliation and automatic failover, I would use an orchestrator such
as Kubernetes or Docker Swarm. I would also design persistent storage,
backups and load balancing separately.

## 84. What is a reconciliation loop, and why does it matter in orchestration?

**How to think** - Desired state is compared with actual state. - The
controller repeatedly works to close the gap. - Distinguish a simple
Docker container from an orchestrated workload.

**Possible interview answer**

A reconciliation loop continuously compares the desired state with the
actual state and takes action when they differ.

For example, if I want three replicas of an application and one fails,
an orchestrator can detect that only two are running and create another
one.

A single Docker Engine can run and restart containers, but it does not
provide the same cluster-wide desired-state control and scheduling model
as Kubernetes. This is one reason orchestration is useful for larger
environments.

------------------------------------------------------------------------

# 11. Scenario-based and project-level questions

## 85. A developer says the application works locally but fails in production, even though both use the same image. What do you investigate?

**How to think** - Verify that the image digest is actually the same. -
Compare runtime configuration and environment. - Check architecture,
mounts, network, permissions and resources.

**Possible interview answer**

First, I would verify that both environments are running the exact same
image digest, not just the same tag.

Then I would compare: - Environment variables and secret injection. -
CPU architecture and operating-system compatibility. - Mounted
configuration files and volumes. - File ownership and runtime user. -
DNS, network routes, firewall and dependency connectivity. - CPU and
memory limits. - External service endpoints and certificates.

I would inspect production logs and container events, then reproduce the
production configuration in a safe test environment without copying
production secrets. This helps identify whether the problem is in the
image or the runtime environment.

## 86. A CI build takes eleven minutes and most of the time is spent installing Python dependencies. Source code changes frequently, but dependencies rarely change. What do you change?

**How to think** - Make dependency installation cacheable. - Copy
dependency manifests before source code. - Use a stable dependency lock
file and cache where appropriate.

**Possible interview answer**

I would review the Dockerfile instruction order. If source code is
copied before dependencies are installed, every code change can
invalidate the dependency-installation layer.

I would change it to:

``` dockerfile
FROM python:3.12-slim
WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .
CMD ["python", "app.py"]
```

Now the dependency layer can be reused when only application code
changes. I would also use a lock file or pinned dependency versions,
keep the build context small with `.dockerignore`, and measure build
time before and after.

## 87. A security audit finds 180 high-severity CVEs in an image, but the application has only two dependencies. How do you explain and fix it?

**How to think** - The scanner checks the whole image, not only
application dependencies. - Base-image OS packages may account for most
findings. - Prioritise by package, fix availability and exploitability.

**Possible interview answer**

The vulnerability count may include operating-system packages from the
base image, not just the application's two dependencies. A full base
image may contain many packages that the application does not need.

I would inspect the Trivy report and group findings by package, source,
severity and fixed version. Then I would: 1. Update to a patched base
image. 2. Move to a suitable slim or minimal image if compatible. 3.
Remove unnecessary packages. 4. Update vulnerable application
dependencies. 5. Rebuild and scan again. 6. Test the image to ensure the
application still works.

I would not simply switch to a smaller image to hide findings. I would
verify whether packages were removed or vulnerabilities were actually
fixed.

## 88. A colleague suggests installing a compiler and then deleting it in the final Dockerfile instruction to reduce image size. What do you tell them?

**How to think** - Image layers are immutable. - Deleting in a later
layer does not remove earlier bytes. - Use multi-stage builds.

**Possible interview answer**

I would explain that deleting the compiler in a later layer does not
remove the compiler bytes from the earlier layer. The final filesystem
may not show the compiler, but the image can still contain the data and
remain large.

I would use a multi-stage build. The first stage contains the compiler
and build tools. The final stage copies only the compiled application or
runtime artifact. This keeps build dependencies out of the production
image.

## 89. Your team wants to store the database password in the Dockerfile. Give reasons not to and an alternative.

**How to think** - Dockerfile instructions can be inspected. - Image
layers and build metadata can retain secrets. - Images are copied to
registries and other environments.

**Possible interview answer**

I would not store a database password in a Dockerfile because: 1. It can
become part of image configuration or build history. 2. Anyone with
access to the image may be able to inspect or recover it. 3. The image
may be pushed to a registry and shared across environments, spreading
the credential.

I would inject the password at runtime through a secret manager, such as
AWS Secrets Manager, or a suitable orchestrator secret mechanism. For
build-time secrets, I would use BuildKit secret mounts rather than
`ARG`.

## 90. An image tagged `1.4.0` behaves differently on two nodes. Both nodes say they pulled the same tag. How is that possible?

**How to think** - Tags are mutable. - Nodes may have cached different
image content. - Compare digests, not only tag strings.

**Possible interview answer**

A tag can be overwritten in a registry. One node may have pulled the
earlier image while another node pulled the new image under the same
tag. Local image caches can also make behaviour confusing.

I would compare the actual image IDs or repository digests on both
nodes:

``` bash
docker image inspect myapp:1.4.0
```

To prevent this, I would use immutable release tags and deploy by
digest. I would also enable registry tag immutability where available.

## 91. A production container is using 8 GB of RAM and affecting other services. What would you do?

**How to think** - Confirm usage and whether it is expected. - Check
configured limits and application behaviour. - Protect the host while
investigating the root cause.

**Possible interview answer**

I would first check current usage and whether a memory limit is
configured:

``` bash
docker stats
docker inspect <container>
```

If there is no limit, I would set an appropriate memory limit based on
workload requirements and host capacity. I would investigate whether
memory usage is caused by a leak, cache growth, traffic spike or
incorrect application configuration.

I would use application profiling and load testing to determine the
correct memory requirement. A limit protects other services, but setting
it too low can cause OOM kills, so it needs to be measured.

## 92. Your deployment process is `docker compose up` on one EC2 instance. What failure modes should you consider?

**How to think** - Single host is a single failure domain. - Consider
deployment interruption and lack of automated failover. - Consider
storage, backups, scaling and recovery.

**Possible interview answer**

The main risks are:

1.  If the EC2 instance or availability zone fails, the application may
    become unavailable.
2.  Compose does not provide cluster-wide scheduling to another host.
3.  Service recreation may cause downtime during deployment.
4.  Scaling across multiple hosts and health-based traffic routing are
    limited.
5.  Persistent data can be lost if storage and backups are not designed
    properly.

I would first improve monitoring, backups, deployment rollback and
instance recovery. If the availability and scaling requirements grow, I
would consider an orchestrator such as ECS or Kubernetes and a managed
database service.

## 93. Design the container build for a Java service that needs Maven to build and a JRE to run.

**How to think** - Maven and the JDK belong in the build stage. - The
runtime stage needs the JRE and packaged artifact. - Run as non-root and
use exec form.

**Possible interview answer**

I would use a multi-stage Dockerfile:

``` dockerfile
FROM maven:3.9-eclipse-temurin-17 AS build
WORKDIR /src
COPY pom.xml .
COPY src ./src
RUN mvn -DskipTests package

FROM eclipse-temurin:17-jre
WORKDIR /app
COPY --from=build /src/target/app.jar /app/app.jar
USER 10001:10001
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

The build stage contains Maven and the JDK. The final stage contains the
JRE and application JAR only. I would also use dependency caching, run
tests in CI, scan the final image and verify that the application starts
correctly as a non-root user.

## 94. A CI container needs access to `/var/run/docker.sock` to build images. What is the risk and what alternatives exist?

**How to think** - Docker socket access is powerful daemon access. - A
compromised CI job can affect the host. - Consider isolated builders and
rootless options.

**Possible interview answer**

Mounting the Docker socket into a CI container effectively gives the job
access to the host Docker daemon. If the CI job is compromised, an
attacker may create privileged containers or mount host paths and gain
control over the host.

Alternatives include: - A dedicated remote BuildKit builder. - Rootless
BuildKit. - An isolated build service or dedicated build worker. - A
managed CI service with a supported container build mechanism.

I would select an approach that isolates untrusted build jobs and avoids
exposing a privileged host daemon unnecessarily.

## 95. An image passes vulnerability scanning on Monday but fails on Friday with no code change. How is that possible?

**How to think** - The scanner's vulnerability database changes. - New
CVEs can be associated with existing package versions. - Rescan and
rebuild when fixes are available.

**Possible interview answer**

The image may be unchanged, but the scanner's vulnerability database is
updated as new CVEs are published or existing vulnerability information
is corrected.

I would compare the scan reports and database versions to identify the
new finding. Then I would check the affected package and whether a fixed
version is available. If a fix exists, I would update the base image or
dependency, rebuild and retest. This is why images need periodic
rescanning after release.

## 96. A service scales during traffic spikes. How would you reduce container startup time?

**How to think** - Separate image-pull time from container and
application startup time. - Optimise image size and layer reuse. -
Profile application initialisation and readiness.

**Possible interview answer**

I would first measure where the delay occurs: image pull, container
creation, application startup or readiness checks.

Then I would consider: - Reducing image size and unnecessary layers. -
Using a suitable minimal base image. - Keeping frequently used images
cached on nodes where appropriate. - Avoiding expensive work during
application startup. - Improving dependency connection and configuration
loading. - Setting realistic health and readiness checks. - Pre-pulling
images where the platform supports it.

I would measure cold-start and warm-start behaviour before and after
each change.

## 97. A microservice needs to call another service. How does this change from one Docker host to multiple hosts?

**How to think** - On one host, user-defined bridge DNS can resolve
container names. - Docker's embedded DNS is not a general multi-host
discovery system. - Multi-host deployments need an orchestrator or
service discovery layer.

**Possible interview answer**

On a single Docker host, I can attach both containers to a user-defined
bridge network and call the other container by its name or network
alias.

When services move to multiple hosts, Docker's local bridge DNS is not
sufficient for general cross-host service discovery. I would use an
orchestrator such as Kubernetes or Swarm, or a dedicated
service-discovery and networking solution.

The application should use a stable service endpoint rather than
depending on a container's changing IP address.

## 98. What ten Dockerfile rules would you enforce in a code review?

**How to think** - Cover supply chain, reproducibility, caching, size,
security and runtime behaviour. - Make each rule actionable. - Allow
justified exceptions.

**Possible interview answer**

My Dockerfile review checklist would be:

1.  Use a trusted and maintained base image.
2.  Pin base-image and dependency versions where reproducibility
    matters.
3.  Use multi-stage builds when build dependencies are not needed at
    runtime.
4.  Add a suitable `.dockerignore`.
5.  Order instructions to maximise cache reuse.
6.  Do not put credentials or secrets in the image.
7.  Run the application as a non-root user.
8.  Prefer exec-form `ENTRYPOINT` and `CMD`.
9.  Add a meaningful health check when appropriate.
10. Keep logs on stdout and stderr and remove unnecessary packages and
    files.

I would also scan the image, review its size and test the final runtime
image before approving it.

------------------------------------------------------------------------

# 12. Practical Docker commands for this experience level

  -----------------------------------------------------------------------------------------------------------------------
  Purpose                             Command
  ----------------------------------- -----------------------------------------------------------------------------------
  Inspect container configuration     `docker inspect <container>`

  View logs                           `docker logs --tail 100 -f <container>`

  View resource usage                 `docker stats`

  View container processes            `docker top <container>`

  See filesystem changes              `docker diff <container>`

  View image layers/history           `docker history --no-trunc <image>`

  Inspect image platform              `docker image inspect <image>`

  Check Docker disk usage             `docker system df -v`

  Inspect a network                   `docker network inspect <network>`

  Check published ports               `docker port <container>`

  Save an image to a tar file         `docker save <image> -o image.tar`

  Load an image archive               `docker load -i image.tar`

  Build for multiple platforms        `docker buildx build --platform linux/amd64,linux/arm64 -t repo/app:tag --push .`

  Run with a memory limit             `docker run --memory=512m <image>`

  Run with a CPU limit                `docker run --cpus=1.5 <image>`

  Run with read-only root filesystem  `docker run --read-only <image>`

  Drop all capabilities               `docker run --cap-drop=ALL <image>`

  Enable no-new-privileges            `docker run --security-opt no-new-privileges:true <image>`

  Create a network                    `docker network create app-net`

  Create a named volume               `docker volume create app-data`

  Start Compose stack                 `docker compose up -d`

  View Compose status                 `docker compose ps`

  View Compose logs                   `docker compose logs -f`
  -----------------------------------------------------------------------------------------------------------------------

------------------------------------------------------------------------

# 13. What to prioritise for a 3--4 year DevOps interview

Do not give every question equal preparation time. Prioritise the
following topics because they connect directly to day-to-day DevOps
work.

## Highest priority -- Be able to explain and demonstrate

-   Docker architecture: CLI, daemon, containerd and runc.
-   Linux namespaces and cgroups.
-   Image layers, copy-on-write and build cache.
-   Multi-stage builds and image-size optimisation.
-   Dockerfile best practices: `COPY`, `ADD`, `ARG`, `ENV`, `USER`,
    `ENTRYPOINT`, `CMD`.
-   Non-root containers, read-only filesystem and capabilities.
-   Image scanning with Trivy and understanding OS versus application
    CVEs.
-   Secrets handling and why secrets must not be baked into images.
-   Docker networking, port mapping and container DNS.
-   Volumes, bind mounts and tmpfs.
-   Troubleshooting exit codes, logs, permissions, architecture and disk
    pressure.
-   Docker Compose dependencies, health checks and restart policies.
-   Registry authentication, image tags and digests.
-   CI/CD build, scan, push and deploy workflow.

## Secondary priority -- Understand the design and trade-offs

-   Distroless and Alpine image trade-offs.
-   Buildx and multi-platform images.
-   SBOM and image signing.
-   Docker socket security and isolated builders.
-   Docker Swarm/Kubernetes orchestration boundaries.
-   Container startup performance and centralised observability.

## How to practise

For each high-priority question:

1.  Write your own answer before reading the sample.
2.  Explain it aloud in 60--90 seconds.
3.  Run the command in a lab and observe the output.
4.  Prepare one example from your own Docker image optimisation, Trivy
    scanning, CI/CD or container troubleshooting work.
5.  For scenario questions, explain the evidence you would collect
    before describing the fix.

**Interview standard:** At 3--4 years, a strong answer connects Docker
fundamentals to production impact. Explain how you would diagnose the
issue, what evidence supports your conclusion, how you would fix it
safely and how you would prevent it from happening again.
