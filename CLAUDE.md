# CLAUDE.md - Bento Repository Guide for AI Assistants

## Project Overview

**Bento** is a project that encapsulates Packer templates for building Vagrant baseboxes. Originally created by Opscode (now Chef Software), this repository automates the creation of virtual machine images for various Linux distributions and operating systems that can be used with Vagrant.

### Purpose
- Build consistent, reproducible Vagrant baseboxes using Packer
- Support multiple OS distributions (Ubuntu, CentOS, Debian, Fedora, FreeBSD, RHEL)
- Support both 32-bit (i386) and 64-bit (amd64/x86_64) architectures
- Support multiple virtualization platforms (VirtualBox, VMware)
- Provide provisionerless boxes (Chef/Puppet installed separately via plugins)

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

**Common Scripts Pattern:**
1. `update.sh` - System updates (OS-specific)
2. `networking.sh` - Network configuration (OS-specific)
3. `sshd.sh` - SSH daemon configuration
4. `sudoers.sh` - Passwordless sudo setup
5. `vagrant.sh` - Install Vagrant insecure SSH key
6. `vmtools.sh` - Install VirtualBox Guest Additions or VMware Tools
7. `chef.sh` - Install Chef (if not provisionerless)
8. `cleanup.sh` - Remove unnecessary files (OS-specific)
9. `minimize.sh` - Zero out free space to reduce box size

**Script Execution Context:**
- Run with sudo privileges
- Environment variable `CHEF_VERSION` passed from template
- Execute in order defined in template's provisioners section

### 3. HTTP Directory (`packer/http/`)

Contains automated installation configuration files served to VMs during boot:
- **Ubuntu/Debian**: `preseed.cfg` files for unattended installation
- **CentOS/Fedora/RHEL**: Kickstart configuration files
- **FreeBSD**: Installation scripts

These files are accessed via `http://{{ .HTTPIP }}:{{ .HTTPPort }}/` in boot commands.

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
- Memory: 384MB (minimal for base boxes)
- CPUs: 1
- Disk: 40960MB (40GB)
- SSH port: 22

### 3. Boot Commands
- Use `<wait>` tags for timing
- Reference preseed/kickstart via HTTP server
- Configure networking and locale during boot
- Use noninteractive mode

### 4. Provisioning Order
**Critical sequence:**
1. System updates first
2. SSH/network configuration
3. Security setup (sudoers)
4. Vagrant user setup
5. VM tools installation
6. Optional: Chef/configuration management
7. Cleanup operations
8. Disk minimization (last step)

### 5. ISO Management
- Use official distribution ISO URLs
- Always provide SHA1 checksums
- ISOs cached in `packer_cache/` (gitignored)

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
- Different VM configuration (more memory: 512MB vs 384MB)
- Uses `installscript` instead of preseed/kickstart
- Package management differs (pkg vs apt/yum)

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
- Packer templates: `packer/*.json`
- Provisioning scripts: `packer/scripts/{common,os}/`
- HTTP configs: `packer/http/{os}-{version}/`
- Build output: `builds/{provider}/`
- Thor tasks: `Thorfile`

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

---

**Last Updated:** 2025-11-15
**Repository:** https://github.com/chef/bento (assumed)
**License:** Apache 2.0
**Maintainer:** Opscode/Chef Software
