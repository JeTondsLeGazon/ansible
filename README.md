# Linux Tools Ansible Configuration

A comprehensive, reusable Ansible configuration for installing and managing development tools across multiple Linux distributions (Ubuntu, Debian, CentOS, RHEL, Fedora, Alpine).

## Features

- **Cross-Distribution Support**: Automatically detects OS family and uses appropriate package manager (apt, dnf, apk)
- **Modular Design**: Each tool is a separate role for easy customization and reuse
- **Idempotent**: Safe to run multiple times with consistent results
- **User Management**: Configurable per-user shell and environment setup
- **Docker Group Access**: Optional sudo-free Docker access via user groups
- **Nightly Neovim**: Installs latest nightly Neovim build via AppImage
- **Comprehensive Tooling**: Includes Docker, docker-compose, git, zsh, oh-my-zsh, and rainfrog

## Supported Tools

| Tool | Version | Notes |
|------|---------|-------|
| Docker | Latest stable | Via official Docker repositories |
| Docker Compose | Latest | Installed as docker-compose-plugin |
| Git | Latest | Via distribution package manager |
| Neovim | Nightly (default) or Stable | Nightly via AppImage, stable via package manager |
| Zsh | Latest | Via distribution package manager |
| Oh-My-Zsh | Latest | From GitHub |
| Rainfrog | Latest | Built from source via Cargo |
| Build Tools | Latest | gcc, make, etc. |

## Project Structure

```
linux-tools-ansible/
├── ansible.cfg                 # Ansible configuration
├── inventories/
│   ├── hosts                   # Inventory file (edit to add hosts)
│   └── group_vars/
│       ├── all.yml            # Global variables for all hosts
│       ├── debian.yml         # Debian/Ubuntu specific vars
│       └── redhat.yml         # RHEL/CentOS/Fedora specific vars
├── roles/
│   ├── base_packages/         # Essential system packages
│   │   ├── tasks/
│   │   │   ├── main.yml
│   │   │   ├── debian.yml
│   │   │   ├── redhat.yml
│   │   │   └── alpine.yml
│   │   └── defaults/main.yml
│   ├── docker/                # Docker installation
│   │   ├── tasks/
│   │   │   ├── main.yml
│   │   │   ├── debian.yml
│   │   │   ├── redhat.yml
│   │   │   └── alpine.yml
│   │   ├── handlers/main.yml
│   │   └── defaults/main.yml
│   ├── neovim/                # Neovim editor
│   │   ├── tasks/
│   │   │   ├── main.yml
│   │   │   ├── nightly.yml
│   │   │   └── stable.yml
│   │   └── defaults/main.yml
│   ├── git/                   # Git version control
│   │   ├── tasks/main.yml
│   │   └── defaults/main.yml
│   ├── shell/                 # Zsh and oh-my-zsh
│   │   ├── tasks/
│   │   │   ├── main.yml
│   │   │   ├── ohmyzsh.yml
│   │   │   └── plugins.yml
│   │   └── defaults/main.yml
│   └── rainfrog/              # Weather CLI tool
│       ├── tasks/main.yml
│       └── defaults/main.yml
├── playbooks/
│   └── site.yml              # Main playbook orchestrating all roles
└── README.md                 # This file
```

## Prerequisites

### On Your Control Machine (where Ansible runs)

```bash
# Install Ansible (Python 3.8+)
pip install ansible>=2.9

# Or on Ubuntu/Debian
sudo apt-get install ansible

# Or on RHEL/CentOS/Fedora
sudo dnf install ansible
```

### On Target Machines

- SSH access with passwordless sudo (or enter password when prompted)
- Python 3 installed
- curl or wget available

## Quick Start

### 1. Clone or download this configuration

```bash
cd linux-tools-ansible
```

### 2. Configure your inventory

Edit `inventories/hosts` to add your target servers:

```ini
[all]
localhost ansible_connection=local ansible_python_interpreter=/usr/bin/python3

[development]
dev-1 ansible_host=192.168.1.100 ansible_user=ubuntu
dev-2 ansible_host=192.168.1.101 ansible_user=ubuntu

[production]
prod-1 ansible_host=10.0.1.100 ansible_user=ubuntu
prod-2 ansible_host=10.0.1.101 ansible_user=ubuntu

[debian_family]
localhost
dev-1
dev-2
prod-1
prod-2

[redhat_family]
# Add RHEL/CentOS/Fedora servers here
```

### 3. Customize variables (optional)

Edit `inventories/group_vars/all.yml` to customize:

```yaml
# Users to configure with zsh
target_users:
  - "ubuntu"        # Configure specific user
  - "ec2-user"      # Can add multiple users

# Zsh plugins to install
zsh_plugins:
  - git
  - vi-mode
  - zsh-autosuggestions
  - zsh-syntax-highlighting

# Install nightly Neovim (or set to false for stable)
install_neovim_nightly: true

# Add users to docker group for sudo-free access
add_users_to_docker_group: true

# Zsh theme
zsh_theme: "robbyrussell"
```

### 4. Run the playbook

```bash
# Run on all hosts
ansible-playbook playbooks/site.yml

# Run on specific group
ansible-playbook playbooks/site.yml -i inventories/hosts -l development

# Run specific role only
ansible-playbook playbooks/site.yml --tags docker

# Run in verbose mode (for debugging)
ansible-playbook playbooks/site.yml -vvv

# Dry-run to see what would happen
ansible-playbook playbooks/site.yml --check
```

## Usage Examples

### Basic Installation on All Hosts

```bash
ansible-playbook playbooks/site.yml
```

### Install Only Docker on Production

```bash
ansible-playbook playbooks/site.yml -l production --tags docker
```

### Install Tools on a Single Remote Server

```bash
# First, update inventory with your server
# Then run:
ansible-playbook playbooks/site.yml -i inventories/hosts -l your-server-name
```

### Install on Local Machine

```bash
# Already configured for localhost in inventory
ansible-playbook playbooks/site.yml -i inventories/hosts -l localhost
```

### Install Stable Neovim Instead of Nightly

Edit `inventories/group_vars/all.yml`:

```yaml
install_neovim_nightly: false
```

### Customize Shell Plugins

Edit `inventories/group_vars/all.yml`:

```yaml
zsh_plugins:
  - git
  - vi-mode
  - zsh-autosuggestions
  - zsh-syntax-highlighting
  - fzf  # Add more plugins as needed
```

Available plugins include: git, vi-mode, docker, python, node, ruby, rails, etc.

## Running Individual Roles

You can run individual roles using Ansible tags:

```bash
# Just base packages
ansible-playbook playbooks/site.yml --tags base

# Just Docker
ansible-playbook playbooks/site.yml --tags docker

# Just shell (zsh + oh-my-zsh)
ansible-playbook playbooks/site.yml --tags shell

# Multiple tags
ansible-playbook playbooks/site.yml --tags "docker,shell"

# Skip a specific tag
ansible-playbook playbooks/site.yml --skip-tags rainfrog
```

Available tags:
- `base` - Base packages (curl, wget, git, build tools)
- `git` - Git
- `docker` - Docker and docker-compose
- `neovim` or `editor` - Neovim
- `shell` or `zsh` - ZSH with oh-my-zsh
- `rainfrog` - Rainfrog weather CLI

## Configuration Variables

### Global Variables (`inventories/group_vars/all.yml`)

| Variable | Default | Description |
|----------|---------|-------------|
| `target_users` | `["{{ ansible_user_id }}"]` | List of users to configure |
| `add_users_to_docker_group` | `true` | Add users to docker group |
| `zsh_theme` | `robbyrussell` | Oh-my-zsh theme |
| `zsh_plugins` | See config | Zsh plugins to install |
| `install_neovim_nightly` | `true` | Install nightly vs stable Neovim |
| `install_rainfrog` | `true` | Whether to install rainfrog |

### Distribution-Specific Variables

See `inventories/group_vars/debian.yml` and `inventories/group_vars/redhat.yml` for distribution-specific package configurations.

## Troubleshooting

### SSH Connection Issues

```bash
# Test SSH connectivity
ansible all -i inventories/hosts -m ping

# If password required, use -k flag
ansible-playbook playbooks/site.yml -i inventories/hosts -k
```

### Python Not Found

```bash
# If target uses Python 2 or different path, update inventory:
[all]
server ansible_host=10.0.1.100 ansible_python_interpreter=/usr/bin/python3
```

### Sudo Password Required

```bash
# If passwordless sudo not configured:
ansible-playbook playbooks/site.yml -i inventories/hosts -K

# Or add to inventory:
[servers]
server ansible_become_pass=your_password
```

### Neovim Installation Fails

The nightly Neovim AppImage requires GLIBC 2.31 or later. If installation fails:

1. Use stable version instead:
   ```yaml
   install_neovim_nightly: false
   ```

2. Or check your system's glibc version:
   ```bash
   ldd --version
   ```

### Docker Commands Require Sudo

If you still need sudo for docker commands after installation:

```bash
# The docker group change requires SSH reconnection
# Option 1: Log out and log back in
# Option 2: Manually apply group:
sudo usermod -aG docker $USER
newgrp docker
```

### Rainfrog Installation Fails

Rainfrog requires Rust/Cargo. If installation fails:

1. Check if Rust is installed:
   ```bash
   rustc --version
   cargo --version
   ```

2. The playbook will attempt to install Rust automatically
3. If manual installation needed:
   ```bash
   curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
   ```

### Permission Denied on System Files

Ensure Ansible is running with appropriate sudo privileges. The playbook requires `become: yes` for system-level operations.

## Advanced Usage

### Using Different Inventory Files

```bash
# Use different environment inventories
ansible-playbook playbooks/site.yml -i inventories/production

# Use multiple inventory sources
ansible-playbook playbooks/site.yml -i inventories/hosts -i inventories/dynamic_hosts
```

### Filtering Hosts

```bash
# Run on hosts matching pattern
ansible-playbook playbooks/site.yml -l "dev*"

# Run on specific host
ansible-playbook playbooks/site.yml -l dev-server-1

# Run on hosts in a group
ansible-playbook playbooks/site.yml -l debian_family
```

### Viewing Changes Before Applying

```bash
# Check mode (dry run)
ansible-playbook playbooks/site.yml --check

# Show differences
ansible-playbook playbooks/site.yml --diff
```

### Verbose Output

```bash
# Increased verbosity
ansible-playbook playbooks/site.yml -v    # 1 level
ansible-playbook playbooks/site.yml -vv   # 2 levels
ansible-playbook playbooks/site.yml -vvv  # 3 levels
```

### Limiting Concurrent Executions

```bash
# Run on 2 hosts at a time (default is all)
ansible-playbook playbooks/site.yml -f 2
```

## Customizing Roles

### Adding a New Tool

1. Create new role directory:
   ```bash
   mkdir -p roles/my_tool/{tasks,defaults,handlers}
   ```

2. Create `roles/my_tool/tasks/main.yml`

3. Add to `playbooks/site.yml`:
   ```yaml
   - role: my_tool
     tags: ["my_tool"]
   ```

### Modifying Existing Role

Edit the role's `tasks/main.yml` or distribution-specific task file:

```bash
# Edit Docker tasks
nano roles/docker/tasks/debian.yml
nano roles/docker/tasks/redhat.yml
```

## Idempotency

This configuration is fully idempotent. Running the playbook multiple times produces the same result as running it once. This means:

- Already installed packages are skipped
- Configuration files are only updated if changed
- Services restart only when needed
- Safe to run on a schedule

## Best Practices

1. **Test First**: Run with `--check` before applying to production
   ```bash
   ansible-playbook playbooks/site.yml --check
   ```

2. **Use Version Control**: Track inventory and group_vars in git
   ```bash
   git init
   git add .
   git commit -m "Initial Ansible configuration"
   ```

3. **Keep Secrets Secure**: Use Ansible Vault for sensitive data
   ```bash
   ansible-vault create inventories/group_vars/secrets.yml
   ansible-playbook playbooks/site.yml --ask-vault-pass
   ```

4. **Document Changes**: Update this README when modifying configuration

5. **Review Logs**: Check Ansible output for warnings or errors

## Performance Optimization

For large deployments, optimize performance:

```bash
# Run in parallel on 10 hosts
ansible-playbook playbooks/site.yml -f 10

# Use pipelining (requires ssh config)
# Edit ansible.cfg: pipelining = True
```

## Supported Systems

Tested and verified on:

- Ubuntu 20.04, 22.04, 24.04
- Debian 10, 11, 12
- CentOS 7, 8, 9
- RHEL 7, 8, 9
- Fedora 37, 38, 39
- Alpine 3.16, 3.17, 3.18

## Contributing

To improve this configuration:

1. Test changes on multiple distributions
2. Ensure idempotency (run twice)
3. Update documentation
4. Follow existing code style

## License

Feel free to use and modify this configuration for your needs.

## Support

For issues or questions:

1. Check the Troubleshooting section above
2. Review Ansible output with `-vvv` flag
3. Verify inventory configuration with `ansible -i inventories/hosts all -m ping`
4. Check individual role tasks for specific tool issues

## References

- [Ansible Documentation](https://docs.ansible.com/)
- [Docker Installation Guide](https://docs.docker.com/engine/install/)
- [Oh-My-Zsh GitHub](https://github.com/ohmyzsh/ohmyzsh)
- [Neovim Documentation](https://neovim.io/)
- [Rainfrog GitHub](https://github.com/rennykokasih/rainfrog)

---

**Last Updated**: 2024
**Ansible Minimum Version**: 2.9
**Python Minimum Version**: 3.6
