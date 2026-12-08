# Ansible for QA Engineers

## Introduction

This repository is a practical learning and knowledge-sharing resource focused on applying Ansible within Quality Assurance, test automation and software delivery.

It explores Ansible from core fundamentals through to practical implementation, using real-world QA scenarios, hands-on exercises and reusable automation examples.

The purpose of this repository is to:

- Develop practical Ansible expertise.
- Strengthen infrastructure automation capabilities within QA.
- Promote consistent and repeatable test environments.
- Bridge the gap between QA, software development and DevOps.
- Encourage continuous professional development.
- Support collaborative learning and knowledge sharing across QA teams.

The repository will evolve through practical experimentation, technical documentation, lessons learned and real-world automation projects.

## Getting started

This repository uses Docker to provide an isolated and consistent Ansible execution environment, removing the requirement to install Ansible directly on the host machine.

### Prerequisites

- Git
- Docker
- Terminal access
- VS Code (recommended)

### Build the Ansible execution environment

From the root of the cloned repository:

```bash
docker build -t ansible-for-qa .
```

### Verify Ansible installation

```bash
docker run --rm ansible-for-qa ansible --version
```

### Validate Ansible connectivity

```bash
docker run --rm ansible-for-qa ansible localhost -m ansible.builtin.ping
```

A successful execution should return `pong`.

### Execute the QA environment preparation playbook

```bash
docker run --rm -v "$PWD:/ansible" ansible-for-qa ansible-playbook playbooks/prepare-qa.yaml
```

## Learning materials

### Stage 01 — Ansible Fundamentals

| Lesson | Topic | Learning material |
|---|---|---|
| 02 | Understanding Ansible | [Ansible concepts and architecture](01-fundamentals/02-understanding-ansible.md) |
| 03 | Ansible execution environment | [Docker and Ansible setup](01-fundamentals/03-ansible-execution-environment.md) |
| 04 | YAML fundamentals | [YAML and playbook development](01-fundamentals/04-yaml-and-playbooks.md) |
| 05 | Inventories and managed nodes | [Inventory management and host selection](01-fundamentals/05-inventories-and-managed-nodes.md) |
| 06 | Ansible modules and commands | [Ansible modules and environment validation](01-fundamentals/06-ansible-modules-and-validation.md) |
| 07 | Multi-node Docker lab | Planned |

## Practical examples

| Playbook | Purpose |
|---|---|
| [Prepare QA Environment](playbooks/prepare-qa.yaml) | Demonstrates directory creation, multiple tasks and status messages. |
| [Validate QA Environment](playbooks/validate-qa.yaml) | Demonstrates configuration management, registered variables, assertions and idempotency. |

Additional examples will be introduced throughout the learning pathway.

## Learning Mindset

Embrace **self-directed and experiential learning**. The goal is not to memorise everything, but to develop the confidence to explore, investigate and solve problems independently.

- **Be curious:** If you don't understand something, research it, consult documentation or ask questions.
- **Experiment:** Make predictions, try different approaches and observe the results.
- **Embrace mistakes:** Errors are opportunities to learn. Breaking something in a controlled environment is part of the process.
- **Avoid comparison:** Everyone learns at a different pace. Focus on progress, not perfection.
- **Share knowledge:** Encourage questions, technical discussions and collaborative learning.

Even the most experienced engineers rely on documentation, research and experimentation. Knowing how to find answers is a skill in itself.

**Stay curious, challenge assumptions and enjoy the learning process. Technical confidence develops through continuous learning, practical experience and a willingness to explore the unfamiliar.**
