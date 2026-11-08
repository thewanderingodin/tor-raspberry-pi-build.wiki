
# Build Configuration

**tor-raspberry-pi-build** supports configurable build settings through environment variables. These settings allow users to select a Tor source version, adjust compilation parallelism, and choose where source files and build artifacts are stored.

**Applicable release:** [v1.0.1](https://github.com/thewanderingodin/tor-raspberry-pi-build/releases/tag/v1.0.1)

---

## 1. Available Configuration Options

The script supports three optional environment variables:

| Variable | Default | Purpose |
|---|---|---|
| `TOR_VERSION` | `0.4.9.16` | Tor source version to download and compile |
| `JOBS` | `2` | Number of parallel compilation jobs |
| `BUILD_DIR` | `$HOME/tor-build` | Directory for source downloads and build artifacts |

If no values are provided, the script uses its built-in defaults. These settings can be changed without modifying `build-tor.sh`.

---

## 2. Selecting a Tor Version

The `TOR_VERSION` variable determines which Tor source release is downloaded and compiled.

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

The selected version must be available from the [official Tor source distribution](https://dist.torproject.org/), along with its checksum and detached signature files.

### Important Considerations

- Prefer officially supported Tor releases.
- Review release notes before selecting a different version.
- Confirm the requested source files are available.
- Do not bypass signature or checksum verification.
- A successful build does not automatically upgrade the installed Tor service.

For details about source authentication, see [Security and Verification](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Security-and-Verification).

---

## 3. Configuring Parallel Build Jobs

The `JOBS` variable controls the number of parallel compilation jobs.

The default is `2`.

### Single-Job Build

```bash
JOBS=1 ./build-tor.sh
```

This reduces simultaneous compilation activity and may help on memory-constrained devices.

### Two-Job Build

```bash
JOBS=2 ./build-tor.sh
```

This configuration was successfully tested on the Raspberry Pi 2 Model B Rev 1.1.

### Four-Job Build

```bash
JOBS=4 ./build-tor.sh
```

This allows additional compilation jobs to run concurrently.

Higher parallelism may improve build speed on capable hardware but can also increase memory usage.

### Suggested Starting Points

| Hardware | Suggested `JOBS` | Validation Status |
|---|---|---|
| Raspberry Pi 2 Model B | `2` | Successfully tested |
| Raspberry Pi 3 | `2` | Not independently tested |
| Raspberry Pi 4 | `2` or `4` | Not independently tested |
| Raspberry Pi 5 | `4` | Not independently tested |

These values are starting recommendations, not benchmark results.

Available memory, operating system configuration, and background services may affect the appropriate setting.

### Check Available Memory

```bash
free -h
```

### Monitor Compilation

In a separate terminal:

```bash
top
```

If compilation fails because of memory pressure, retry with:

```bash
JOBS=1 ./build-tor.sh
```

**Recommendation:** On Raspberry Pi systems running other services, prioritize stability over maximum compilation speed.

---

## 4. Configuring the Build Directory

The `BUILD_DIR` variable determines where the script stores downloaded source files and build artifacts.

### Default Directory

```text
$HOME/tor-build
```

For example, if the current user's home directory is `/home/pi`, the default directory is:

```text
/home/pi/tor-build
```

### Custom Directory

```bash
BUILD_DIR="$HOME/custom-tor-build" ./build-tor.sh
```

### External Storage

```bash
BUILD_DIR="/mnt/storage/tor-build" ./build-tor.sh
```

Ensure the destination is accessible and that your user account has appropriate permissions.

### Important Directory Behavior

The script may perform the following operations inside the configured build workspace:

- Download source archives and verification files.
- Extract Tor source code.
- Remove a previously extracted source directory for the selected version.
- Generate compiled binaries and intermediate build files.

**Do not use a directory containing unrelated or irreplaceable files.**

A dedicated build directory is recommended.

---

## 5. Combining Configuration Options

Multiple environment variables can be specified in the same command.

### Conservative Build

```bash
TOR_VERSION=0.4.9.16 JOBS=1 ./build-tor.sh
```

This selects Tor `0.4.9.16` and limits compilation to one parallel job.

### Custom Build Configuration

```bash
TOR_VERSION=0.4.9.16 \
JOBS=2 \
BUILD_DIR="$HOME/tor-build-custom" \
./build-tor.sh
```

### Build Using External Storage

```bash
TOR_VERSION=0.4.9.16 \
JOBS=2 \
BUILD_DIR="/mnt/storage/tor-build" \
./build-tor.sh
```

External storage may be useful when local disk space is limited.

Storage performance and reliability can affect build times.

---

## 6. Locating Build Artifacts

After a successful default build, the compiled Tor binary should be located at:

```text
~/tor-build/tor-0.4.9.16/src/app/tor
```

### Verify the Binary Version

```bash
"$HOME/tor-build/tor-0.4.9.16/src/app/tor" --version
```

The reported version should match the version selected for compilation.

### Custom Directory Example

If you built using:

```bash
BUILD_DIR="$HOME/custom-tor-build" ./build-tor.sh
```

The expected binary location would be:

```text
~/custom-tor-build/tor-0.4.9.16/src/app/tor
```

### Build Artifacts Are Not Installed Binaries

The compiled executable remains in the build directory.

The script does not automatically:

- Replace the system's installed Tor executable.
- Modify Tor configuration files.
- Restart or stop the Tor service.
- Change existing relay identity keys.

Manual deployment is a separate operation.

For deployment instructions, see [Upgrading an Existing Relay](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Upgrading-an-Existing-Relay).

---

## 7. Configuration and Existing Tor Relays

The build script separates compilation from deployment.

Changing `TOR_VERSION`, `JOBS`, or `BUILD_DIR` does not instruct the script to install the compiled binary or modify an existing relay.

However, the script installs required build dependencies using `sudo`, which may change system packages.

Users operating production relays should consider available CPU, memory, disk space, and background workloads before starting a build.

### Recommended Practices

- Use a dedicated build directory.
- Avoid unnecessary resource contention with a running relay.
- Start with conservative parallelism on older hardware.
- Verify available disk space before compiling.
- Run the Tor test suite before considering deployment.
- Preserve backups of existing configuration and relay identity material before any manual upgrade.

---

## 8. Configuration Troubleshooting

### Compilation Is Slow

Compilation may take considerable time on older Raspberry Pi hardware.

Increasing `JOBS` may improve performance when sufficient memory and CPU resources are available.

### Compilation Fails or Memory Is Exhausted

Retry with:

```bash
JOBS=1 ./build-tor.sh
```

Also check whether other applications are consuming significant system resources.

### Permission Denied in the Build Directory

Check directory ownership and permissions:

```bash
ls -ld "$HOME/tor-build"
```

For a custom directory, inspect that path instead.

Run the build as a normal user, not as root.

### Source Version Cannot Be Downloaded

Verify that the requested version exists at:

https://dist.torproject.org/

The source archive, checksum file, and detached signature must be available.

### Insufficient Disk Space

Check available storage:

```bash
df -h
```

Consider using a dedicated build directory on a filesystem with more available capacity.

For additional diagnostics, see [Troubleshooting](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Troubleshooting).

---

## 9. Tested Configuration

The following configuration was successfully validated on November 8, 2026.

| Setting | Tested Value |
|---|---|
| Hardware | Raspberry Pi 2 Model B Rev 1.1 |
| Operating System | Raspbian GNU/Linux 12 (Bookworm) |
| Architecture | ARMv7 (armhf) |
| Tor Version | `0.4.9.16` |
| Parallel Build Jobs | `2` |
| Build Directory | `$HOME/tor-build` |

The documented build completed successfully, including source verification and compilation.

A separate manual `make check` test run reported:

| Result | Count |
|---|---:|
| Passed | 32 |
| Skipped | 2 |
| Failed | 0 |

Other configurations may work but have not been independently validated.

---

## Related Documentation

- [Getting Started](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Getting-Started)
- [Security and Verification](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Security-and-Verification)
- [Testing and Validation](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Testing-and-Validation)
- [Upgrading an Existing Relay](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Upgrading-an-Existing-Relay)
- [Troubleshooting](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Troubleshooting)

---

**Configuration principle:** Choose the correct source version, match compilation settings to available hardware resources, and keep build artifacts separate from your installed Tor service.

[Return to Wiki Home](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki)
