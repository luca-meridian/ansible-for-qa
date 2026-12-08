# Ansible Modules and Environment Validation

## Overview

Ansible provides reusable modules that enable engineers to automate infrastructure configuration, retrieve system information and validate expected conditions.

This lesson explores how Ansible can be used to prepare and validate a QA environment, applying established software testing principles to infrastructure automation.

## Learning objectives

- Discover and understand Ansible modules.
- Use module documentation independently.
- Create directories and configuration files.
- Capture and reuse task results.
- Implement infrastructure assertions.
- Perform positive and negative testing.
- Demonstrate idempotency.
- Apply good test design principles to infrastructure automation.

## Module reference

| Module | Purpose |
|---|---|
| `ansible.builtin.file` | Manage files, directories and permissions. |
| `ansible.builtin.copy` | Copy files or create files containing configuration data. |
| `ansible.builtin.stat` | Retrieve information about files and directories. |
| `ansible.builtin.assert` | Validate expected conditions. |
| `ansible.builtin.debug` | Display information for reporting and troubleshooting. |

## Discovering modules

Ansible provides built-in command-line documentation through `ansible-doc`.

### List available modules

```bash
docker run --rm ansible-for-qa ansible-doc -l
```

### View module documentation

```bash
docker run --rm ansible-for-qa ansible-doc ansible.builtin.copy
```

### View module parameter examples

```bash
docker run --rm ansible-for-qa ansible-doc -s ansible.builtin.copy
```

Using module documentation supports independent development and reduces the need to memorise module parameters.

## Registered variables

The `register` keyword captures the result of a task in a variable, allowing subsequent tasks to access and evaluate the returned information.

```yaml
- name: Inspect environment configuration file
  ansible.builtin.stat:
    path: /tmp/qa/environment.txt
  register: config_file
```

The registered variable contains structured data that can be accessed using dot notation.

| Expression | Purpose |
|---|---|
| `config_file.stat.exists` | Determines whether the path exists. |
| `config_file.stat.isreg` | Determines whether the path is a regular file. |
| `config_file.stat.mode` | Retrieves the file permissions. |

## Assertions

The `assert` module evaluates conditions and reports a failure when an expected condition is not satisfied.

```yaml
- name: Verify configuration file permissions
  ansible.builtin.assert:
    that:
      - config_file.stat.mode == "0644"
    fail_msg: "Configuration file permissions are incorrect"
```

Unlike the `debug` module, which displays information, the `assert` module performs actual validation.

## Assertion design and granularity

Ansible supports multiple conditions within a single assertion task or separate assertion tasks for individual conditions.

For this implementation, separate assertion tasks have been selected to provide:

- Clear individual validation responsibilities.
- More descriptive task names.
- Specific failure messages.
- Improved execution reporting.
- Easier troubleshooting.

This approach aligns with established software testing principles.

By default, Ansible stops executing subsequent tasks on an affected host following a task failure. Separate assertion tasks therefore provide granular reporting but do not automatically execute independently of previous failures.

## Practical implementation

The [QA Environment Validation playbook](../playbooks/validate-qa.yaml) contains six tasks.

| Task | Module | Responsibility |
|---|---|---|
| 1 | `file` | Create the QA directory. |
| 2 | `copy` | Create the environment configuration file. |
| 3 | `stat` | Retrieve configuration file information. |
| 4 | `assert` | Validate file existence. |
| 5 | `assert` | Validate file type. |
| 6 | `assert` | Validate file permissions. |

## Arrange, Act, Assert

The implementation can be related to the Arrange, Act, Assert software testing pattern.

| Phase | Implementation |
|---|---|
| Arrange | Create the directory and configuration file. |
| Act | Retrieve file information using the `stat` module. |
| Assert | Validate existence, file type and permissions. |

## Playbook execution

### Syntax validation

```bash
docker run --rm -v "$PWD:/ansible" ansible-for-qa ansible-playbook playbooks/validate-qa.yaml --syntax-check
```

### Execute the playbook

```bash
docker run --rm -v "$PWD:/ansible" ansible-for-qa ansible-playbook playbooks/validate-qa.yaml
```

## Test execution results

| Test ID | Scenario | Expected result | Status |
|---|---|---|---|
| TC01 | Syntax validation | Valid playbook syntax | Pass |
| TC02 | File existence | File exists | Pass |
| TC03 | File type | Regular file | Pass |
| TC04 | File permissions | Permissions equal `0644` | Pass |
| TC05 | Incorrect permissions | Permission assertion fails | Pass |
| TC06 | Initial execution | Two tasks report changes | Pass |
| TC07 | Repeated execution | Zero tasks report changes | Pass |

A negative test is considered successful when the automation correctly detects and reports the deliberately introduced failure.

## Idempotency validation

To validate idempotency, the playbook was executed twice within the same Docker container.

Start an interactive container:

```bash
docker run --rm -it -v "$PWD:/ansible" ansible-for-qa bash
```

Execute the playbook twice:

```bash
ansible-playbook playbooks/validate-qa.yaml
ansible-playbook playbooks/validate-qa.yaml
```

### Observed results

| Execution | Expected changes | Actual changes | Status |
|---|---:|---:|---|
| First execution | 2 | 2 | Pass |
| Second execution | 0 | 0 | Pass |

The first execution created the directory and configuration file.

The second execution confirmed that the desired state had already been achieved, and no additional changes were required.

This demonstrates idempotency for the tested playbook and environment.

## Validation coverage and limitations

The current implementation validates:

- File existence.
- File type.
- File permissions.

It does not yet validate the actual contents of the configuration file.

Future improvements could include:

- Configuration content validation.
- Application health checks.
- Environment-specific variables.
- Validation across multiple managed nodes.
- Automated execution through CI/CD pipelines.

## Applications within Quality Assurance

Ansible modules and assertions can support:

- Automated environment readiness checks.
- Infrastructure validation.
- Configuration management.
- Regression testing preparation.
- Defect reproduction.
- Environment consistency.
- Early detection of configuration failures.
- Automated quality gates within CI/CD pipelines.

## Key takeaways

Infrastructure automation should not simply configure an environment; it should also verify that the expected state has been achieved.

Combining configuration modules, registered variables and assertions provides a foundation for reliable, repeatable and testable infrastructure automation.

## References

- [Official Ansible Documentation](https://docs.ansible.com/)
- [Ansible Module Documentation](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/)