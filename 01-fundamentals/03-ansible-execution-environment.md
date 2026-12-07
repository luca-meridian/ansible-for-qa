## Dependency version management

The Ansible execution environment uses dependency version pinning to improve consistency and reproducibility across development machines.

| Dependency | Version |
|---|---|
| Python base image | 3.12-slim |
| Ansible Core | 2.21.7 |

Pinning the Ansible Core version helps reduce unexpected behavioral changes introduced by automatic dependency upgrades.

This supports:

- Consistent automation execution.
- Reliable defect reproduction.
- Controlled dependency upgrades.
- Improved troubleshooting.
- Greater confidence in shared QA environments.

Further improvements could include pinning the Docker base image digest and transitive Python dependencies to achieve greater build reproducibility.