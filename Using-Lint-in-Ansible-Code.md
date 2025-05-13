Using a linter in Ansible helps you catch syntax errors, enforce coding standards, and follow best practices. The most widely used linter for Ansible is [ansible-lint](https://ansible-lint.readthedocs.io/).

## Installation

Install `ansible-lint` using `pip`:


`pip install ansible-lint`

Or use pipx for isolated environments:


`pipx install ansible-lint`

## Running ansible-lint

Lint a Playbook


`ansible-lint playbook.yml`

Lint a Role


`ansible-lint roles/myrole/`


## Integration in CI/CD

GitHub Actions Example

```yaml
- name: Lint Ansible Playbooks
  run: |
    pip install ansible-lint
    ansible-lint playbook.yml
```
## Jenkins/GitLab CI
Add a shell step in your pipeline script:

```bash
pip install ansible-lint
ansible-lint playbook.yml
```