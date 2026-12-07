# Inventories and Managed Nodes

## Overview

Ansible inventories define the hosts and groups of hosts against which automation can be executed.

Inventories allow engineers to organise infrastructure into logical groups, improving scalability, maintainability and control over automation execution.

## Learning objectives

- Understand the purpose of inventories.
- Define hosts and host groups.
- Inspect inventory structures.
- Target individual hosts and groups.
- Validate automation execution scope.

## Inventory structure

Ansible supports multiple inventory formats, including INI and YAML.

The [project inventory](../inventory/hosts.ini) uses INI format and contains four logical environment groups.

| Group | Purpose |
|---|---|
| qa | Quality assurance environments |
| staging | Pre-production validation environments |
| production | Production environments |
| regression | Dedicated regression testing environments |

The hostnames currently represent illustrative infrastructure rather than provisioned servers.

## Host grouping

Grouping hosts allows automation to be applied to a collection of servers without individually specifying each hostname.

This is particularly beneficial when managing large-scale infrastructure containing hundreds of servers.

## Default inventory groups

| Group | Purpose |
|---|---|
| all | Contains all inventory hosts. |
| ungrouped | Contains hosts that do not belong to an explicit group. |

## Inspecting an inventory

The following command displays the inventory hierarchy:

```bash
docker run --rm -v "$PWD:/ansible" ansible-for-qa ansible-inventory -i inventory/hosts.ini --graph
```

## Inventory selection

The `-i` option specifies the inventory source Ansible should use.

The `--list-hosts` option displays the hosts matching the specified target without executing automation.

### Target a host group

```bash
docker run --rm -v "$PWD:/ansible" ansible-for-qa ansible regression -i inventory/hosts.ini --list-hosts
```

### Target an individual host

```bash
docker run --rm -v "$PWD:/ansible" ansible-for-qa ansible staging-02 -i inventory/hosts.ini --list-hosts
```

### Target all hosts

```bash
docker run --rm -v "$PWD:/ansible" ansible-for-qa ansible all -i inventory/hosts.ini --list-hosts
```

## Practical exercise

Extend the existing inventory with a regression group containing three hosts.

Validate the inventory using the following acceptance criteria:

| Test | Expected result |
|---|---|
| Regression group selection | 3 hosts |
| Individual staging host selection | 1 host |
| All hosts selection | 9 hosts |
| Infrastructure changes | None |

## Execution scope and risk management

Validating execution scope before running automation helps reduce the risk of accidentally targeting incorrect environments.

For example, before executing a playbook that resets test data, engineers should confirm that only the intended QA hosts are targeted.

The `--list-hosts` option provides a preventative validation mechanism.

Production infrastructure should also be protected through appropriate access controls, environment separation and automation safeguards.

## Inventory versus infrastructure provisioning

Adding a hostname to an inventory does not automatically create or provision a server.

The target infrastructure must exist and be accessible before Ansible can perform remote automation against it.

## Applications within Quality Assurance

- Organising test environments.
- Targeting dedicated regression infrastructure.
- Selective application deployment.
- Environment restoration.
- Test data management.
- Reducing the risk of unintended infrastructure changes.

## References

- [Official Ansible Documentation](https://docs.ansible.com/)
- [Ansible Inventory Guide](https://docs.ansible.com/projects/ansible/latest/inventory_guide/index.html)