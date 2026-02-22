# Usage Examples

## Scenario 1: Single Local Machine Setup

Install all tools on your current machine:

```bash
cd linux-tools-ansible
ansible-playbook playbooks/site.yml
```

This will:
- Use local connection (no SSH needed)
- Install all tools for current user
- Install Neovim nightly
- Configure zsh with vi-mode and autocompletion

## Scenario 2: Multiple Development Servers

### Step 1: Configure inventory

Edit `inventories/hosts`:

```ini
[development]
dev1 ansible_host=10.0.1.10 ansible_user=ubuntu
dev2 ansible_host=10.0.1.11 ansible_user=ubuntu
dev3 ansible_host=10.0.1.12 ansible_user=ubuntu

[development:vars]
ansible_ssh_private_key_file=~/.ssh/dev-key.pem
```

### Step 2: Run playbook

```bash
ansible-playbook playbooks/site.yml -l development
```

## Scenario 3: Production Deployment (Docker Only)

### Step 1: Configure inventory

Edit `inventories/hosts`:

```ini
[production]
prod1 ansible_host=10.0.2.10 ansible_user=ubuntu
prod2 ansible_host=10.0.2.11 ansible_user=ubuntu

[production:vars]
ansible_ssh_private_key_file=~/.ssh/prod-key.pem
```

### Step 2: Create production-specific variables

Create `inventories/group_vars/production.yml`:

```yaml
# Only install Docker, skip development tools
install_neovim_nightly: false
install_rainfrog: false

# Minimal plugins for production
zsh_plugins:
  - git

# Production users
target_users:
  - "deploy"
  - "ubuntu"
```

### Step 3: Run limited deployment

```bash
ansible-playbook playbooks/site.yml -l production --tags docker
```

## Scenario 4: Custom User Configuration

### Configure specific users only

Edit `inventories/group_vars/all.yml`:

```yaml
target_users:
  - "john"
  - "jane"
  - "devops"

# These users will get zsh configured
# Others on the system are unaffected
```

### Run playbook

```bash
ansible-playbook playbooks/site.yml
```

## Scenario 5: Stable Neovim for Stability

Create `inventories/group_vars/production.yml`:

```yaml
install_neovim_nightly: false  # Use stable version instead
```

Then run:

```bash
ansible-playbook playbooks/site.yml -i inventories/group_vars/production.yml
```

## Scenario 6: Skip Rainfrog (Optional Tool)

```bash
# Skip rainfrog installation if you don't need it
ansible-playbook playbooks/site.yml --skip-tags rainfrog
```

## Scenario 7: Update Only Docker Configuration

If Docker is already installed and you only need updates:

```bash
ansible-playbook playbooks/site.yml --tags docker
```

## Scenario 8: Batch Installation - Different Configs Per Environment

### Create environment-specific playbooks

`playbooks/production.yml`:

```yaml
---
- name: Configure production systems
  hosts: production
  become: yes
  vars:
    install_neovim_nightly: false
    install_rainfrog: false
    add_users_to_docker_group: true
  roles:
    - base_packages
    - docker
    - git
```

`playbooks/development.yml`:

```yaml
---
- name: Configure development systems
  hosts: development
  become: yes
  roles:
    - base_packages
    - docker
    - neovim
    - git
    - shell
    - rainfrog
```

### Run specific environment

```bash
# Production with minimal tools
ansible-playbook playbooks/production.yml

# Development with full toolkit
ansible-playbook playbooks/development.yml
```

## Scenario 9: Dry-Run Before Applying Changes

```bash
# Check what would be changed without making changes
ansible-playbook playbooks/site.yml --check

# Also show differences
ansible-playbook playbooks/site.yml --check --diff
```

## Scenario 10: Rolling Updates (Serial Execution)

For critical infrastructure, update one host at a time:

```bash
# Update 1 host, wait for completion, then next host
ansible-playbook playbooks/site.yml --serial 1

# Update 2 hosts at a time
ansible-playbook playbooks/site.yml --serial 2
```

## Scenario 11: Add New User After Initial Setup

If you need to configure zsh for a new user added to the system:

1. Add user to `target_users` in `inventories/group_vars/all.yml`
2. Run shell role only:

```bash
ansible-playbook playbooks/site.yml --tags shell
```

## Scenario 12: Verify Installation

Check what was installed:

```bash
# Check Docker
ansible all -i inventories/hosts -m shell -a "docker --version"

# Check Neovim
ansible all -i inventories/hosts -m shell -a "nvim --version | head -1"

# Check Zsh
ansible all -i inventories/hosts -m shell -a "zsh --version"
```

## Scenario 13: Targeted Debugging

Run with maximum verbosity for debugging:

```bash
# Very verbose output
ansible-playbook playbooks/site.yml -vvv

# Save debug output to file
ansible-playbook playbooks/site.yml -vvv > debug.log 2>&1
```

## Scenario 14: Install on Specific Host Groups

```bash
# Only Debian-based systems
ansible-playbook playbooks/site.yml -l debian_family

# Only RedHat-based systems
ansible-playbook playbooks/site.yml -l redhat_family

# Specific server
ansible-playbook playbooks/site.yml -l prod1
```

## Scenario 15: Create Custom Inventory for Testing

Create `inventories/test.ini`:

```ini
[test]
test-server ansible_host=192.168.100.50 ansible_user=testuser
```

Run against test inventory:

```bash
ansible-playbook playbooks/site.yml -i inventories/test.ini
```

## Tips & Tricks

### Parallel Execution (Speed Up)

```bash
# Run on 5 hosts in parallel (default: unlimited)
ansible-playbook playbooks/site.yml -f 5
```

### Skip Sudo Prompts

If using passwordless sudo:

```bash
# No prompt needed
ansible-playbook playbooks/site.yml
```

If using password:

```bash
# Prompt for sudo password
ansible-playbook playbooks/site.yml -K

# Or use -k for SSH password
ansible-playbook playbooks/site.yml -k
```

### List All Available Tags

```bash
ansible-playbook playbooks/site.yml --list-tags
```

### List All Tasks

```bash
ansible-playbook playbooks/site.yml --list-tasks
```

### Run Handlers Only

After making manual changes, run handlers:

```bash
ansible-playbook playbooks/site.yml --tags always
```

## Troubleshooting Common Scenarios

### "Permission denied" Errors

Ensure SSH key permissions:

```bash
chmod 600 ~/.ssh/your-key.pem
```

### "No module named ansible" with Python 3

Install for Python 3:

```bash
python3 -m pip install ansible
```

### Target machine doesn't have Python 3

Add to inventory:

```ini
[all]
server ansible_python_interpreter=/usr/bin/python
```

### Want to rollback changes

Ansible is idempotent, so re-running will fix drift:

```bash
ansible-playbook playbooks/site.yml  # Repairs to expected state
```

### Installation hangs or takes too long

Increase timeout:

```bash
# Edit ansible.cfg
timeout = 120  # 2 minutes

# Or via command line
ansible-playbook playbooks/site.yml -e timeout=120
```

See README.md for complete documentation.
