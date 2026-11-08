
# Tor Raspberry Pi Build Tool

Welcome to the documentation wiki for **tor-raspberry-pi-build**, an open-source Bash tool for securely downloading, verifying, and compiling Tor from source on Raspberry Pi OS.

This project is designed for Raspberry Pi users, Tor relay operators, and Linux enthusiasts who want to build Tor from official source releases while retaining full control over installation and deployment.

**Current project release:** [v1.0.1](https://github.com/thewanderingodin/tor-raspberry-pi-build/releases/tag/v1.0.1)

[View Source Code](https://github.com/thewanderingodin/tor-raspberry-pi-build) | [Download Latest Release](https://github.com/thewanderingodin/tor-raspberry-pi-build/releases) | [Report an Issue](https://github.com/thewanderingodin/tor-raspberry-pi-build/issues)

---

## Why This Project Exists

Running a Tor relay on older Raspberry Pi hardware can present challenges when operating system repositories do not provide the desired Tor version.

This project provides a repeatable build workflow that emphasizes source authenticity, integrity verification, and protecting existing Tor relay configurations.

Rather than automatically replacing installed software, the script compiles a verified Tor binary and leaves deployment decisions to the operator.

**The guiding principle is simple: verify first, build second, deploy deliberately.**

---

## Key Features

### Secure Source Verification

- Downloads official Tor source archives from `dist.torproject.org`.
- Verifies OpenPGP signatures using approved Tor release-signing key fingerprints.
- Validates SHA-256 checksums before extracting source archives.
- Rejects source files that fail cryptographic verification.

### Configurable Compilation

- Supports configurable Tor versions.
- Allows adjustment of parallel compilation jobs.
- Supports a custom build directory.
- Automatically installs required build dependencies.
- Verifies the compiled Tor binary's reported version.

### Existing Relay Protection

- Does not automatically install or replace Tor.
- Does not modify systemd services.
- Does not alter existing Tor configuration or identity keys.
- Does not restart a running Tor relay.

### Automated Project Maintenance

- GitHub Actions performs Bash syntax validation and ShellCheck analysis.
- Daily automated checks monitor official Tor source releases.
- The release monitor is designed to create GitHub Issues when newer Tor versions are detected.
- Workflow status badges provide visibility into automated validation.

---

## Quick Start

Clone the repository:

```bash
git clone https://github.com/thewanderingodin/tor-raspberry-pi-build.git
cd tor-raspberry-pi-build
```

Review the build script before executing it:

```bash
less build-tor.sh
```

Make the script executable:

```bash
chmod +x build-tor.sh
```

Run the build:

```bash
./build-tor.sh
```

The script installs required build dependencies, downloads the configured Tor source release, verifies its authenticity and integrity, and compiles Tor.

**Important:** Run the script as a normal user with `sudo` privileges, not as root.

The default build directory is:

```text
~/tor-build
```

The compiled Tor binary is expected at:

```text
~/tor-build/tor-0.4.9.16/src/app/tor
```

This binary is not automatically installed.

For detailed instructions, see [Getting Started](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Getting-Started).

---

## Tested Hardware and Software

The initial release was successfully validated using the following configuration:

| Component | Tested Configuration |
|---|---|
| Raspberry Pi | Raspberry Pi 2 Model B Rev 1.1 |
| Operating System | Raspbian GNU/Linux 12 (Bookworm) |
| Architecture | ARMv7 (armhf) |
| Tor Version | `0.4.9.16` |
| Parallel Build Jobs | `2` |
| Build Date | November 8, 2026 |

### Validation Results

- OpenPGP signature verification: **Passed**
- SHA-256 checksum verification: **Passed**
- Source compilation: **Passed**
- Compiled binary version verification: **Passed**
- Tor test suite: **32 passed, 2 skipped, 0 failed**

These results reflect testing performed on the configuration above. Compatibility with other Raspberry Pi models and operating systems has not been independently validated.

The build script does not automatically run the Tor test suite. The results above were obtained through a separate manual `make check` run.

For details, see [Testing and Validation](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Testing-and-Validation).

---

## Build Configuration

The build process supports three environment variables.

| Variable | Default | Purpose |
|---|---|---|
| `TOR_VERSION` | `0.4.9.16` | Tor source version |
| `JOBS` | `2` | Parallel compilation jobs |
| `BUILD_DIR` | `$HOME/tor-build` | Build workspace |

For example, to use a custom build directory:

```bash
BUILD_DIR="$HOME/custom-tor-build" ./build-tor.sh
```

To use a different number of compilation jobs:

```bash
JOBS=4 ./build-tor.sh
```

Higher job counts may increase memory consumption. On older Raspberry Pi hardware, conservative settings are recommended.

For additional options, see [Build Configuration](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Build-Configuration).

---

## Wiki Documentation

Explore the following guides for additional information.

### Getting Started

- [Getting Started](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Getting-Started): Prerequisites, installation requirements, and your first build.
- [Build Configuration](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Build-Configuration): Environment variables, compilation settings, and build directories.

### Security and Testing

- [Security and Verification](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Security-and-Verification): OpenPGP authentication, approved signing keys, and SHA-256 verification.
- [Testing and Validation](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Testing-and-Validation): Build validation, Tor test suite results, and verification commands.

### Relay Operations

- [Upgrading an Existing Relay](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Upgrading-an-Existing-Relay): Planning a manual Tor upgrade while preserving relay identity.
- **Rollback and Recovery (Coming Soon):** Backup strategy, restoring previous binaries, and recovery considerations.

### Maintenance and Support

- **GitHub Actions (Coming Soon):** Automated Bash validation and Tor release monitoring.
- **Troubleshooting (Coming Soon):** Common build errors and troubleshooting procedures.
- **FAQ (Coming Soon):** Frequently asked questions.

*Documentation is being expanded as additional guides are completed.*

---

## Release History

### v1.0.1 - November 8, 2026

Maintenance release introducing automated Bash validation, Tor release monitoring, GitHub Actions improvements, and workflow status badges.

### v1.0.0 - November 8, 2026

Initial release featuring verified Tor source downloads, configurable compilation, and documentation for manual relay upgrades and rollback.

[View Complete Changelog](https://github.com/thewanderingodin/tor-raspberry-pi-build/blob/main/CHANGELOG.md)

---

## Important Safety Considerations

**This project builds Tor. It does not deploy Tor.**

The compiled binary must be installed separately if the operator chooses to upgrade an existing installation.

Before manually upgrading a running relay:

1. Back up the existing Tor configuration.
2. Back up the relay's identity keys and relevant state.
3. Preserve the existing Tor binary for rollback.
4. Confirm the new binary is compatible with the operating environment.
5. Review the documented upgrade and rollback procedures.
6. Schedule maintenance to minimize unnecessary relay downtime.

The complete upgrade and rollback procedures have not yet been independently validated end to end.

Never replace an operational relay binary without understanding the consequences and maintaining a recovery plan.

For additional information, see [Upgrading an Existing Relay](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Upgrading-an-Existing-Relay).

---

## Contributing

Contributions, testing feedback, bug reports, and documentation improvements are welcome.

Particularly useful contributions include:

- Testing on additional Raspberry Pi models.
- Testing on other supported Linux distributions.
- Reporting compilation or dependency issues.
- Reviewing cryptographic verification procedures.
- Validating manual upgrade and rollback procedures.
- Improving documentation and troubleshooting guidance.

[Open a GitHub Issue](https://github.com/thewanderingodin/tor-raspberry-pi-build/issues)

---

## Project Disclaimer

This is an independent, community-maintained project.

It is not an official Tor Project distribution and is not affiliated with or endorsed by the Tor Project.

Tor and its associated trademarks belong to their respective owners.

For official Tor documentation, visit [torproject.org](https://www.torproject.org/).

---

**Build securely. Verify everything. Protect your relay identity.**
