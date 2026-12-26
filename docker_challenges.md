# Docker Installation Issue: Docker Socket Configuration Error

## 1. Challenge Faced

While installing/reinstalling Docker Engine on Ubuntu 24.04 using Docker's official APT repository, I encountered an issue where the Docker service failed to start.

Initially, Docker was installed successfully, and the Docker daemon started normally. However, during a subsequent package installation/reinstallation, Docker stopped, and I encountered the following error:

```text
Unit docker.socket failed to load properly:
Device or resource busy
```

Further investigation using `journalctl` revealed another important message:

```text
Socket unit configuration has changed while unit has been running,
no open socket file descriptor left.
The socket unit is not functional until restarted.
```

## 2. Investigation and Root Cause

I started troubleshooting using systemd commands and package installation logs.

### Step 1: Checked Docker service status

```bash
sudo systemctl status docker.service
```

I found that the Docker service was inactive.

### Step 2: Checked Docker socket status

```bash
sudo systemctl status docker.socket
```

The socket was showing an inconsistent state: it was active and listening, but systemd reported that its unit configuration was not properly loaded.

### Step 3: Checked systemd logs

```bash
sudo journalctl -u docker.socket
```

The logs indicated that the socket configuration had changed while the socket was running.

### Step 4: Checked package installation history

```bash
sudo grep -iE 'docker-ce|docker.socket|containerd' /var/log/dpkg.log
```

The logs showed that Ubuntu's `containerd` package was removed and Docker's `containerd.io` package was installed, along with Docker Engine packages.

This package transition is expected when installing Docker using its official repository.

### Root Cause

The evidence indicated a systemd socket lifecycle issue during the Docker package operation.

The likely explanation was that the Docker socket unit file was replaced or updated during package installation while the socket was still active. Systemd detected the changed configuration but did not have a usable listening socket file descriptor.

Therefore, Docker could not start correctly until the socket was restarted.

**Note:** The logs establish the socket configuration change and its timing, but do not conclusively identify the exact package script that caused it.

## 3. Resolution

I resolved the issue by stopping both Docker service and socket, reloading systemd configuration, clearing the failed state, and starting the socket and service again.

Executed the following commands:

```bash
# Stop Docker service
sudo systemctl stop docker.service

# Stop Docker socket
sudo systemctl stop docker.socket

# Clear failed state and start-limit counters
sudo systemctl reset-failed docker.socket docker.service

# Reload systemd unit files
sudo systemctl daemon-reload

# Start Docker socket
sudo systemctl start docker.socket

# Start Docker service
sudo systemctl start docker.service
```

## 4. Verification

After restarting both units, I verified Docker's status:

```bash
sudo systemctl status docker.service
sudo systemctl status docker.socket
```

I also checked whether Docker commands were working:

```bash
sudo docker version
sudo docker info
sudo docker run hello-world
```

Docker started successfully, and the test container ran as expected.

## 5. Key Learnings

- `apt update` refreshes package metadata; it does not install or upgrade packages by itself.
- Installing Docker from the official repository can replace Ubuntu's `containerd` package with Docker's `containerd.io` package.
- Docker uses both `docker.service` and `docker.socket` for service and socket management.
- `systemctl daemon-reload` reloads unit definitions but does not automatically restart an active socket.
- When a socket unit's configuration changes while it is running, restarting the socket allows systemd to create a new listening socket.
- `systemctl reset-failed` clears the failed state and start-limit counters; it does not independently repair the socket.

## 6. Interview Explanation

"While installing Docker Engine on Ubuntu using Docker's official APT repository, I faced an issue where Docker initially started successfully but failed to start after a subsequent package installation/reinstallation.

I investigated the issue using `systemctl status`, `journalctl`, and the DPKG installation logs. I found that systemd reported a change in the Docker socket configuration while the socket was still running.

The likely cause was a socket lifecycle issue during the package operation, rather than a Docker daemon crash or repository version mismatch.

I resolved it by stopping both the Docker service and socket, reloading systemd, resetting the failed state, and starting both units again. Finally, I verified the installation by running a test container using `docker run hello-world`."

---

OR

## **How to explain this in an interview**

You can describe it like this:

"I faced an issue while installing Docker Engine on Ubuntu using Docker's official APT repository. Docker initially started successfully, but during a subsequent package installation/reinstallation, the Docker daemon stopped and systemd reloaded its unit files.

I noticed that docker.socket was still active when its unit configuration changed. Systemd reported that the socket had no usable file descriptor and refused to start Docker properly.

I investigated the issue using systemctl status, journalctl and dpkg logs. I identified that the problem was related to the Docker socket lifecycle during package replacement, rather than a failure of the Docker daemon itself.

I resolved it by stopping both Docker service and socket, reloading systemd, resetting the failed state and starting both units again."

