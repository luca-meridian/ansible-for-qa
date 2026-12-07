# YAML Fundamentals and Ansible Playbooks

## Overview

Ansible uses YAML to define structured, readable and reusable automation.

Playbooks allow infrastructure automation to be maintained in version control, shared between engineers and executed consistently across environments.

## YAML fundamentals

| Concept | Description |
|---|---|
| Key-value pairs | Associate a configuration setting with a value. |
| Lists | Represent collections of items using hyphens. |
| Indentation | Defines structure and relationships between data. |
| Nested structures | Organise related configuration settings. |
| Data types | Represent strings, integers, booleans and other values. |

## Repository conventions

- Use two spaces for indentation.
- Avoid tabs for indentation.
- Use descriptive play and task names.
- Use fully qualified Ansible module names.
- Use the `.yaml` file extension.

## Playbook structure

An Ansible playbook contains one or more plays. Each play identifies its target hosts and defines the tasks to execute.

Tasks commonly use Ansible modules with arguments that describe the required operation or desired state.

## Practical implementation

The [Prepare QA Environment playbook](../playbooks/prepare-qa.yaml) demonstrates:

- Targeting localhost.
- Creating a directory.
- Using multiple tasks.
- Supplying module arguments.
- Displaying an environment status message.

## Syntax validation

```bash
docker run --rm -v "$PWD:/ansible" ansible-for-qa ansible-playbook playbooks/prepare-qa.yaml --syntax-check
```

## Playbook execution

```bash
docker run --rm -v "$PWD:/ansible" ansible-for-qa ansible-playbook playbooks/prepare-qa.yaml
```

## Failure handling

By default, when a task fails, Ansible stops executing subsequent tasks on the affected host.

This behaviour helps prevent dependent automation from executing when its prerequisites have not been satisfied.

## Applications within Quality Assurance

- Repeatable test environment preparation.
- Version-controlled environment configuration.
- Automated infrastructure setup.
- Consistent execution across environments.
- Early identification of environment configuration failures.

## References

- [Official Ansible Documentation](https://docs.ansible.com/)
- [YAML Specification](https://yaml.org/)