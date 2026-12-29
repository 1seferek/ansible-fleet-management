# ansible-fleet-management

Ansible-based management of a mixed Linux fleet (AlmaLinux 9/10, RHEL 9, Ubuntu 24.04) simulating the server infrastructure of a small organization.

Part of my engineering thesis: *"Techniki zarządzania serwerami wirtualnymi opartymi o system Linux na przykładzie małej organizacji"* (Management techniques for Linux-based virtual servers in a small organization).

> Work in progress. The lab, the base configuration, admin accounts, Apache and central logging are done; patching is next.

## Scope

Done for now:

- Lab provisioning with Vagrant (VirtualBox), pinned all box versions
- Custom RHEL 9 box built with RHEL image builder from a blueprint
- Test and production inventories
- Management account created by a bootstrap playbook
- RHEL registration with an activation key is stored in Ansible Vault
- CI: yamllint, syntax check and ansible-lint on every pull request, pinned tool and collection versions
- Versioned releases (Git tags) deployed to production from the control node
- Base configuration role: time sync, UTC time zone, firewall, SELinux, SSH settings, common packages
- Admin accounts role: accounts, SSH keys, passwordless sudo group, account removal
- Apache role on the apache group: test page from a template, HTTP allowed in the firewall
- Central logging and audit: rsyslog forwarding over TCP to the log server (one directory per host), auditd rules forwarded to syslog

Planned:

- Patch management, test before production

## Lab environment

| Host      | OS           | IP            | Environment | Groups             |
|-----------|--------------|---------------|-------------|--------------------|
| node1     | AlmaLinux 10 | 192.168.56.11 | test        | alma10, apache     |
| node2     | AlmaLinux 10 | 192.168.56.12 | prod        | alma10             |
| node3     | AlmaLinux 10 | 192.168.56.13 | prod        | alma10, apache     |
| node4     | AlmaLinux 9  | 192.168.56.14 | test        | alma9, apache      |
| node5     | AlmaLinux 9  | 192.168.56.15 | prod        | alma9              |
| node6     | AlmaLinux 9  | 192.168.56.16 | prod        | alma9, apache      |
| node7     | Ubuntu 24.04 | 192.168.56.17 | test        | ubuntu, apache     |
| node8     | Ubuntu 24.04 | 192.168.56.18 | prod        | ubuntu, apache     |
| node9     | RHEL 9       | 192.168.56.19 | test        | rhel9, apache      |
| node10    | RHEL 9       | 192.168.56.20 | prod        | rhel9, apache      |
| logserver | AlmaLinux 9  | 192.168.56.30 | prod        | logservers         |

Ansible runs from a dedicated control node (RHEL 10). VMs run on a Windows host with VirtualBox.

## Repository layout

```
.
├── .github/workflows/ci.yml    CI
├── ansible.cfg                 default inventory: test
├── requirements.txt            pinned ansible-core, ansible-lint, yamllint
├── collections/
│   └── requirements.yml        pinned Ansible collections
├── inventory/
│   ├── test.ini
│   ├── prod.ini
│   └── group_vars/
│       ├── all.yml
│       └── rhel9/              vars.yml + vault.yml (encrypted)
├── playbooks/
│   ├── bootstrap.yml           management account
│   ├── register_rhel.yml       RHEL registration
│   ├── base.yml                base configuration
│   ├── admins.yml              admin accounts
│   ├── apache.yml              Apache on the apache group
│   └── logging.yml             central logging and audit
├── roles/
│   ├── base/
│   ├── admins/
│   ├── apache/
│   ├── rsyslog/
│   └── auditd/
├── vagrant/
│   ├── Vagrantfile
│   └── rhel9-blueprint.toml    RHEL 9 box blueprint
└── docs/
```

## Setup

Control node:

```bash
pip install --user -r requirements.txt
ansible-galaxy collection install -r collections/requirements.yml
```

RHEL 9 box (on the control node, then copied to the hypervisor host):

```bash
sudo image-builder build vagrant-virtualbox --distro rhel-9.9 --blueprint vagrant/rhel9-blueprint.toml --output-dir ~/boxes --output-name rhel9-YYYYMMDD
vagrant box add --provider=virtualbox rhel9-YYYYMMDD.box --name=rhel9-YYYYMMDD
```

VMs (on the hypervisor host, with a copy of `vagrant/Vagrantfile`):

```bash
vagrant up
```

New nodes (on the control node):

```bash
ansible-playbook playbooks/bootstrap.yml
ansible-playbook playbooks/register_rhel.yml
ansible-playbook playbooks/base.yml
ansible-playbook playbooks/admins.yml
ansible-playbook playbooks/apache.yml
ansible-playbook playbooks/logging.yml
```

`bootstrap.yml` connects as `vagrant` and creates the `ansible` account; everything else runs as `ansible`. The vault password is read from the file set in `ANSIBLE_VAULT_PASSWORD_FILE` and is not stored in the repository.

## Workflow

1. Feature branch from `main`, run on the test nodes (`inventory/test.ini` is the default).
2. Pull request; CI must pass before merging (`main` is protected).
3. Merge, then tag a release (for example `v0.2.0`).
4. Production only from a tag:

```bash
git checkout v0.2.0
ansible-playbook -i inventory/prod.ini playbooks/<playbook>.yml --check --diff
ansible-playbook -i inventory/prod.ini playbooks/<playbook>.yml
```

## Releases

| Tag    | Content                              |
|--------|--------------------------------------|
| v0.1.0 | Management account bootstrap         |
| v0.2.0 | RHEL registration with Ansible Vault |
| v0.3.0 | Base configuration role              |
| v0.4.0 | Admin accounts role                  |
| v0.5.0 | Apache role                          |
| v0.6.0 | Central logging and audit            |
| v0.7.0 | UTC time zone in the base role       |
