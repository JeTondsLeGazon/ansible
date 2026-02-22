# Quick Start Guide

## 5-Minute Setup

### 1. Install Ansible

```bash
# Ubuntu/Debian
sudo apt-get update && sudo apt-get install ansible

# RHEL/CentOS/Fedora
sudo dnf install ansible

# macOS
brew install ansible

# Or via pip (any OS with Python 3)
pip install ansible
```

### 2. Configure Your Hosts

Edit `inventories/hosts` and add your target servers:

```ini
[all]
# Local testing
localhost ansible_connection=local

# Your servers
server1 ansible_host=192.168.1.100 ansible_user=ubuntu
server2 ansible_host=192.168.1.101 ansible_user=ubuntu
```

### 3. Test Connectivity

```bash
ansible all -i inventories/hosts -m ping
```

### 4. Run the Playbook

```bash
ansible-playbook playbooks/site.yml
```

## Common Commands

```bash
# Run on all hosts
ansible-playbook playbooks/site.yml

# Run on specific group
ansible-playbook playbooks/site.yml -l server1

# Install only Docker
ansible-playbook playbooks/site.yml --tags docker

# Dry-run first
ansible-playbook playbooks/site.yml --check

# Verbose output
ansible-playbook playbooks/site.yml -vvv
```

## Customization

Edit `inventories/group_vars/all.yml` to change:

```yaml
# Targeted users
target_users:
  - "ubuntu"

# Zsh plugins
zsh_plugins:
  - git
  - vi-mode
  - zsh-autosuggestions
  - zsh-syntax-highlighting

# Neovim version (true = nightly, false = stable)
install_neovim_nightly: true

# Docker sudo-free access
add_users_to_docker_group: true
```

## What Gets Installed

- ✅ Docker & docker-compose
- ✅ Neovim (nightly by default)
- ✅ Git
- ✅ Zsh with oh-my-zsh
- ✅ Zsh plugins (vi-mode, autocompletion, syntax highlighting)
- ✅ Rainfrog (weather CLI)
- ✅ Build tools (gcc, make, etc.)

## Troubleshooting

```bash
# Test SSH access
ssh -i your-key.pem ubuntu@your-server

# Check Ansible connectivity
ansible -i inventories/hosts server1 -m setup

# Run specific role
ansible-playbook playbooks/site.yml --tags shell
```

See README.md for comprehensive documentation.
