<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Build Configuration</span></h1><p><strong><span>tor-raspberry-pi-build</span></strong><span> supports configurable build settings through environment variables. These settings let users select a Tor source version, adjust compilation parallelism, and choose where source files and build artifacts are stored.</span></p><p><span>This guide covers the configuration options available in </span><code><span>build-tor.sh</span></code><span> as of </span><a href="https://github.com/thewanderingodin/tor-raspberry-pi-build/releases/tag/v1.0.1"><span>v1.0.1</span></a><span>.</span></p><div><hr></div><h2><span>1. Available Configuration Options</span></h2><p><span>The script supports three environment variables:</span></p>

Variable | Default | Purpose
-- | -- | --
TOR_VERSION | 0.4.9.16 | Tor source version to download and compile
JOBS | 2 | Number of parallel compilation jobs
BUILD_DIR | $HOME/tor-build | Directory for source downloads and build artifacts

<p><span>The documented build completed successfully, including source verification and compilation.</span></p><p><span>A separate manual </span><code><span>make check</span></code><span> test run reported 32 passed, 2 skipped, and 0 failed.</span></p><p><span>Other configurations may work but have not been independently validated.</span></p><div><hr></div><h2><span>Related Documentation</span></h2><ul><li><p><a href="https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Getting-Started"><span>Getting Started</span></a></p></li><li><p><a href="https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Security-and-Verification"><span>Security and Verification</span></a></p></li><li><p><a href="https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Testing-and-Validation"><span>Testing and Validation</span></a></p></li><li><p><a href="https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Troubleshooting"><span>Troubleshooting</span></a></p></li></ul><div><hr></div><p><strong><span>Configuration principle:</span></strong><span> Choose the correct source version, match compilation settings to available hardware resources, and keep build artifacts separate from your installed Tor service.</span></p><p><a href="https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki"><span>Return to Wiki Home</span></a></p></body></html><!--EndFragment-->
</body>
</html># Build Configuration

**tor-raspberry-pi-build** supports configurable build settings through environment variables. These settings let users select a Tor source version, adjust compilation parallelism, and choose where source files and build artifacts are stored.

This guide covers the configuration options available in `build-tor.sh` as of [[v1.0.1](https://github.com/thewanderingodin/tor-raspberry-pi-build/releases/tag/v1.0.1)](https://github.com/thewanderingodin/tor-raspberry-pi-build/releases/tag/v1.0.1).

---

## 1. Available Configuration Options

The script supports three environment variables:

| Variable | Default | Purpose |
|---|---|---|
| `TOR_VERSION` | `0.4.9.16` | Tor source version to download and compile |
| `JOBS` | `2` | Number of parallel compilation jobs |
| `BUILD_DIR` | `$HOME/tor-build` | Directory for source downloads and build artifacts |

All three settings are optional. If none are specified, the script uses its built-in defaults.

The settings can be changed without modifying the script itself.

---

## 2. Selecting a Tor Version

The `TOR_VERSION` variable determines which Tor source release the script downloads and compiles.

### Default Version

```bash
./build-tor.sh
```

This uses Tor `0.4.9.16` in the documented v1.0.1 release.

### Specify a Version

```bash
TOR_VERSION=0.4.9.16 ./build-tor.sh
```

Replace `0.4.9.16` with the official Tor source version you want to build.

The selected version must be available from the [[official Tor source distribution](https://dist.torproject.org/)](https://dist.torproject.org/), together with its corresponding checksum and signature files.

### Important Considerations

- Prefer officially supported Tor releases.
- Review the release notes before selecting a different version.
- Confirm the release files are available.
- Do not bypass signature or checksum verification to build an unavailable or unverifiable version.
- A successful build does not automatically upgrade your installed Tor service.

For more information about source authentication, see [[Security and Verification](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Security-and-Verification)](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Security-and-Verification).

---

## 3. Configuring Parallel Build Jobs

The `JOBS` variable controls the number of parallel compilation jobs.

The default is:

```bash
JOBS=2 ./build-tor.sh
```

### Single-Job Build

```bash
JOBS=1 ./build-tor.sh
```

This reduces simultaneous compilation activity and may help on memory-constrained devices.

### Four-Job Build

```bash
JOBS=4 ./build-tor.sh
```

This allows more compilation jobs to run concurrently.

Increasing the number of jobs may improve build speed on capable hardware, but it can also increase memory pressure.

### Suggested Starting Points

| Hardware | Suggested `JOBS` | Validation Status |
|---|---:|---|
| Raspberry Pi 2 Model B | 2 | Successfully tested |
| Raspberry Pi 3 | 2 | Not independently tested |
| Raspberry Pi 4 | 2 or 4 | Not independently tested |
| Raspberry Pi 5 | 4 | Not independently tested |

These values are starting recommendations, not benchmark results.

Available memory, operating system configuration, background services, and other workloads may affect the appropriate setting.

### Check Available Memory

```bash
free -h
```

### Monitor Compilation

In a separate terminal, you can use:

```bash
top
```

If compilation fails due to memory pressure, retry with:

```bash
JOBS=1 ./build-tor.sh
```

**Recommendation:** On Raspberry Pi systems running other services, prioritize system stability over maximum compilation speed.

---

## 4. Configuring the Build Directory

The `BUILD_DIR` variable determines where the script stores downloaded source files and build output.

### Default Directory

```text
$HOME/tor-build
```

For example, if the current user's home directory is `/home/pi`, the default build directory is:

```text
/home/pi/tor-build
```

### Custom Directory

```bash
BUILD_DIR="$HOME/custom-tor-build" ./build-tor.sh
```

You can also specify a location on a mounted storage device:

```bash
BUILD_DIR="/mnt/storage/tor-build" ./build-tor.sh
```

Ensure the destination exists or can be created and that your user account has appropriate permissions.

### Important Directory Behavior

The script uses the configured directory as its build workspace.

During a build, it may:

- Download source archives and verification files.
- Extract source files.
- Remove a previously extracted source directory for the selected Tor version.
- Generate compiled binaries and intermediate build files.

**Do not use a directory containing unrelated or irreplaceable files.**

A dedicated build directory is recommended.

---

## 5. Combining Configuration Options

Environment variables can be specified together.

### Example: Conservative Build

```bash
TOR_VERSION=0.4.9.16 JOBS=1 ./build-tor.sh
```

This selects Tor `0.4.9.16` and limits compilation to one parallel job.

### Example: Custom Build Location

```bash
TOR_VERSION=0.4.9.16 \
JOBS=2 \
BUILD_DIR="$HOME/tor-build-custom" \
./build-tor.sh
```

### Example: External Storage

```bash
TOR_VERSION=0.4.9.16 \
JOBS=2 \
BUILD_DIR="/mnt/storage/tor-build" \
./build-tor.sh
```

This configuration can be useful when local storage is limited.

External storage performance and reliability may affect build times.

---

## 6. Locating Build Artifacts

After a successful default build, the compiled Tor binary should be located at:

```text
~/tor-build/tor-0.4.9.16/src/app/tor
```

Verify the binary version:

```bash
"$HOME/tor-build/tor-0.4.9.16/src/app/tor" --version
```

For a custom build directory, replace `$HOME/tor-build` with your selected location.

### Example: Custom Directory

If you used:

```bash
BUILD_DIR="$HOME/custom-tor-build" ./build-tor.sh
```

The expected binary location would be:

```text
~/custom-tor-build/tor-0.4.9.16/src/app/tor
```

The build script checks the compiled binary's version before reporting success.

### Build Artifacts Are Not Installed Binaries

The compiled executable remains in the build directory.

The script does not automatically replace the system's installed Tor executable or restart the Tor service.

Manual deployment is a separate operation.

---

## 7. Configuration and Existing Tor Relays

The build script is designed to keep compilation separate from deployment.

Changing `TOR_VERSION`, `JOBS`, or `BUILD_DIR` does not instruct the script to install the compiled binary or modify an existing Tor relay.

However, the script does install required build dependencies using `sudo`, which may change system packages.

Users operating production relays should consider available CPU, memory, disk space, and background workloads before starting a build.

### Recommended Practices

- Use a dedicated build directory.
- Avoid unnecessary resource contention with a running relay.
- Start with conservative parallelism on older hardware.
- Verify available disk space before compiling.
- Run the Tor test suite before considering deployment.
- Preserve backups of existing Tor configuration and relay identity material before any manual upgrade.

For deployment planning, see [[Upgrading an Existing Relay](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Upgrading-an-Existing-Relay)](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Upgrading-an-Existing-Relay).

---

## 8. Configuration Troubleshooting

### Compilation Is Slow

Tor compilation can take considerable time on older Raspberry Pi hardware.

Increasing `JOBS` may improve performance if sufficient memory and CPU resources are available.

### Compilation Fails or the System Runs Out of Memory

Retry with:

```bash
JOBS=1 ./build-tor.sh
```

Also check whether other applications are consuming significant resources.

### Permission Denied in the Build Directory

Check directory ownership and permissions:

```bash
ls -ld "$HOME/tor-build"
```

For a custom directory, inspect that path instead.

Run the build as a normal user, not as root.

### Source Version Cannot Be Downloaded

Verify that the selected version exists at:

https://dist.torproject.org/

The source archive, checksum file, and detached signature must be available for the requested release.

### Insufficient Disk Space

Check available storage:

```bash
df -h
```

Consider using a dedicated build directory on a filesystem with more available capacity.

For additional diagnostics, see [[Troubleshooting](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Troubleshooting)](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Troubleshooting).

---

## 9. Tested Configuration

The following configuration was successfully validated on November 8, 2026:

| Setting | Tested Value |
|---|---|
| Hardware | Raspberry Pi 2 Model B Rev 1.1 |
| Operating System | Raspbian GNU/Linux 12 (Bookworm) |
| Architecture | ARMv7 (armhf) |
| Tor Version | 0.4.9.16 |
| Parallel Build Jobs | 2 |
| Build Directory | `$HOME/tor-build` |

The documented build completed successfully, including source verification and compilation.

A separate manual `make check` test run reported 32 passed, 2 skipped, and 0 failed.

Other configurations may work but have not been independently validated.

---

## Related Documentation

- [[Getting Started](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Getting-Started)](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Getting-Started)
- [[Security and Verification](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Security-and-Verification)](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Security-and-Verification)
- [[Testing and Validation](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Testing-and-Validation)](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Testing-and-Validation)
- [[Troubleshooting](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Troubleshooting)](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Troubleshooting)

---

**Configuration principle:** Choose the correct source version, match compilation settings to available hardware resources, and keep build artifacts separate from your installed Tor service.

[[Return to Wiki Home](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki)](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki)