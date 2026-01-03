# Ansible Playbook: VM Configuration and Deployment

This repository contains an Ansible playbook and associated roles to prepare and configure virtual machines (VMs) for deployment. The playbook is designed to work in environments with Windows VMs and includes tasks for ensuring connectivity, configuring services, and setting up shared folders.

## Table of Contents

1. [Overview](#overview)
2. [Prerequisites](#prerequisites)
3. [Playbook Structure](#playbook-structure)
4. [Roles](#roles)
5. [Usage](#usage)
6. [Tasks](#tasks)

---

## Overview

The playbook automates the following tasks:
- Discovering the Windows host IP from WSL.
- Validating syntax in check mode.
- Preflighting and remediating WinRM connectivity.
- Ensuring the VM is ready for SSH bootstrap.
- Configuring shared folders between the host and VM.
- Installing and configuring OpenSSH Server on the VM.

---

## Prerequisites

- Ansible installed on the control machine.
- A configured inventory file (`inventory.ini`) with the target hosts.
- Python virtual environment for Ansible dependencies (optional but recommended).
- Windows VMs with administrative access.

---

## Playbook Structure

The main playbook is `prep_vm_for_deploy.yml`, which includes the following steps:

1. **Discovery**: Detect the Windows host IP from WSL.
2. **Syntax Validation**: Validate the playbook in check mode.
3. **Preflight WinRM**: Verify WinRM connectivity on the Hyper-V host.
4. **VM Preparation**: Ensure the VM is running and has an IP address.
5. **Shared Folder Setup**: Configure shared folders between the host and VM.
6. **SSH Bootstrap**: Install and configure OpenSSH Server on the VM.

---

## Roles

### 1. `ensure_vm_ready`
- Ensures the VM is running and has a valid IP address.
- Tasks include:
  - Checking VM state.
  - Starting the VM if it is off.
  - Waiting for the VM to report an IP address.

### 2. `host_winrm_preflight`
- Tests WinRM connectivity with JSON-safe output.
- Tasks include:
  - Testing WinRM connectivity.
  - Parsing and debugging the test results.

### 3. `host_winrm_remediation`
- Ensures WinRM is properly configured on the host.
- Tasks include:
  - Starting and enabling the WinRM service.
  - Creating an HTTP listener for WinRM.
  - Enabling Basic authentication.
  - Configuring firewall rules for WinRM.

### 4. `shared_folder`
- Configures shared folders between the host and VM.
- Tasks include:
  - Running host-side tasks for WSL.
  - Running VM-side tasks for Windows.

### 5. `vm_ssh_bootstrap`
- Installs and configures OpenSSH Server on the VM.
- Tasks include:
  - Installing OpenSSH Server if missing.
  - Enabling and starting the `sshd` service.
  - Configuring the firewall for SSH.
  - Ensuring password authentication is enabled.

---

## Usage

### Running the Playbook
To run the playbook, use the following command:
```bash
ansible-playbook -i inventory.ini prep_vm_for_deploy.yml
```

### Check Mode
To validate the playbook syntax without making changes:
```bash
ansible-playbook -i inventory.ini prep_vm_for_deploy.yml --check
```

### Specific Tags
To run specific tasks using tags:
```bash
ansible-playbook -i inventory.ini prep_vm_for_deploy.yml --tags "<tag_name>"
```

---

## Tasks

### Discovery
- Detects the Windows host IP from WSL and sets it as a fact.

### Syntax Validation
- Validates the playbook syntax in check mode.

### Preflight WinRM
- Verifies WinRM connectivity on the Hyper-V host.

### VM Preparation
- Ensures the VM is running and has a valid IP address.

### Shared Folder Setup
- Configures shared folders between the host and VM.

### SSH Bootstrap
- Installs and configures OpenSSH Server on the VM.

---

Feel free to modify this README to suit your project's specific needs!