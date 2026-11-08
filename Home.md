<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Tor Raspberry Pi Build Tool</span></h1><p><span>Welcome to the documentation wiki for </span><strong><span>tor-raspberry-pi-build</span></strong><span>, an open-source Bash tool for securely downloading, verifying, and compiling Tor from source on Raspberry Pi OS.</span></p><p><span>This project is designed for Raspberry Pi users, Tor relay operators, and Linux enthusiasts who want to build Tor from official source releases while retaining full control over installation and deployment.</span></p><p><strong><span>Current project release:</span></strong><span> </span><a href="https://github.com/thewanderingodin/tor-raspberry-pi-build/releases/tag/v1.0.1"><span>v1.0.1</span></a></p><p><a href="https://github.com/thewanderingodin/tor-raspberry-pi-build"><span>View Source Code</span></a><span> | </span><a href="https://github.com/thewanderingodin/tor-raspberry-pi-build/releases"><span>Download Latest Release</span></a><span> | </span><a href="https://github.com/thewanderingodin/tor-raspberry-pi-build/issues"><span>Report an Issue</span></a></p><div><hr></div><h2><span>Why This Project Exists</span></h2><p><span>Running a Tor relay on older Raspberry Pi hardware can present challenges when operating system repositories do not provide the desired Tor version.</span></p><p><span>This project provides a reproducible build workflow that emphasizes source authenticity, integrity verification, and protecting existing Tor relay configurations.</span></p><p><span>Rather than automatically replacing installed software, the script compiles a verified Tor binary and leaves deployment decisions to the operator.</span></p><p><strong><span>The guiding principle is simple: verify first, build second, deploy deliberately.</span></strong></p><h2><span>Key Features</span></h2><h3><span>Secure Source Verification</span></h3><ul><li><p><span>Downloads official Tor source archives from </span><code><span>dist.torproject.org</span></code><span>.</span></p></li><li><p><span>Verifies OpenPGP signatures using approved Tor release-signing key fingerprints.</span></p></li><li><p><span>Validates SHA-256 checksums before extracting source archives.</span></p></li><li><p><span>Rejects source files that fail cryptographic verification.</span></p></li></ul><h3><span>Configurable Compilation</span></h3><ul><li><p><span>Supports configurable Tor versions.</span></p></li><li><p><span>Allows adjustment of parallel compilation jobs.</span></p></li><li><p><span>Supports a custom build directory.</span></p></li><li><p><span>Automatically installs required build dependencies.</span></p></li><li><p><span>Verifies the compiled Tor binary's reported version.</span></p></li></ul><h3><span>Existing Relay Protection</span></h3><ul><li><p><span>Does not automatically install or replace Tor.</span></p></li><li><p><span>Does not modify systemd services.</span></p></li><li><p><span>Does not alter existing Tor configuration or identity keys.</span></p></li><li><p><span>Does not restart a running Tor relay.</span></p></li></ul><h3><span>Automated Project Maintenance</span></h3><ul><li><p><span>GitHub Actions performs Bash syntax validation and ShellCheck analysis.</span></p></li><li><p><span>Daily automated checks monitor official Tor source releases.</span></p></li><li><p><span>The release monitor is designed to create GitHub Issues when newer Tor versions are detected.</span></p></li><li><p><span>Workflow status badges provide visibility into automated validation.</span></p></li></ul><div><hr></div><h2><span>Quick Start</span></h2><p><span>Clone the repository:</span></p><pre><code><span>git clone https://github.com/thewanderingodin/tor-raspberry-pi-build.git
cd tor-raspberry-pi-build</span></code></pre><p><span>Review the build script before executing it:</span></p><pre><code><span>less build-tor.sh</span></code></pre><p><span>Make the script executable:</span></p><pre><code><span>chmod +x build-tor.sh</span></code></pre><p><span>Run the build:</span></p><pre><code><span>./build-tor.sh</span></code></pre><p><span>The script installs required build dependencies, downloads the configured Tor source release, verifies its authenticity and integrity, and compiles Tor.</span></p><p><strong><span>Important:</span></strong><span> Run the script as a normal user with </span><code><span>sudo</span></code><span> privileges, not as root.</span></p><p><span>The default build directory is:</span></p><pre><code><span>~/tor-build</span></code></pre><p><span>The compiled Tor binary is expected at:</span></p><pre><code><span>~/tor-build/tor-0.4.9.16/src/app/tor</span></code></pre><p><span>This binary is not automatically installed.</span></p><div><hr></div><h2><span>Tested Hardware and Software</span></h2><p><span>The initial release was successfully validated using the following configuration:</span></p>
Component | Tested Configuration
-- | --
Raspberry Pi | Raspberry Pi 2 Model B Rev 1.1
Operating System | Raspbian GNU/Linux 12 (Bookworm)
Architecture | ARMv7 (armhf)
Tor Version | 0.4.9.16
Parallel Build Jobs | 2
Build Date | November 8, 2026

<p><span>For example, to use a custom build directory:</span></p><pre><code><span>BUILD_DIR="$HOME/custom-tor-build" ./build-tor.sh</span></code></pre><p><span>To use a different number of compilation jobs:</span></p><pre><code><span>JOBS=4 ./build-tor.sh</span></code></pre><p><span>Higher job counts may increase memory consumption. On older Raspberry Pi hardware, conservative settings are recommended.</span></p><div><hr></div><h2><span>Wiki Documentation</span></h2><p><span>Explore the following guides for additional information.</span></p><h3><span>Getting Started</span></h3><ul><li><p><a href="app://-/Getting-Started"><span>Getting Started</span></a><span>: Prerequisites, installation requirements, and first build.</span></p></li><li><p><a href="app://-/Build-Configuration"><span>Build Configuration</span></a><span>: Environment variables, compilation settings, and build directories.</span></p></li></ul><h3><span>Security and Testing</span></h3><ul><li><p><a href="app://-/Security-and-Verification"><span>Security and Verification</span></a><span>: OpenPGP authentication, approved signing keys, and SHA-256 verification.</span></p></li><li><p><a href="app://-/Testing-and-Validation"><span>Testing and Validation</span></a><span>: Build validation, Tor test suite results, and verification commands.</span></p></li></ul><h3><span>Relay Operations</span></h3><ul><li><p><a href="app://-/Upgrading-an-Existing-Relay"><span>Upgrading an Existing Relay</span></a><span>: Planning a manual Tor upgrade while preserving relay identity.</span></p></li><li><p><a href="app://-/Rollback-and-Recovery"><span>Rollback and Recovery</span></a><span>: Backup strategy and recovery considerations.</span></p></li></ul><h3><span>Maintenance and Support</span></h3><ul><li><p><a href="app://-/GitHub-Actions"><span>GitHub Actions</span></a><span>: Automated Bash validation and Tor release monitoring.</span></p></li><li><p><a href="app://-/Troubleshooting"><span>Troubleshooting</span></a><span>: Common build errors and troubleshooting procedures.</span></p></li><li><p><a href="app://-/FAQ"><span>FAQ</span></a><span>: Frequently asked questions.</span></p></li></ul><p><em><span>Additional wiki pages will be added as documentation develops.</span></em></p><div><hr></div><h2><span>Release History</span></h2><h3><span>v1.0.1 - November 8, 2026</span></h3><p><span>Maintenance release introducing automated Bash validation, Tor release monitoring, GitHub Actions improvements, and workflow status badges.</span></p><h3><span>v1.0.0 - November 8, 2026</span></h3><p><span>Initial release featuring verified Tor source downloads, configurable compilation, and documentation for manual relay upgrades and rollback.</span></p><p><a href="https://github.com/thewanderingodin/tor-raspberry-pi-build/blob/main/CHANGELOG.md"><span>View Complete Changelog</span></a></p><div><hr></div><h2><span>Important Safety Considerations</span></h2><p><strong><span>This project builds Tor. It does not deploy Tor.</span></strong></p><p><span>The compiled binary must be installed separately if the operator chooses to upgrade an existing installation.</span></p><p><span>Before manually upgrading a running relay:</span></p><ol start="1"><li><p><span>Back up the existing Tor configuration.</span></p></li><li><p><span>Back up the relay's identity keys and relevant state.</span></p></li><li><p><span>Preserve the existing Tor binary for rollback.</span></p></li><li><p><span>Confirm the new binary is compatible with the operating environment.</span></p></li><li><p><span>Review the documented upgrade and rollback procedures.</span></p></li><li><p><span>Schedule maintenance to minimize unnecessary relay downtime.</span></p></li></ol><p><span>The complete upgrade and rollback procedures have not yet been independently validated end to end.</span></p><p><span>Never replace an operational relay binary without understanding the consequences and maintaining a recovery plan.</span></p><div><hr></div><h2><span>Contributing</span></h2><p><span>Contributions, testing feedback, bug reports, and documentation improvements are welcome.</span></p><p><span>Particularly useful contributions include:</span></p><ul><li><p><span>Testing on additional Raspberry Pi models.</span></p></li><li><p><span>Testing on other supported Linux distributions.</span></p></li><li><p><span>Reporting compilation or dependency issues.</span></p></li><li><p><span>Reviewing cryptographic verification procedures.</span></p></li><li><p><span>Validating manual upgrade and rollback procedures.</span></p></li><li><p><span>Improving documentation and troubleshooting guidance.</span></p></li></ul><p><a href="https://github.com/thewanderingodin/tor-raspberry-pi-build/issues"><span>Open a GitHub Issue</span></a></p><h2><span>Project Disclaimer</span></h2><p><span>This is an independent, community-maintained project.</span></p><p><span>It is not an official Tor Project distribution and is not affiliated with or endorsed by the Tor Project.</span></p><p><span>Tor and its associated trademarks belong to their respective owners.</span></p><p><span>For official Tor documentation, visit </span><a href="https://www.torproject.org/"><span>torproject.org</span></a><span>.</span></p><div><hr></div><p><strong><span>Build securely. Verify everything. Protect your relay identity.</span></strong></p></body></html><!--EndFragment-->
</body>
</html># Tor Raspberry Pi Build Tool

Welcome to the documentation wiki for **tor-raspberry-pi-build**, an open-source Bash tool for securely downloading, verifying, and compiling Tor from source on Raspberry Pi OS.

This project is designed for Raspberry Pi users, Tor relay operators, and Linux enthusiasts who want to build Tor from official source releases while retaining full control over installation and deployment.

**Current project release:** [[v1.0.1](https://github.com/thewanderingodin/tor-raspberry-pi-build/releases/tag/v1.0.1)](https://github.com/thewanderingodin/tor-raspberry-pi-build/releases/tag/v1.0.1)

[[View Source Code](https://github.com/thewanderingodin/tor-raspberry-pi-build)](https://github.com/thewanderingodin/tor-raspberry-pi-build) | [[Download Latest Release](https://github.com/thewanderingodin/tor-raspberry-pi-build/releases)](https://github.com/thewanderingodin/tor-raspberry-pi-build/releases) | [[Report an Issue](https://github.com/thewanderingodin/tor-raspberry-pi-build/issues)](https://github.com/thewanderingodin/tor-raspberry-pi-build/issues)

---

## Why This Project Exists

Running a Tor relay on older Raspberry Pi hardware can present challenges when operating system repositories do not provide the desired Tor version.

This project provides a reproducible build workflow that emphasizes source authenticity, integrity verification, and protecting existing Tor relay configurations.

Rather than automatically replacing installed software, the script compiles a verified Tor binary and leaves deployment decisions to the operator.

**The guiding principle is simple: verify first, build second, deploy deliberately.**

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

---

## Tested Hardware and Software

The initial release was successfully validated using the following configuration:

| Component | Tested Configuration |
|---|---|
| Raspberry Pi | Raspberry Pi 2 Model B Rev 1.1 |
| Operating System | Raspbian GNU/Linux 12 (Bookworm) |
| Architecture | ARMv7 (armhf) |
| Tor Version | 0.4.9.16 |
| Parallel Build Jobs | 2 |
| Build Date | November 8, 2026 |

### Validation Results

- OpenPGP signature verification: **Passed**
- SHA-256 checksum verification: **Passed**
- Source compilation: **Passed**
- Compiled binary version verification: **Passed**
- Tor test suite: **32 passed, 2 skipped, 0 failed**

These results reflect testing performed on the configuration above. Compatibility with other Raspberry Pi models and operating systems has not been independently validated.

The build script does not automatically run the Tor test suite.

---

## Build Configuration

The build process supports three environment variables.

| Variable | Default | Purpose |
|---|---|---|
| `TOR_VERSION` | `0.4.9.16` | Tor source version |
| `JOBS` | `2` | Parallel compilation jobs |
| `BUILD_DIR` | `~/tor-build` | Build workspace |

For example, to use a custom build directory:

```bash
BUILD_DIR="$HOME/custom-tor-build" ./build-tor.sh
```

To use a different number of compilation jobs:

```bash
JOBS=4 ./build-tor.sh
```

Higher job counts may increase memory consumption. On older Raspberry Pi hardware, conservative settings are recommended.

---

## Wiki Documentation

Explore the following guides for additional information.

### [Getting Started](app://-/Getting-Started)
- [Getting Started](Getting-Started): Prerequisites, installation requirements, and first build.
- [[Build Configuration](app://-/Build-Configuration)](Build-Configuration): Environment variables, compilation settings, and build directories.

### Security and Testing
- [[Security and Verification](app://-/Security-and-Verification)](Security-and-Verification): OpenPGP authentication, approved signing keys, and SHA-256 verification.
- [[Testing and Validation](app://-/Testing-and-Validation)](Testing-and-Validation): Build validation, Tor test suite results, and verification commands.

### Relay Operations
- [[Upgrading an Existing Relay](app://-/Upgrading-an-Existing-Relay)](Upgrading-an-Existing-Relay): Planning a manual Tor upgrade while preserving relay identity.
- [[Rollback and Recovery](app://-/Rollback-and-Recovery)](Rollback-and-Recovery): Backup strategy and recovery considerations.

### Maintenance and Support
- [[GitHub Actions](app://-/GitHub-Actions)](GitHub-Actions): Automated Bash validation and Tor release monitoring.
- [[Troubleshooting](app://-/Troubleshooting)](Troubleshooting): Common build errors and troubleshooting procedures.
- [[FAQ](app://-/FAQ)](FAQ): Frequently asked questions.

*Additional wiki pages will be added as documentation develops.*

---

## Release History

### v1.0.1 - November 8, 2026

Maintenance release introducing automated Bash validation, Tor release monitoring, GitHub Actions improvements, and workflow status badges.

### v1.0.0 - November 8, 2026

Initial release featuring verified Tor source downloads, configurable compilation, and documentation for manual relay upgrades and rollback.

[[View Complete Changelog](https://github.com/thewanderingodin/tor-raspberry-pi-build/blob/main/CHANGELOG.md)](https://github.com/thewanderingodin/tor-raspberry-pi-build/blob/main/CHANGELOG.md)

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

[[Open a GitHub Issue](https://github.com/thewanderingodin/tor-raspberry-pi-build/issues)](https://github.com/thewanderingodin/tor-raspberry-pi-build/issues)

## Project Disclaimer

This is an independent, community-maintained project.

It is not an official Tor Project distribution and is not affiliated with or endorsed by the Tor Project.

Tor and its associated trademarks belong to their respective owners.

For official Tor documentation, visit [[torproject.org](https://www.torproject.org/)](https://www.torproject.org/).

---

**Build securely. Verify everything. Protect your relay identity.**