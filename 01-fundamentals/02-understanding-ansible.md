## Practical QA use case

### Environment restoration and defect reproduction

Ansible can be used to automate the restoration of a QA environment to a known state, supporting repeatable testing and defect investigation.

Potential applications include:

- Restoring a QA environment to a specific application build.
- Resetting test data to a known baseline.
- Reconfiguring application dependencies and settings.
- Reproducing environmental conditions associated with a defect.
- Preparing environments for regression testing.
- Performing environment health checks following deployment.

For example, when investigating a defect identified in a previous application build, Ansible could coordinate the deployment of that version and restore the required environment configuration.

This approach can reduce manual configuration effort, improve reproducibility and provide greater confidence in test results.

## Knowledge check

### What is the difference between a control node and a managed node?

The control node is responsible for executing Ansible automation and coordinating tasks. Managed nodes are the target systems on which the automation is performed.

### What is an inventory?

An inventory defines the hosts and groups of hosts that Ansible can manage.

Using a kitchen analogy, the control node is the head chef, the managed nodes are the cooking stations, and the inventory identifies the available cooking stations.

### What is the difference between a module and a playbook?

A module is a reusable component that performs a specific operation, similar in principle to a reusable function in programming.

A playbook contains one or more plays that define the automation to be performed against target hosts.

### What is idempotency?

Idempotency is the principle of maintaining a desired state without making unnecessary changes when that state has already been achieved.

This supports consistent and repeatable automation across test environments.
