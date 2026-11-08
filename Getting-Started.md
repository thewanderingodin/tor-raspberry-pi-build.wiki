<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Getting Started</span></h1><p><span>This guide walks you through downloading, verifying, and compiling Tor from source on a Raspberry Pi using </span><strong><span>tor-raspberry-pi-build</span></strong><span>.</span></p><p><span>The project is designed for users who want to build Tor from official source releases without automatically replacing an existing installation or interrupting a running Tor relay.</span></p><p><strong><span>Current project release:</span></strong><span> </span><a href="https://github.com/thewanderingodin/tor-raspberry-pi-build/releases/tag/v1.0.1"><span>v1.0.1</span></a></p><div><hr></div><h2><span>1. Before You Begin</span></h2><h3><span>Prerequisites</span></h3><p><span>You will need:</span></p><ul><li><p><span>A Raspberry Pi running Raspberry Pi OS or a compatible Debian-based Linux distribution.</span></p></li><li><p><span>An active internet connection.</span></p></li><li><p><span>A standard user account with </span><code><span>sudo</span></code><span> privileges.</span></p></li><li><p><span>Sufficient available storage for downloaded source files, dependencies, and compilation.</span></p></li><li><p><span>Adequate available memory for compilation.</span></p></li><li><p><span>Git installed, if cloning the repository.</span></p></li></ul><h3><span>Tested Environment</span></h3><p><span>The project was initially validated using:</span></p>
Component | Configuration
-- | --
Hardware | Raspberry Pi 2 Model B Rev 1.1
Operating System | Raspbian GNU/Linux 12 (Bookworm)
Architecture | ARMv7 (armhf)
Tor Version | 0.4.9.16
Parallel Build Jobs | 2
Validation Date | November 8, 2026

<h3><span>Default Configuration</span></h3><p><span>For the tested Raspberry Pi 2, the default settings are appropriate:</span></p><pre><code><span>./build-tor.sh</span></code></pre><h3><span>Change the Tor Version</span></h3><p><span>To compile a different official Tor source version:</span></p><pre><code><span>TOR_VERSION=0.4.9.16 ./build-tor.sh</span></code></pre><p><span>Replace the version number with the desired official release.</span></p><p><strong><span>Important:</span></strong><span> Confirm that the selected version is officially available and that its signed checksum files are accessible.</span></p><h3><span>Change Parallel Build Jobs</span></h3><p><span>For a conservative build:</span></p><pre><code><span>JOBS=1 ./build-tor.sh</span></code></pre><p><span>For four parallel jobs:</span></p><pre><code><span>JOBS=4 ./build-tor.sh</span></code></pre><p><span>Higher parallelism may improve compilation speed on capable hardware but increases resource usage.</span></p><p><span>For older Raspberry Pi models, start with </span><code><span>JOBS=2</span></code><span> or reduce to </span><code><span>JOBS=1</span></code><span> if memory becomes a problem.</span></p><h3><span>Change the Build Directory</span></h3><pre><code><span>BUILD_DIR="$HOME/custom-tor-build" ./build-tor.sh</span></code></pre><p><span>The specified directory will contain downloaded source files and build output.</span></p><div><hr></div><h2><span>5. Run the Build</span></h2><p><span>Make the script executable:</span></p><pre><code><span>chmod +x build-tor.sh</span></code></pre><p><span>Run it:</span></p><pre><code><span>./build-tor.sh</span></code></pre><p><strong><span>Do not run the script using </span></strong><code><strong><span>sudo ./build-tor.sh</span></strong></code><strong><span>.</span></strong></p><p><span>The script is designed to run as a normal user and invokes </span><code><span>sudo</span></code><span> only when installing required dependencies.</span></p><h3><span>What Happens During the Build?</span></h3><p><span>The script performs the following operations:</span></p><ol start="1"><li><p><span>Checks that it is not running as root.</span></p></li><li><p><span>Validates the parallel build job setting.</span></p></li><li><p><span>Installs required build dependencies.</span></p></li><li><p><span>Creates and enters the build directory.</span></p></li><li><p><span>Downloads the selected Tor source archive.</span></p></li><li><p><span>Downloads its SHA-256 checksum file and detached OpenPGP signature.</span></p></li><li><p><span>Retrieves approved Tor release-signing keys.</span></p></li><li><p><span>Verifies the checksum file's OpenPGP signature against approved fingerprints.</span></p></li><li><p><span>Verifies the source archive's SHA-256 checksum.</span></p></li><li><p><span>Extracts the verified source archive.</span></p></li><li><p><span>Configures and compiles Tor.</span></p></li><li><p><span>Checks that the compiled binary exists and reports the expected version.</span></p></li></ol><p><span>The script stops if required validation or compilation steps fail.</span></p><h3><span>Build Dependencies</span></h3><p><span>The script installs the following packages:</span></p><pre><code><span>gnupg build-essential pkg-config libevent-dev libssl-dev zlib1g-dev liblzma-dev libzstd-dev libcap-dev wget ca-certificates</span></code></pre><p><span>These packages provide the tools and development libraries required by the build process.</span></p><div><hr></div><h2><span>6. Understand Source Verification</span></h2><p><span>Source verification is a core security feature of this project.</span></p><h3><span>OpenPGP Signature Verification</span></h3><p><span>The script downloads the detached signature for the Tor source archive's checksum file.</span></p><p><span>It retrieves approved release-signing keys and verifies that the signature matches an explicitly approved Tor signing-key fingerprint.</span></p><p><span>A successful verification establishes that the checksum file was signed by an approved key.</span></p><h3><span>SHA-256 Verification</span></h3><p><span>After authenticating the checksum file, the script checks the downloaded source archive against its expected SHA-256 digest.</span></p><p><span>If the archive does not match, the build stops.</span></p><h3><span>Why Both Checks Matter</span></h3><p><span>OpenPGP authentication helps establish the origin of the checksum file.</span></p><p><span>SHA-256 verification establishes that the downloaded source archive matches the authenticated checksum.</span></p><p><span>Together, these checks protect against unauthorized or corrupted source archives, subject to the security of the approved signing keys and verification environment.</span></p><p><span>For additional details, see </span><a href="app://-/Security-and-Verification"><span>Security and Verification</span></a><span>.</span></p><div><hr></div><h2><span>7. Locate the Compiled Tor Binary</span></h2><p><span>After a successful default build, the compiled binary should be located at:</span></p><pre><code><span>~/tor-build/tor-0.4.9.16/src/app/tor</span></code></pre><p><span>Confirm that the binary exists:</span></p><pre><code><span>ls -lh "$HOME/tor-build/tor-0.4.9.16/src/app/tor"</span></code></pre><p><span>Check its version:</span></p><pre><code><span>"$HOME/tor-build/tor-0.4.9.16/src/app/tor" --version</span></code></pre><p><span>The reported version should match the source version you selected</span></p></body></html><!--EndFragment-->
</body>
</html># Getting Started

This guide walks you through downloading, verifying, and compiling Tor from source on a Raspberry Pi using **tor-raspberry-pi-build**.

The project is designed for users who want to build Tor from official source releases without automatically replacing an existing installation or interrupting a running Tor relay.

**Current project release:** [[v1.0.1](https://github.com/thewanderingodin/tor-raspberry-pi-build/releases/tag/v1.0.1)](https://github.com/thewanderingodin/tor-raspberry-pi-build/releases/tag/v1.0.1)

---

## 1. Before You Begin

### Prerequisites

You will need:

- A Raspberry Pi running Raspberry Pi OS or a compatible Debian-based Linux distribution.
- An active internet connection.
- A standard user account with `sudo` privileges.
- Sufficient available storage for downloaded source files, dependencies, and compilation.
- Adequate available memory for compilation.
- Git installed, if cloning the repository.

### Tested Environment

The project was initially validated using:

| Component | Configuration |
|---|---|
| Hardware | Raspberry Pi 2 Model B Rev 1.1 |
| Operating System | Raspbian GNU/Linux 12 (Bookworm) |
| Architecture | ARMv7 (armhf) |
| Tor Version | 0.4.9.16 |
| Parallel Build Jobs | 2 |
| Validation Date | November 8, 2026 |

**Note:** Other Raspberry Pi models and operating systems may work, but have not been independently validated.

### Important Safety Information

The build script does not automatically:

- Install or replace your existing Tor binary.
- Modify your Tor configuration.
- Modify systemd services.
- Restart or stop a running Tor relay.
- Change or replace relay identity keys.

The script does install required build dependencies using `sudo apt-get`.

**Running the script is not the same as upgrading Tor.** Installing the compiled binary is a separate operation.

---

## 2. Check Your Raspberry Pi

Before beginning, confirm your operating system and hardware.

### Check Operating System

```bash
cat /etc/os-release
```

### Check Architecture

```bash
uname -m
```

On the tested Raspberry Pi 2 configuration, the architecture is ARMv7.

### Check Available Memory

```bash
free -h
```

### Check Available Disk Space

```bash
df -h
```

Compilation requires temporary disk space and memory. Available resources will vary depending on your operating system, installed packages, and selected Tor version.

### Check Your Existing Tor Installation

If Tor is already installed:

```bash
tor --version
```

You can also inspect the service status:

```bash
systemctl status tor
```

Depending on your installation, Tor may run under an instance-specific service such as `tor@default.service`.

These commands are informational and do not modify your installation.

---

## 3. Download the Project

### Install Git

If Git is not already installed:

```bash
sudo apt-get update
sudo apt-get install -y git
```

### Clone the Repository

```bash
git clone https://github.com/thewanderingodin/tor-raspberry-pi-build.git
```

Enter the project directory:

```bash
cd tor-raspberry-pi-build
```

### Review the Files

List the repository contents:

```bash
ls -la
```

Important project files include:

| File | Purpose |
|---|---|
| `build-tor.sh` | Downloads, verifies, and compiles Tor |
| `README.md` | Project overview and quick-start information |
| `UPGRADE.md` | Manual upgrade and rollback documentation |
| `CHANGELOG.md` | Version history and release changes |
| `LICENSE` | Project licensing information |

Review the build script before running it:

```bash
less build-tor.sh
```

You should understand what a script does before executing it, particularly when it installs system dependencies.

---

## 4. Configure the Build

The script supports three environment variables.

| Variable | Default | Description |
|---|---|---|
| `TOR_VERSION` | `0.4.9.16` | Tor source version to download and compile |
| `JOBS` | `2` | Number of parallel compilation jobs |
| `BUILD_DIR` | `$HOME/tor-build` | Directory containing downloaded and compiled source |

### Default Configuration

For the tested Raspberry Pi 2, the default settings are appropriate:

```bash
./build-tor.sh
```

### Change the Tor Version

To compile a different official Tor source version:

```bash
TOR_VERSION=0.4.9.16 ./build-tor.sh
```

Replace the version number with the desired official release.

**Important:** Confirm that the selected version is officially available and that its signed checksum files are accessible.

### Change Parallel Build Jobs

For a conservative build:

```bash
JOBS=1 ./build-tor.sh
```

For four parallel jobs:

```bash
JOBS=4 ./build-tor.sh
```

Higher parallelism may improve compilation speed on capable hardware but increases resource usage.

For older Raspberry Pi models, start with `JOBS=2` or reduce to `JOBS=1` if memory becomes a problem.

### Change the Build Directory

```bash
BUILD_DIR="$HOME/custom-tor-build" ./build-tor.sh
```

The specified directory will contain downloaded source files and build output.

---

## 5. Run the Build

Make the script executable:

```bash
chmod +x build-tor.sh
```

Run it:

```bash
./build-tor.sh
```

**Do not run the script using `sudo ./build-tor.sh`.**

The script is designed to run as a normal user and invokes `sudo` only when installing required dependencies.

### What Happens During the Build?

The script performs the following operations:

1. Checks that it is not running as root.
2. Validates the parallel build job setting.
3. Installs required build dependencies.
4. Creates and enters the build directory.
5. Downloads the selected Tor source archive.
6. Downloads its SHA-256 checksum file and detached OpenPGP signature.
7. Retrieves approved Tor release-signing keys.
8. Verifies the checksum file's OpenPGP signature against approved fingerprints.
9. Verifies the source archive's SHA-256 checksum.
10. Extracts the verified source archive.
11. Configures and compiles Tor.
12. Checks that the compiled binary exists and reports the expected version.

The script stops if required validation or compilation steps fail.

### Build Dependencies

The script installs the following packages:

```bash
gnupg build-essential pkg-config libevent-dev libssl-dev zlib1g-dev liblzma-dev libzstd-dev libcap-dev wget ca-certificates
```

These packages provide the tools and development libraries required by the build process.

---

## 6. Understand Source Verification

Source verification is a core security feature of this project.

### OpenPGP Signature Verification

The script downloads the detached signature for the Tor source archive's checksum file.

It retrieves approved release-signing keys and verifies that the signature matches an explicitly approved Tor signing-key fingerprint.

A successful verification establishes that the checksum file was signed by an approved key.

### SHA-256 Verification

After authenticating the checksum file, the script checks the downloaded source archive against its expected SHA-256 digest.

If the archive does not match, the build stops.

### Why Both Checks Matter

OpenPGP authentication helps establish the origin of the checksum file.

SHA-256 verification establishes that the downloaded source archive matches the authenticated checksum.

Together, these checks protect against unauthorized or corrupted source archives, subject to the security of the approved signing keys and verification environment.

For additional details, see [[Security and Verification](app://-/Security-and-Verification)](Security-and-Verification).

---

## 7. Locate the Compiled Tor Binary

After a successful default build, the compiled binary should be located at:

```text
~/tor-build/tor-0.4.9.16/src/app/tor
```

Confirm that the binary exists:

```bash
ls -lh "$HOME/tor-build/tor-0.4.9.16/src/app/tor"
```

Check its version:

```bash
"$HOME/tor-build/tor-0.4.9.16/src/app/tor" --version
```

The reported version should match the source version you selected.

The script performs this version check automatically before reporting a successful build.

### Important Distinction

The compiled binary is located inside your build directory.

It has **not** automatically replaced the Tor binary installed on your system.

For example:

```bash
which tor
```

This command shows the