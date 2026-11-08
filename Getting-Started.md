
# Getting Started

This guide walks you through downloading, verifying, and compiling Tor from source on a Raspberry Pi using **tor-raspberry-pi-build**.

The project is designed for users who want to build Tor from official source releases without automatically replacing an existing installation or interrupting a running Tor relay.

**Current project release:** [v1.0.1](https://github.com/thewanderingodin/tor-raspberry-pi-build/releases/tag/v1.0.1)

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
| Tor Version | `0.4.9.16` |
| Parallel Build Jobs | `2` |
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

The script supports three optional environment variables.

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

To specify a Tor source version:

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

For additional configuration examples, see [Build Configuration](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Build-Configuration).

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

```text
gnupg
build-essential
pkg-config
libevent-dev
libssl-dev
zlib1g-dev
liblzma-dev
libzstd-dev
libcap-dev
wget
ca-certificates
```

These packages provide the tools and development libraries required by the build process.

---

## 6. Understand Source Verification

Source verification is a core security feature of this project.

### OpenPGP Signature Verification

The script downloads the detached signature for the Tor source archive's checksum file.

It retrieves approved release-signing keys and checks that the signature matches an explicitly approved Tor signing-key fingerprint.

### SHA-256 Verification

After authenticating the checksum file, the script checks the downloaded source archive against its expected SHA-256 digest.

If the archive does not match, the build stops.

### Why Both Checks Matter

OpenPGP authentication helps establish the origin of the checksum file.

SHA-256 verification establishes that the downloaded source archive matches the authenticated checksum.

Together, these checks reduce the risk of building corrupted or unauthorized source archives, subject to the security of the approved signing keys and verification environment.

For additional details and implementation limitations, see [Security and Verification](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Security-and-Verification).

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

This command shows the Tor executable resolved through your system's `PATH`, which may be different from the newly compiled binary.

---

## 8. Run the Tor Test Suite

The build script verifies compilation and the resulting binary version, but does not automatically execute Tor's full test suite.

To run the tests manually:

```bash
cd "$HOME/tor-build/tor-0.4.9.16"
make check
```

The tests may take additional time on older Raspberry Pi hardware.

### Previously Validated Results

On November 8, 2026, the documented test run on Raspberry Pi 2 produced:

| Result | Count |
|---|---:|
| Passed | 32 |
| Skipped | 2 |
| Failed | 0 |

These results apply to the documented test environment and should not be assumed for other hardware or Tor versions.

If tests fail, investigate the failures before considering deployment.

For additional guidance, see [Testing and Validation](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Testing-and-Validation).

---

## 9. What to Do After a Successful Build

Once the build completes, you have a compiled Tor binary that has passed the script's source verification and binary version checks.

You can now:

- Inspect the compiled binary.
- Run the Tor test suite.
- Review Tor release notes.
- Compare the compiled version against your installed version.
- Plan a manual upgrade if appropriate.

### Already Running a Tor Relay?

If you operate an existing Tor relay, do not replace the installed binary without preparing a backup and rollback plan.

Preserving relay identity is particularly important.

See:

- [Upgrading an Existing Relay](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Upgrading-an-Existing-Relay)
- [Rollback and Recovery](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Rollback-and-Recovery)

The documented upgrade and rollback procedures have not yet been independently validated end to end.

---

## 10. Common Problems

### Permission Denied

If you receive a permission error when starting the script:

```bash
chmod +x build-tor.sh
```

Then run:

```bash
./build-tor.sh
```

### Script Refuses to Run as Root

The script intentionally prevents execution as root.

Run it from a normal user account with `sudo` privileges.

### Compilation Fails Due to Memory Pressure

Reduce parallel compilation:

```bash
JOBS=1 ./build-tor.sh
```

If problems persist, inspect available memory, system logs, and build output.

### OpenPGP Signature Verification Fails

Possible causes include:

- Signing keys could not be retrieved.
- Network or keyserver connectivity problems.
- The release was signed using a key not included in the approved fingerprint list.
- A missing, corrupted, or invalid signature.

Do not bypass signature verification to force a successful build.

Investigate the cause and confirm official Tor signing-key information before proceeding.

### SHA-256 Verification Fails

A checksum mismatch indicates that the downloaded archive does not match the authenticated checksum.

Do not compile or deploy an archive that fails this check.

### Download Fails

Check connectivity:

```bash
ping -c 4 dist.torproject.org
```

Verify that the requested source version and corresponding verification files exist on the official distribution server.

For more help, see [Troubleshooting](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Troubleshooting).

---

## 11. Updating the Project

To retrieve the latest repository changes from `main`:

```bash
cd ~/tor-raspberry-pi-build
git pull
```

This assumes you cloned the repository into your home directory.

**Note:** The `main` branch may contain changes newer than the latest published release.

For a specific, versioned baseline, use the project's published GitHub releases and review their release notes.

Updating the project repository does not automatically upgrade your installed Tor binary.

---

## 12. Next Steps

Now that you understand the build process, continue with these guides:

- [Build Configuration](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Build-Configuration): Customize versions, directories, and compilation settings.
- [Security and Verification](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Security-and-Verification): Understand OpenPGP authentication and checksum verification.
- [Testing and Validation](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Testing-and-Validation): Validate compiled Tor binaries.
- [Upgrading an Existing Relay](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Upgrading-an-Existing-Relay): Prepare for manual deployment.
- [Troubleshooting](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Troubleshooting): Diagnose common build failures.

---

## Additional Resources

- [Project Repository](https://github.com/thewanderingodin/tor-raspberry-pi-build)
- [Project Releases](https://github.com/thewanderingodin/tor-raspberry-pi-build/releases)
- [Report an Issue](https://github.com/thewanderingodin/tor-raspberry-pi-build/issues)
- [Official Tor Project](https://www.torproject.org/)
- [Official Tor Source Distribution](https://dist.torproject.org/)

---

**Remember:** A successful build does not automatically mean a safe deployment. Verify your results, preserve your relay identity, and maintain a recovery plan.

[Return to Wiki Home](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki)
