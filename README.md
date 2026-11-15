# ansible-fleet-management

Ansible-based management of a mixed Linux fleet (AlmaLinux 8/9, Ubuntu 24.04) simulating the server infrastructure of a small organization.

Part of my engineering thesis: *"Techniki zarządzania serwerami wirtualnymi opartymi o system Linux na przykładzie małej organizacji"* (Management techniques for Linux-based virtual servers in a small organization).

> Work in progress.

## Planned scope

- Lab provisioning with Vagrant (VirtualBox)
- Configuration management with Ansible (roles, Jinja2 templates, Ansible Vault)
- Patch management across RHEL-family and Debian-family systems
- Centralized audit logging with auditd
- Test / production environments and versioned releases (Git tags)
- CI: linting and syntax checks on pull requests

## Lab environment

| Host  | OS           | IP            | Environment |
|-------|--------------|---------------|-------------|
| node1 | AlmaLinux 8  | 192.168.56.11 | test        |
| node2 | AlmaLinux 8  | 192.168.56.12 | prod        |
| node3 | AlmaLinux 8  | 192.168.56.13 | prod        |
| node4 | AlmaLinux 9  | 192.168.56.14 | test        |
| node5 | AlmaLinux 9  | 192.168.56.15 | prod        |
| node6 | AlmaLinux 9  | 192.168.56.16 | prod        |
| node7 | Ubuntu 24.04 | 192.168.56.17 | test        |
| node8 | Ubuntu 24.04 | 192.168.56.18 | prod        |

Ansible runs from a dedicated control node (RHEL 10).

## Repository layout

```
.
├── ansible.cfg
├── inventory/
│   ├── hosts.ini
│   └── group_vars/
├── playbooks/
├── roles/
├── vagrant/
│   └── Vagrantfile
└── docs/
```

## Usage

On the hypervisor host:

```bash
cd vagrant
vagrant up
```

On the control node:

```bash
ansible all -m ping
```
