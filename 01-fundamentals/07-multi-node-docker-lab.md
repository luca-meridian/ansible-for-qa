# Multi-Node Docker Lab

## Overview

This lesson introduces Docker Compose to establish a reusable infrastructure automation lab containing a dedicated Ansible control node and multiple managed nodes.

The objective is to provide an isolated, reproducible environment for developing, executing and validating remote Ansible automation.

## Part 7.1: Docker Compose

### Dockerfile versus Docker Compose

A Dockerfile defines how an image is built, whereas Docker Compose defines how containerised services are configured and run together.

Docker Compose simplifies container lifecycle management, networking, volume configuration and command execution.

### Control node configuration

The [Compose configuration](../compose.yaml) defines the Ansible control node.

The `sleep infinity` command provides a continuously running process, allowing engineers to execute commands within the existing container.

### Command reference

| Command | Purpose |
|---|---|
| `docker compose up -d --build` | Build and start the environment. |
| `docker compose ps` | Inspect running services. |
| `docker compose exec control bash` | Open an interactive terminal. |
| `docker compose logs control` | Investigate service logs. |
| `docker compose stop` | Stop services without removing containers. |
| `docker compose down` | Stop and remove service containers. |

### Ansible execution

Validate Ansible connectivity:

```bash
docker compose exec control ansible localhost -m ansible.builtin.ping
```

Inspect the inventory:

```bash
docker compose exec control ansible-inventory -i inventory/hosts.ini --graph
```

Execute the QA validation playbook:

```bash
docker compose exec control ansible-playbook playbooks/validate-qa.yaml
```

### Container lifecycle and persistence

A Docker image provides a reusable blueprint from which containers are created.

The `docker run` command creates a new container, whereas `docker compose exec` executes a command within an existing running container.

Changes made to a container's writable filesystem persist for the lifetime of that container but are lost when the container is removed.

Bind mounts allow project files to remain available independently of the container lifecycle.

### Practical experiment

Create a temporary file within the control container:

```bash
docker compose exec control touch /tmp/learning.txt
```

Verify that the file exists:

```bash
docker compose exec control ls /tmp/learning.txt
```

Remove and recreate the environment:

```bash
docker compose down
docker compose up -d
```

Check for the file again:

```bash
docker compose exec control ls /tmp/learning.txt
```

Observed result:

```text
ls: cannot access '/tmp/learning.txt': No such file or directory
```

This demonstrates that files created within a container's writable filesystem are not retained when the container is removed and recreated.

### Applications within Quality Assurance

- Reproducible test infrastructure.
- Isolated automation environments.
- Clean environment recreation.
- Consistent dependency management.
- Simplified infrastructure setup.
- Collaborative development and knowledge sharing.

## Part 7.2: Managed node configuration

Planned.

## Part 7.3: SSH authentication

Planned.

## Part 7.4: Inventory configuration

Planned.

## Part 7.5: Remote automation

Planned.