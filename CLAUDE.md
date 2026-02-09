# CLAUDE.md - Bento Repository Guide for AI Assistants

## Project Overview

**Bento** is a project that encapsulates Packer templates for building Vagrant baseboxes. Originally created by Opscode (now Chef Software), this repository automates the creation of virtual machine images for various Linux distributions and operating systems that can be used with Vagrant.

### Purpose
- Build consistent, reproducible Vagrant baseboxes using Packer
- Support multiple OS distributions (Ubuntu, CentOS, Debian, Fedora, FreeBSD, RHEL)
- Support both 32-bit (i386) and 64-bit (amd64/x86_64) architectures
- Support multiple virtualization platforms (VirtualBox, VMware)
- Provide provisionerless boxes (Chef/Puppet installed separately via plugins)

### Template Inventory
**29 Packer templates** across 6 OS families:
- **Ubuntu:** 10 templates (10.04, 12.04, 12.10, 13.04, 13.10 - each in i386 and amd64)
- **Fedora:** 6 templates (18, 19, 20 - each in i386 and x86_64)
- **CentOS:** 4 templates (5.10, 6.4 - each in i386 and x86_64)
- **Debian:** 4 templates (6.0.8, 7.2.0 - each in i386 and amd64)
- **RHEL:** 4 templates (5.10, 6.4 - each in i386 and x86_64)
- **FreeBSD:** 1 template (9.1 amd64 only)

### Historical Context
- Originally converted from veewee definitions
- Based on work by Tim Dysinger's basebox project
- Uses "Don't Repeat Yourself" (DRY) principles for modularity
- Legacy veewee definitions still present but deprecated

## Repository Structure

```
bento/
├── packer/                    # Primary Packer templates (actively maintained)
│   ├── *.json                 # Packer build templates (one per OS/version/arch)
│   ├── http/                  # Preseed/kickstart configs served via HTTP
│   │   ├── ubuntu-*/
│   │   ├── centos-*/
│   │   ├── debian-*/
│   │   └── fedora-*/
│   └── scripts/               # Provisioning scripts
│       ├── common/            # Shared scripts (vagrant, vmtools, chef, etc.)
│       ├── ubuntu/            # Ubuntu-specific scripts
│       ├── centos/            # CentOS-specific scripts
│       ├── debian/            # Debian-specific scripts
│       ├── fedora/            # Fedora-specific scripts
│       ├── freebsd/           # FreeBSD-specific scripts
│       ├── suse/              # SUSE-specific scripts
│       └── windows/           # Windows-specific scripts
├── builds/                    # Build output directory (gitignored)
│   ├── virtualbox/            # VirtualBox builds
│   └── vmware/                # VMware builds
├── templates/                 # Legacy templates (deprecated)
├── definitions/               # Legacy veewee definitions (deprecated)
├── Thorfile                   # Thor task automation
├── Gemfile                    # Ruby dependencies (vagrant, veewee)
├── LICENSE                    # Apache 2.0 license
└── README.md                  # User-facing documentation
```

## Key Components

### 1. Packer JSON Templates (`packer/*.json`)

**Naming Convention:** `{os}-{version}-{architecture}.json`
- Examples: `ubuntu-12.04-amd64.json`, `centos-6.4-i386.json`
- Architecture suffixes: `i386` (32-bit), `amd64` or `x86_64` (64-bit)

**Structure:**
```json
{
  "variables": {
    "chef_version": "provisionerless"  // Can be version or "provisionerless"
  },
  "builders": [
    // VirtualBox and VMware builder configurations
  ],
  "provisioners": [
    // Shell scripts for system configuration
  ],
  "post-processors": [
    // Vagrant box packaging
  ]
}
```

**Key Elements:**
- `builders`: Defines VirtualBox and/or VMware VM configurations
  - Boot commands for automated installation
  - ISO URLs and checksums
  - VM specifications (memory, CPUs, disk size)
  - SSH credentials (typically vagrant/vagrant)
- `provisioners`: Shell scripts executed in order
  - OS-specific update/networking scripts first
  - Common scripts (sshd, sudoers, vagrant, vmtools)
  - Chef installation (if not provisionerless)
  - Cleanup and minimization scripts last
- `post-processors`: Package as Vagrant box
  - Output to `builds/{provider}/opscode_{os}-{version}_chef-{version}.box`

### 2. Provisioning Scripts (`packer/scripts/`)

**Directory Structure:**
```
scripts/
├── common/       # 7 scripts - work across all OSes
├── ubuntu/       # 4 scripts - Ubuntu-specific
├── debian/       # 4 scripts - Debian-specific
├── centos/       # 1 script - CentOS-specific
├── fedora/       # 2 scripts - Fedora-specific (includes shutdown.sh)
├── freebsd/      # 2 scripts - FreeBSD-specific (includes .csh script)
├── suse/         # 1 script - SUSE-specific
└── windows/      # 3 scripts - Windows (legacy .bat files)
```

**Common Scripts (packer/scripts/common/):**
1. `sshd.sh` - Adds `UseDNS no` to `/etc/ssh/sshd_config`
2. `vagrant.sh` - Downloads Vagrant insecure public key from GitHub, sets up `/home/vagrant/.ssh/`
3. `vmtools.sh` - Detects builder type and installs VirtualBox Guest Additions or VMware Tools
4. `chef.sh` - Checks `CHEF_VERSION` variable; skips if "provisionerless", otherwise installs Chef
5. `sudoers.sh` - Base sudoers configuration (rarely used; OS-specific versions more common)
6. `minimize.sh` - Writes zeros to disk with `dd if=/dev/zero of=/EMPTY bs=1M` to reduce box size
7. `shutdown.sh` - Generic shutdown script

**OS-Specific Scripts:**
- `update.sh` - Package updates (apt-get/yum + kernel headers for guest additions)
- `networking.sh` - Remove udev persistent network rules (prevents NIC naming issues)
- `cleanup.sh` - Remove unnecessary packages, clean package cache, remove ISOs
- `sudoers.sh` - Configure passwordless sudo (syntax differs by OS)

**Script Execution Context:**
- Run with sudo privileges via `execute_command` in template
- Environment variable `CHEF_VERSION` passed from template to all scripts
- FreeBSD uses C Shell (csh) instead of bash - note `.csh` extension
- Execute in order defined in template's provisioners section

**Execute Command Patterns:**
- **Ubuntu/Debian:** `echo 'vagrant' | {{.Vars}} sudo -S -E bash '{{.Path}}'`
- **CentOS/RHEL/Fedora:** `echo 'vagrant' | {{.Vars}} sudo -S -E bash '{{.Path}}'`
- **FreeBSD:** `cat '{{.Path}}' | su -` (uses C shell context)

### 3. HTTP Directory (`packer/http/`)

Contains automated installation configuration files served to VMs during boot via Packer's built-in HTTP server.

**14 Configuration Directories:**
- 6 Ubuntu versions: 10.04, 10.10, 12.04, 12.10, 13.04, 13.10
- 2 Debian versions: 6.0.8, 7.2.0
- 2 CentOS versions: 5.10, 6.4
- 3 Fedora versions: 18, 19, 20
- 1 FreeBSD version: 9.1

**File Types:**

**Ubuntu/Debian - preseed.cfg:**
- Debian Installer (d-i) protocol configuration
- Key settings:
  - Mirror configuration (uses kernel.org or official mirrors)
  - Automated partitioning with LVM
  - User creation (vagrant user, uid 900)
  - Package selection (openssh-server, build-essential, linux-headers, dkms)
  - Locale and timezone (en_US.UTF-8, UTC)
  - Unattended security updates
- Debian 7.2.0 adds early_command to prevent automatic VirtualBox additions install
- Preseed format: `d-i {component} {key} {type} {value}`

**CentOS/Fedora/RHEL - ks.cfg:**
- Kickstart configuration for Red Hat-based systems
- Key settings:
  - Installation method (cdrom)
  - Network configuration (DHCP, bootproto=dhcp)
  - Root password (encrypted)
  - Firewall and SELinux configuration
  - Partition/LVM setup
  - Package groups (@core, @base, @development)
  - %post section for user creation and sudo setup
- More complex LVM configurations in newer versions (CentOS 6.4, Fedora 20)

**FreeBSD - install.sh:**
- Shell script (#!/bin/sh -x) executed during installation
- Complex ZFS pool and filesystem setup
- GPT partition table creation
- Multiple ZFS datasets with compression (lzjb algorithm)
- Kernel and distribution extraction from media
- RC configuration for sshd, dumpdev services
- ZFS-based swap (2GB zvol)
- User account creation with proper wheel group permissions

These files are accessed via `http://{{ .HTTPIP }}:{{ .HTTPPort }}/{os}-{version}/` in boot commands.

### 4. Thor Tasks (`Thorfile`)

Automation commands for build management:

```ruby
thor packer:validate              # Validate all Packer templates
thor packer:build                 # Build boxes with filtering options
thor packer:clean cache          # Clean packer cache
thor packer:clean boxes          # Remove built .box files
```

**Build Options:**
- `--os=<name>` - Filter by OS (ubuntu, centos, etc.)
- `--ver=<version>` - Filter by version (12.04, 6.4, etc.)
- `--bits=<32|64>` - Filter by architecture
- `--only=<virtualbox|vmware>` - Build for specific provider

## Development Workflows

### Adding a New OS Version

1. **Create Packer Template**
   - Copy similar OS template: `cp packer/ubuntu-12.04-amd64.json packer/ubuntu-14.04-amd64.json`
   - Update ISO URL and checksum
   - Update version references in output path
   - Adjust boot commands if needed

2. **Create HTTP Configuration**
   - Create directory: `packer/http/ubuntu-14.04/`
   - Add `preseed.cfg` or equivalent
   - Update boot command to reference new directory

3. **Update/Verify Scripts**
   - Check if existing scripts work for new version
   - Create OS-specific scripts if needed in `packer/scripts/ubuntu/`
   - Update script references in JSON template

4. **Validate and Test**
   ```bash
   cd packer
   packer validate ubuntu-14.04-amd64.json
   packer build ubuntu-14.04-amd64.json
   ```

5. **Document**
   - Add to README.md basebox list
   - Update version information

### Modifying Existing Templates

1. **Always validate first**
   ```bash
   thor packer:validate
   ```

2. **Make incremental changes**
   - Modify one aspect at a time (provisioner, builder config, etc.)
   - Test after each change

3. **Update both VirtualBox and VMware builders**
   - Keep configurations consistent
   - Account for provider-specific differences

4. **Test builds**
   ```bash
   packer build -only=virtualbox <template>.json
   packer build -only=vmware <template>.json
   ```

### Updating Scripts

**Guidelines:**
- Keep common scripts truly common (work across all OSes)
- Put OS-specific logic in OS-specific directories
- Test scripts standalone when possible
- Use POSIX-compliant shell syntax for portability
- Handle Chef version variable: `${CHEF_VERSION}`
- Always clean up temporary files

**Script Template:**
```bash
#!/bin/bash
# Purpose: Brief description

# Error handling
set -e

# Main logic here

# Cleanup
exit 0
```

## Naming Conventions

### Files
- **Packer templates**: `{os}-{version}-{arch}.json`
  - OS: lowercase (ubuntu, centos, debian, fedora, rhel, freebsd)
  - Version: exact release (12.04, 6.4, 7.2.0)
  - Arch: i386, amd64, or x86_64
- **Scripts**: `{function}.sh` (lowercase, descriptive)
- **HTTP configs**: Match template directory name

### Box Names
Output format: `opscode_{os}-{version}_chef-{chef_version}.box`
- Example: `opscode_ubuntu-12.04_chef-provisionerless.box`
- Provisionerless boxes: `chef_version` = "provisionerless"
- Versioned Chef: `chef_version` = "11.4.4" (or specific version)

### Variables
- Use snake_case for template variables
- Standard variable: `chef_version`
- Environment variables in scripts: `CHEF_VERSION`, `PACKER_VERSION`

## Important Patterns and Conventions

### 1. Vagrant User Setup
- Default user: `vagrant`
- Default password: `vagrant`
- Passwordless sudo configured
- Vagrant insecure public key installed from GitHub
- SSH timeout: 10000s (generous for slow builds)

### 2. VM Specifications
**Standard configurations:**
- Memory (varies by OS):
  - **384MB**: Standard Linux boxes (Ubuntu, Debian)
  - **480MB**: CentOS/RHEL boxes
  - **512MB**: Fedora 20 boxes
  - **768MB**: FreeBSD 9.1 (higher due to ZFS filesystem)
- CPUs: 1 (all boxes)
- Disk:
  - **40960MB (40GB)**: Standard for all Linux distributions
  - **10140MB (~10GB)**: FreeBSD 9.1 (smaller, ZFS-optimized)
- SSH port: 22

### 3. Boot Commands
- Use `<wait>` tags for timing
- Reference preseed/kickstart via HTTP server
- Configure networking and locale during boot
- Use noninteractive mode

**Boot Command Patterns:**

**Ubuntu/Debian (Preseed):**
```
/install/vmlinuz auto preseed/url=http://{{.HTTPIP}}:{{.HTTPPort}}/ubuntu-12.04/preseed.cfg
```
- Uses debian-installer (d-i) parameters
- Includes keyboard, locale, and network configuration in boot command
- Longer boot command with many inline parameters

**CentOS/Fedora/RHEL (Kickstart):**
```
<tab> text ks=http://{{.HTTPIP}}:{{.HTTPPort}}/centos-6.4/ks.cfg
```
- Simpler boot command - most config in ks.cfg file
- Uses `text` mode for non-interactive installation
- Kickstart file handles all installation parameters

**FreeBSD (Custom Script):**
```
Multi-line boot sequence with kernel loading, ZFS setup, network config
```
- Most complex boot command (15+ lines)
- Manual disk setup and ZFS pool configuration
- Loads kernel modules and sets boot parameters

### 4. Provisioning Order

**Ubuntu/Debian sequence:**
1. `update.sh` (OS-specific) - apt-get update/upgrade + kernel headers
2. `common/sshd.sh` - Add UseDNS no to SSH config
3. `networking.sh` (OS-specific) - Remove udev persistent net rules
4. `sudoers.sh` (OS-specific) - Configure passwordless sudo
5. `common/vagrant.sh` - Install Vagrant insecure SSH key
6. `common/vmtools.sh` - Install VirtualBox/VMware tools
7. `common/chef.sh` - Install Chef (if not provisionerless)
8. `cleanup.sh` (OS-specific) - apt-get autoremove/clean
9. `common/minimize.sh` - Zero out free space (MUST BE LAST)

**CentOS/RHEL/Fedora sequence:**
1. `common/sshd.sh` - SSH configuration
2. `common/vagrant.sh` - Vagrant key
3. `common/vmtools.sh` - VM tools
4. `common/chef.sh` - Chef installation
5. `cleanup.sh` (OS-specific) - yum clean + udev rules
6. `common/minimize.sh` - Disk minimization (LAST)

**FreeBSD sequence:**
1. `freebsd/postinstall.csh` - CSH script for FreeBSD setup
2. `freebsd/cleanup.sh` - Remove ports/updates/backups
3. `common/minimize.sh` - Disk minimization (LAST)

**CRITICAL:** `minimize.sh` MUST always be the last script executed!

### 5. ISO Management
- Use official distribution ISO URLs
- Checksum types used:
  - **SHA1**: Most common (Ubuntu, Debian, CentOS, RHEL, Fedora)
  - **MD5**: FreeBSD 9.1
  - Always specify `iso_checksum_type` to match
- ISOs cached in `packer_cache/` (gitignored)
- Typical ISO sizes: 600MB-4GB depending on distribution

### 6. Build Artifacts
- Boxes output to `builds/{provider}/`
- Naming includes OS, version, and Chef version
- Gitignored to prevent repo bloat

## Testing and Validation

### Pre-build Validation
```bash
# Validate single template
packer validate packer/ubuntu-12.04-amd64.json

# Validate all templates
thor packer:validate
```

### Build Testing
```bash
# Test build (single provider)
cd packer
packer build -only=virtualbox ubuntu-12.04-amd64.json

# Test with Vagrant
vagrant box add opscode-ubuntu-12.04 ../builds/virtualbox/opscode_ubuntu-12.04_chef-provisionerless.box
vagrant init opscode-ubuntu-12.04
vagrant up
vagrant ssh
# Verify configuration
vagrant destroy
```

### Verification Checklist
- [ ] Vagrant user can sudo without password
- [ ] SSH key authentication works
- [ ] VM tools installed and functional
- [ ] Network configured correctly
- [ ] Expected packages installed
- [ ] Chef installed (if not provisionerless)
- [ ] Box size reasonable (minimized)

## Common Operations

### Building Boxes

```bash
# Build all Ubuntu boxes
thor packer:build --os=ubuntu

# Build specific version
thor packer:build --os=ubuntu --ver=12.04

# Build 64-bit boxes only
thor packer:build --bits=64

# Build for specific provider
thor packer:build --os=centos --only=virtualbox
```

### Cleaning Up

```bash
# Remove cached ISOs and build artifacts
thor packer:clean cache

# Remove built .box files
thor packer:clean boxes

# Manual cleanup
rm -rf packer/packer_cache/*
rm -f packer/*.box
```

### Bundle Management

```bash
# Install Ruby dependencies
bundle install

# Update dependencies
bundle update
```

## Architecture-Specific Notes

### 32-bit vs 64-bit
- Separate templates for each architecture
- 32-bit: `i386` suffix
- 64-bit: `amd64` (Debian/Ubuntu) or `x86_64` (RHEL/CentOS/Fedora)
- Adjust guest OS type in builders
- Use correct ISO for architecture

### FreeBSD Considerations
FreeBSD has significant differences from Linux boxes:

**VM Configuration:**
- Memory: 768MB (vs 384-512MB for Linux) - higher due to ZFS requirements
- Disk: 10140MB (~10GB) vs 40960MB (40GB) for Linux
- Checksum type: MD5 instead of SHA1

**Installation:**
- Uses custom shell script (`install.sh`) instead of preseed/kickstart
- Complex boot sequence (15+ lines) with manual kernel loading
- ZFS filesystem setup with multiple datasets
- GPT partition table instead of MBR/LVM
- Compression enabled on ZFS datasets (lzjb algorithm)
- ZFS-based swap (2GB zvol)

**Provisioning:**
- Uses C Shell (csh) scripts: `postinstall.csh` instead of bash
- Different execute command: `cat '{{.Path}}' | su -`
- Only 2 OS-specific scripts (postinstall.csh, cleanup.sh) + minimize.sh
- Package management: `pkg` command vs apt/yum
- Different user management: `pw` command vs useradd/usermod

**Cleanup Specifics:**
- Remove `/usr/ports` tree
- Remove freebsd-update files
- Remove old kernel backups
- Remove core dumps and temporary files

### Windows Considerations
- Legacy veewee definitions only (Packer support was limited)
- Requires WinRM configuration
- Licensing restrictions prevent distribution
- Manual builds required

## Git Workflow

### Branch Strategy
- Main branch for stable templates
- Feature branches: `claude/{feature}-{session-id}`
- Always develop on designated branch

### Commit Messages
```
[Component] Brief description

Detailed explanation if needed:
- Specific changes
- Rationale
- Testing performed
```

Examples:
- `[packer] Add Ubuntu 14.04 LTS template`
- `[scripts] Update Chef installation script for version 12`
- `[thor] Add validation task for all templates`

### Before Committing
1. Run `thor packer:validate`
2. Test build at least one affected template
3. Check for syntax errors
4. Update README.md if adding new boxes

## Troubleshooting Guide

### Common Issues

**Packer validation fails:**
- Check JSON syntax (commas, brackets)
- Verify all required fields present
- Check script paths are correct

**Build hangs at SSH connection:**
- Increase `ssh_wait_timeout`
- Verify boot commands are correct
- Check preseed/kickstart configuration
- Ensure SSH starts automatically

**ISO download fails:**
- Verify ISO URL is accessible
- Check SHA1 checksum matches
- Clear packer cache: `thor packer:clean cache`

**Scripts fail during provisioning:**
- Check script execution order
- Verify script has execute permissions
- Review environment variables
- Check for OS-specific syntax issues

**Box size too large:**
- Ensure cleanup scripts run
- Verify minimize.sh executes last
- Check for large log files or caches

### Debug Mode
```bash
# Enable Packer logging
export PACKER_LOG=1
packer build <template>.json
```

## Best Practices for AI Assistants

### When Modifying Templates

1. **Always read before writing**
   - Read existing template to understand structure
   - Check related scripts before modifying

2. **Maintain consistency**
   - Follow existing naming patterns
   - Keep VirtualBox and VMware configs aligned
   - Use same script order as similar templates

3. **Validate changes**
   - Run `packer validate` after modifications
   - Test builds when possible
   - Check for unintended side effects

4. **Document decisions**
   - Comment non-obvious configurations
   - Update README for new boxes
   - Explain version-specific workarounds

### When Creating Scripts

1. **Use appropriate directory**
   - Common scripts: `/packer/scripts/common/`
   - OS-specific: `/packer/scripts/{os}/`

2. **Follow patterns**
   - Start with shebang: `#!/bin/bash`
   - Use error handling: `set -e`
   - Clean up after yourself

3. **Test independently**
   - Scripts should be idempotent when possible
   - Handle missing dependencies gracefully
   - Provide clear error messages

### When Responding to Users

1. **Understand context**
   - Is this for a new OS version or update?
   - Which providers are needed?
   - Provisionerless or with Chef?

2. **Provide complete solutions**
   - Include all necessary files (template, scripts, http configs)
   - Explain validation and testing steps
   - Show expected outputs

3. **Reference specific files**
   - Use format: `file_path:line_number`
   - Example: `packer/ubuntu-12.04-amd64.json:28`

## Dependencies and Requirements

### System Requirements
- Packer (http://packer.io)
- VirtualBox and/or VMware
- Ruby (for Thor tasks and veewee)
- Bundler

### Ruby Gems (from Gemfile)
- vagrant (v1.3.5)
- veewee (~> 0.3.12)
- vagrant-windows (~> 1.2.1)
- em-winrm (for Windows support)
- rake

### External Resources
- Official distribution ISOs
- Vagrant insecure public key (from GitHub)
- Package repositories (for updates)

## Security Considerations

### Vagrant Insecure Key
- Default boxes use the well-known Vagrant insecure private key
- Users should replace with secure key in production
- This is intentional for development/testing workflow

### Default Credentials
- Username: `vagrant`
- Password: `vagrant`
- Should be changed for production use

### Passwordless Sudo
- Configured for convenience in development
- Should be restricted in production deployments

### SSH Configuration
- PermitRootLogin disabled
- UseDNS disabled for faster connections
- GSSAPIAuthentication disabled

## Additional Resources

- Packer Documentation: http://packer.io/docs
- Vagrant Documentation: http://vagrantup.com/docs
- Original Veewee Project: https://github.com/jedi4ever/veewee
- Chef Documentation: https://docs.chef.io
- Issue Tracker: http://tickets.opscode.com/browse/BENTO

## Quick Reference

### File Locations
- Packer templates: `packer/*.json` (29 files)
- Provisioning scripts: `packer/scripts/{common,os}/` (21 scripts total)
- HTTP configs: `packer/http/{os}-{version}/` (14 directories)
- Build output: `builds/{provider}/`
- Thor tasks: `Thorfile`

### Complete Template List
**Ubuntu (10 templates):**
- ubuntu-10.04-{i386,amd64}.json
- ubuntu-12.04-{i386,amd64}.json
- ubuntu-12.10-{i386,amd64}.json
- ubuntu-13.04-{i386,amd64}.json
- ubuntu-13.10-{i386,amd64}.json

**CentOS (4 templates):**
- centos-5.10-{i386,x86_64}.json
- centos-6.4-{i386,x86_64}.json

**Debian (4 templates):**
- debian-6.0.8-{i386,amd64}.json
- debian-7.2.0-{i386,amd64}.json

**Fedora (6 templates):**
- fedora-18-{i386,x86_64}.json
- fedora-19-{i386,x86_64}.json
- fedora-20-{i386,x86_64}.json

**RHEL (4 templates):**
- rhel-5.10-{i386,x86_64}.json
- rhel-6.4-{i386,x86_64}.json

**FreeBSD (1 template):**
- freebsd-9.1-amd64.json

### Common Commands
```bash
# Validate all templates
thor packer:validate

# Build specific OS
thor packer:build --os=ubuntu --ver=12.04

# Build for one provider
packer build -only=virtualbox ubuntu-12.04-amd64.json

# Clean cache
thor packer:clean cache
```

### Template Quick Start
```bash
# Copy existing template
cp packer/ubuntu-12.04-amd64.json packer/ubuntu-14.04-amd64.json

# Edit key fields: version, ISO URL, ISO checksum, output path
# Create HTTP directory: packer/http/ubuntu-14.04/
# Add preseed.cfg
# Validate
packer validate packer/ubuntu-14.04-amd64.json

# Build
packer build packer/ubuntu-14.04-amd64.json
```

## Important Implementation Details

### Variable Passing
Templates pass the `chef_version` variable to provisioning scripts:
```json
"environment_vars": [ "CHEF_VERSION={{user `chef_version`}}" ]
```
This allows `common/chef.sh` to:
- Skip installation if `CHEF_VERSION="provisionerless"`
- Install specific version if `CHEF_VERSION="11.4.4"`
- Install latest if `CHEF_VERSION` is empty/unset

### Builder Types
Scripts detect provider via `PACKER_BUILDER_TYPE` environment variable:
- `virtualbox` - Installs VirtualBox Guest Additions
- `vmware` - Installs VMware Tools
- Used by `common/vmtools.sh` to determine which tools to install

### Sudoers Configuration Differences
Each OS has slightly different sudoers syntax:

**Ubuntu:** Uses `%admin` group
```bash
echo '%admin ALL=NOPASSWD:ALL' >> /etc/sudoers
```

**Debian:** Uses `%sudo` group with secure_path
```bash
echo '%sudo ALL=NOPASSWD:ALL' >> /etc/sudoers
sed -i "0,/^Defaults\s\+secure_path\b/s/^Defaults secure_path.*$/Defaults:vagrant !secure_path/" /etc/sudoers
```

**CentOS/RHEL/Fedora:** Creates `/etc/sudoers.d/vagrant` file or modifies main sudoers
```bash
echo 'vagrant ALL=(ALL) NOPASSWD: ALL' > /etc/sudoers.d/vagrant
chmod 0440 /etc/sudoers.d/vagrant
```

### Legacy Directories
**templates/** and **definitions/** directories contain:
- Older Packer template formats (templates/)
- Veewee-style definitions with Ruby files (definitions/)
- Use symlinks to shared scripts (.common/, .centos/, .ubuntu/)
- Still present for historical reference
- **Status:** Deprecated - use packer/ directory for active development

The **packer/** directory is the modern, actively maintained location for all templates and scripts.

---

**Last Updated:** 2026-02-09
**Repository:** https://github.com/chef/bento (or fork)
**License:** Apache 2.0
**Maintainer:** Opscode/Chef Software
