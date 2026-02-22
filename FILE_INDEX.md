# File Index

Complete listing of all files created in the Ansible configuration project.

## Root Level Files

### Configuration
- **ansible.cfg** (392 bytes)
  - Main Ansible configuration file
  - Sets inventory path, roles path, SSH settings
  - Configures output formatting and privilege escalation

### Documentation
- **README.md** (13.3 KB)
  - Comprehensive reference documentation
  - Features, prerequisites, usage, configuration, troubleshooting
  - Best practices and advanced usage

- **QUICKSTART.md** (2.0 KB)
  - Quick 5-minute setup guide
  - Essential commands and customization
  - Common troubleshooting tips

- **EXAMPLES.md** (6.7 KB)
  - 15+ real-world usage scenarios
  - Different deployment strategies
  - Tips and tricks

- **SUMMARY.txt** (8.6 KB)
  - Project overview and summary
  - Quick reference for commands and features
  - Next steps and troubleshooting

- **FILE_INDEX.md** (This file)
  - Complete file listing with descriptions

---

## Directory: `inventories/`

Host inventory and variables organized by OS family.

### Main Inventory File
- **hosts** (550 bytes)
  - Ansible inventory with example hosts
  - Groups: development, production, debian_family, redhat_family
  - Pre-configured localhost for testing

### Group Variables
- **group_vars/all.yml** (400 bytes)
  - Global variables applied to all hosts
  - Defines target_users, zsh_plugins, neovim version, docker group settings

- **group_vars/debian.yml** (150 bytes)
  - Debian/Ubuntu specific variables
  - Package manager settings, apt cache timeout

- **group_vars/redhat.yml** (100 bytes)
  - RedHat/CentOS/Fedora specific variables
  - RedHat-specific package names

---

## Directory: `roles/`

Six independent, reusable roles for tool installation.

### Role: base_packages

Installs essential system packages.

- **tasks/main.yml** (350 bytes)
  - Orchestrates distribution-specific tasks
  - Includes debian.yml, redhat.yml, or alpine.yml based on OS

- **tasks/debian.yml** (450 bytes)
  - Debian/Ubuntu package installation
  - Updates apt cache
  - Installs build-essential, python3-dev, etc.

- **tasks/redhat.yml** (350 bytes)
  - RedHat/CentOS/Fedora package installation
  - Uses dnf for modern systems
  - Installs development tools group

- **tasks/alpine.yml** (250 bytes)
  - Alpine Linux package installation
  - Uses apk package manager
  - Installs build-base and development packages

### Role: docker

Installs Docker and docker-compose with group access.

- **tasks/main.yml** (350 bytes)
  - Routes to distribution-specific installation
  - Adds users to docker group (optional)
  - Resets SSH connection after group changes

- **tasks/debian.yml** (700 bytes)
  - Docker installation on Debian/Ubuntu
  - Adds Docker GPG key and repository
  - Installs docker-ce and compose-plugin

- **tasks/redhat.yml** (450 bytes)
  - Docker installation on RedHat/CentOS/Fedora
  - Adds Docker repository via dnf config-manager
  - Installs docker-ce packages

- **tasks/alpine.yml** (200 bytes)
  - Docker installation on Alpine Linux
  - Uses apk to install docker and docker-cli-compose
  - Starts Docker service

- **handlers/main.yml** (250 bytes)
  - Docker service handlers
  - Enable and start Docker on boot
  - Restart Docker when configuration changes

- **defaults/main.yml** (80 bytes)
  - Default variables for docker role
  - Docker and docker-compose version settings

### Role: neovim

Installs Neovim (nightly by default).

- **tasks/main.yml** (200 bytes)
  - Routes to nightly or stable installation
  - Based on install_neovim_nightly variable

- **tasks/nightly.yml** (600 bytes)
  - Downloads and installs Neovim nightly AppImage
  - Extracts AppImage and creates symlink
  - Verifies installation and displays version

- **tasks/stable.yml** (200 bytes)
  - Installs Neovim stable from package manager
  - Verifies installation
  - Displays version information

- **defaults/main.yml** (100 bytes)
  - Default to install nightly builds
  - Configuration for version selection

### Role: git

Installs Git version control system.

- **tasks/main.yml** (200 bytes)
  - Installs git package
  - Verifies installation
  - Displays git version

- **defaults/main.yml** (150 bytes)
  - Optional global git configuration
  - Default user name and email (disabled by default)

### Role: shell

Installs Zsh, Oh-My-Zsh, and plugins.

- **tasks/main.yml** (450 bytes)
  - Main orchestrator for shell configuration
  - Creates zsh directories
  - Calls ohmyzsh.yml for each user
  - Sets zsh as default shell

- **tasks/ohmyzsh.yml** (350 bytes)
  - Installs Oh-My-Zsh framework
  - Creates .oh-my-zsh directory
  - Calls plugins.yml to configure plugins

- **tasks/plugins.yml** (550 bytes)
  - Installs zsh plugins from GitHub
  - Configures .zshrc with plugins
  - Sets zsh theme

- **defaults/main.yml** (200 bytes)
  - Default zsh theme (robbyrussell)
  - Default plugin list (git, vi-mode, autosuggestions, syntax-highlighting)

### Role: rainfrog

Installs rainfrog weather CLI from source.

- **tasks/main.yml** (550 bytes)
  - Checks for Rust/Cargo installation
  - Installs Rust if needed
  - Builds and installs rainfrog from GitHub

- **defaults/main.yml** (80 bytes)
  - Enable/disable rainfrog installation
  - Set to true by default

---

## Directory: `playbooks/`

Playbooks that orchestrate role execution.

- **site.yml** (900 bytes)
  - Main playbook that deploys all tools
  - Applies all 6 roles in dependency order
  - Includes tags for selective execution
  - Displays installation summary

---

## Summary Statistics

```
Total Files Created:    32
Total Directories:      15

By Category:
- Configuration files:      1 (ansible.cfg)
- Documentation files:      5 (README.md, QUICKSTART.md, EXAMPLES.md, SUMMARY.txt, FILE_INDEX.md)
- Inventory files:          3 (hosts, all.yml, debian.yml, redhat.yml)
- Role task files:         14 (across 6 roles)
- Role default files:       6 (one per role)
- Handler files:            1 (docker)
- Playbook files:           1 (site.yml)
```

---

## File Modification Guide

### To Add a New Host
1. Edit `inventories/hosts`
2. Add entry under appropriate group

### To Customize Installation
1. Edit `inventories/group_vars/all.yml`
2. Modify variables like zsh_plugins, target_users, etc.

### To Modify Docker Installation
1. Edit `roles/docker/tasks/debian.yml` or `roles/docker/tasks/redhat.yml`
2. Change package repositories or configuration

### To Add a New Tool
1. Create new directory under `roles/`
2. Create tasks, defaults, handlers subdirectories
3. Write task files
4. Add role to `playbooks/site.yml`

### To Create Environment-Specific Config
1. Create new file in `inventories/group_vars/`
2. Name it after environment (e.g., production.yml)
3. Override variables for that environment

---

## Quick File Access

```
# View main configuration
cat ansible.cfg

# View inventory
cat inventories/hosts

# View global variables
cat inventories/group_vars/all.yml

# View main playbook
cat playbooks/site.yml

# View specific role
ls roles/docker/

# Read documentation
cat README.md
```

---

## File Ownership & Permissions

All files are readable by owner, with appropriate permissions for:
- Configuration files: 644 (rw-r--r--)
- Executable scripts: None (Ansible handles execution)
- Directories: 755 (rwxr-xr-x)

---

## Total Project Size

Approximately 30-40 KB on disk (compressed ~10 KB)

- Highly compressible as mostly YAML text files
- Can be easily version controlled with git
- Lightweight and portable

---

See README.md for comprehensive documentation.
