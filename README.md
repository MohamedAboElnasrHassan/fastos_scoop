# FastOS Scoop Bucket

A custom [Scoop](https://scoop.sh) bucket for FastOS ecosystem tools and dependencies.

## Installation

### 1. Install Scoop (if not already installed)
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
Invoke-RestMethod -Uri https://get.scoop.sh | Invoke-Expression
```

### 2. Add FastOS Scoop Bucket
```powershell
scoop bucket add fastos_scoop https://github.com/MohamedAboElnasrHassan/fastos_scoop
```

### 3. Install FastOS and all dependencies
```powershell
# Install all FastOS requirements at once
scoop install fastos-bundle

# Or install individually
scoop install git
scoop install fastos-setup
scoop install nixos-wsl
scoop install wireguard
```

## Available Packages

### Core Tools
- **fastos-setup**: FastOS installer and management tool
- **fastos-bundle**: Meta-package that installs all FastOS requirements
- **nixos-wsl**: NixOS WSL distribution for FastOS

### Network Tools
- **wireguard**: WireGuard VPN manager with PowerShell GUI

## Package Descriptions

### fastos-setup
The main FastOS setup tool that automates the installation and configuration of all required components for the FastOS environment.

### fastos-bundle
A meta-package that depends on all required components for FastOS. Installing this package will automatically install:
- Git for Windows
- FastOS Setup tool
- NixOS WSL distribution
- WireGuard Manager

### nixos-wsl
NixOS distribution packaged for Windows Subsystem for Linux. This provides the base Linux environment for FastOS.

### wireguard
A PowerShell GUI application for managing WireGuard VPN connections. Features include:
- Installation/uninstallation of WireGuard
- Key pair generation
- Configuration file creation
- Tunnel management (start/stop)
- Service control

## Usage

After installation, you can use the following commands:

```powershell
# Start FastOS Setup
fastos

# Start WireGuard Manager
fastwg

# Update FastOS components
scoop update fastos-setup
scoop update wireguard
```

## Creating a New Release

To create a new release of FastOS packages:

1. Update the version number in the appropriate JSON file(s)
2. Create a GitHub release with the corresponding ZIP file(s)
3. Update the hash values in the JSON file(s)
4. Commit and push the changes

## Contributing

Feel free to submit issues or pull requests to improve the FastOS Scoop bucket.