
# Upgrading an Existing Relay

This guide describes how to manually deploy a Tor binary compiled with **tor-raspberry-pi-build** to an existing Raspberry Pi Tor relay.

**Applicable project release:** [v1.0.1](https://github.com/thewanderingodin/tor-raspberry-pi-build/releases/tag/v1.0.1)

The build script does not automatically install Tor, modify the running service, or replace relay identity keys.

Deployment is a separate operation that requires administrator privileges and careful preparation.

> **Validation status:** The build process and Tor test suite were successfully tested on Raspberry Pi 2 Model B Rev 1.1. The manual upgrade and rollback procedures have not yet been independently validated end to end.

---

## 1. Understand the Upgrade Process

A manual Tor upgrade generally involves:

1. Identifying the currently installed Tor binary and service.
2. Recording the current relay configuration and identity.
3. Backing up the existing binary, configuration, and identity material.
4. Validating the newly compiled Tor binary.
5. Stopping the appropriate Tor service.
6. Installing the compiled binary at the correct location.
7. Restarting the service.
8. Confirming that the relay starts successfully and retains its identity.

**Do not assume that every Tor installation uses the same binary path, service name, or configuration directory.**

The examples below assume a systemd-based Debian or Raspberry Pi OS installation.

---

## 2. Identify Your Existing Installation

Before changing anything, determine how Tor is currently installed.

### Check the Installed Version

```bash
tor --version
```

### Locate the Installed Binary

```bash
command -v tor
```

Resolve symbolic links to find the actual executable:

```bash
readlink -f "$(command -v tor)"
```

Common locations include:

- `/usr/bin/tor`
- `/usr/local/bin/tor`

Your installation may use a different location.

### Identify the Running Service

```bash
systemctl list-units --all --type=service 'tor*'
```

Possible service names include:

- `tor.service`
- `tor@default.service`

Inspect the relevant service:

```bash
systemctl status tor@default.service
```

Replace `tor@default.service` with your actual service name.

### Inspect the Service Configuration

```bash
systemctl cat tor@default.service
```

Identify the executable specified by `ExecStart`.

**Important:** The executable used by systemd may differ from the binary returned by `command -v tor`.

Do not proceed until you have identified the actual executable used by your relay.

---

## 3. Record Your Current Relay Identity

A Tor relay's long-term identity is important to its continuity and reputation on the Tor network.

Replacing or deleting identity keys can cause the relay to appear as a new relay.

### Locate the Data Directory

Review your active Tor configuration and systemd service settings to identify the relay's `DataDirectory`.

A common Debian relay data directory is:

```text
/var/lib/tor
```

However, your installation may use another location.

### Record the Relay Fingerprint

If your relay has a fingerprint file in its data directory, inspect it:

```bash
sudo cat /var/lib/tor/fingerprint
```

Replace `/var/lib/tor` with the actual data directory.

Record the fingerprint in a secure location.

You can also review the relay's current details using:

[Official Tor Relay Search](https://metrics.torproject.org/rs.html)

### Preserve Identity Material

Relay identity material is typically stored in the Tor data directory.

**Never delete, regenerate, overwrite, or publicly disclose your relay's private identity keys during an upgrade.**

Do not assume the data directory is disposable.

---

## 4. Back Up the Existing Installation

Create backups before stopping or modifying the service.

### Create a Secure Backup Directory

```bash
sudo install -d -m 700 /root/tor-upgrade-backup
```

### Back Up the Existing Binary

First, identify the actual binary path used by your Tor service.

For an installation using `/usr/bin/tor`:

```bash
sudo cp -a /usr/bin/tor /root/tor-upgrade-backup/tor.previous
```

Replace `/usr/bin/tor` if your service uses a different executable.

### Back Up the Configuration

If your configuration is stored in `/etc/tor`:

```bash
sudo cp -a /etc/tor /root/tor-upgrade-backup/
```

If the relay uses additional configuration files elsewhere, back those up too.

### Back Up the Data Directory

For a relay using `/var/lib/tor`:

```bash
sudo cp -a /var/lib/tor /root/tor-upgrade-backup/
```

This is an example only. Replace the path with your actual `DataDirectory`.

**Important:** A live copy of a changing data directory may not be a consistent backup. For a reliable snapshot, use an appropriate filesystem snapshot mechanism or stop the Tor service before copying the data directory.

### Protect the Backup

The backup may contain private identity keys and other sensitive information.

- Restrict access to authorized administrators.
- Do not upload private keys to GitHub.
- Do not include identity keys in public issue reports.
- Keep the backup available until the upgrade has been validated.

---

## 5. Validate the Newly Compiled Binary

Before deployment, verify the new binary.

For the default build:

```bash
"$HOME/tor-build/tor-0.4.9.16/src/app/tor" --version
```

Confirm that it reports the intended Tor version.

### Run the Test Suite

From the compiled source directory:

```bash
cd "$HOME/tor-build/tor-0.4.9.16"
make check
```

Investigate unexpected failures before proceeding.

### Review Compatibility

Confirm that:

- The new binary is appropriate for your operating system and architecture.
- Required runtime libraries are available.
- The new Tor version supports your existing configuration.
- Your backup and rollback procedure are ready.

See [Testing and Validation](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Testing-and-Validation).

---

## 6. Prepare for a Controlled Service Restart

Installing a new Tor executable generally requires stopping and restarting the relay service.

This creates a period of service interruption.

Choose an appropriate maintenance window.

Before stopping the relay, confirm:

- You have working administrative access.
- You know the correct systemd service name.
- You know the executable path used by the service.
- The existing binary is backed up.
- Configuration and identity material are protected.
- The new binary has been validated.

### Stop the Relay

For a service named `tor@default.service`:

```bash
sudo systemctl stop tor@default.service
```

Use the service name identified earlier.

### Confirm the Service Has Stopped

```bash
systemctl is-active tor@default.service
```

The service should no longer be active.

If you still need to create a consistent backup of the data directory, do so now, before replacing the binary.

---

## 7. Install the New Binary

**Do not run this step until you have confirmed the actual executable path used by your Tor service.**

The following example assumes:

- Your relay uses `/usr/bin/tor`.
- The new binary was compiled using the default build directory.
- The compiled binary is compatible with the target system.
- Your original executable has been backed up.

### Install the Compiled Binary

```bash
sudo install -m 755 \
  "$HOME/tor-build/tor-0.4.9.16/src/app/tor" \
  /usr/bin/tor
```

Replace `/usr/bin/tor` with the actual target path if necessary.

**Package-managed installation warning:** Replacing `/usr/bin/tor` directly may conflict with your operating system's package manager. Future package updates may overwrite the manually installed binary, and package metadata may no longer reflect the executable's actual version.

For a longer-term deployment strategy, consider a separately managed executable path and an explicit systemd service configuration. Test that approach before using it on a production relay.

### Verify the Installed Version

```bash
/usr/bin/tor --version
```

The version should match the newly compiled release.

If it does not, stop and investigate before restarting the relay.

---

## 8. Restart the Tor Service

Start the service using the previously identified systemd unit:

```bash
sudo systemctl start tor@default.service
```

### Check Service Status

```bash
systemctl status tor@default.service
```

### Review Recent Logs

```bash
sudo journalctl -u tor@default.service -n 100 --no-pager
```

Look for:

- Configuration parsing errors.
- Missing libraries or executable errors.
- Permission problems.
- Data directory access errors.
- Startup failures.
- Unexpected shutdowns.

If the service fails to start, do not repeatedly change configuration or identity material without identifying the cause.

---

## 9. Verify Relay Operation

A running systemd service does not necessarily mean the relay is fully operational on the Tor network.

### Confirm the Process Is Running

```bash
pgrep -a tor
```

### Confirm the Running Executable

On Linux, inspect the executable for the Tor process using its process ID:

```bash
sudo readlink -f /proc/$(pgrep -o -x tor)/exe
```

If multiple Tor processes are running, identify the correct relay process rather than assuming the first match is the intended instance.

### Check the Relay Fingerprint

Inspect the fingerprint file in the actual data directory:

```bash
sudo cat /var/lib/tor/fingerprint
```

Compare it against the fingerprint recorded before the upgrade.

**The relay fingerprint should remain unchanged.**

### Check Relay Status

Use the official Tor Relay Search:

https://metrics.torproject.org/rs.html

Search for your relay fingerprint and review its status.

Allow time for public relay information to reflect recent changes.

### Continue Monitoring

After the upgrade, monitor:

- Service uptime.
- Unexpected restarts.
- Tor logs.
- Relay reachability.
- Bandwidth activity.
- Relay flags and published version.

---

## 10. When to Roll Back

Consider restoring the previous executable if:

- Tor fails to start.
- The service repeatedly crashes.
- The new binary reports an unexpected version.
- Required libraries are missing or incompatible.
- The existing configuration cannot be loaded.
- The relay exhibits significant problems after deployment.

### Basic Binary Restoration

Stop the affected service:

```bash
sudo systemctl stop tor@default.service
```

Restore the backed-up executable, assuming the original path was `/usr/bin/tor`:

```bash
sudo cp -a /root/tor-upgrade-backup/tor.previous /usr/bin/tor
```

Restart the service:

```bash
sudo systemctl start tor@default.service
```

Check its status and logs:

```bash
systemctl status tor@default.service
sudo journalctl -u tor@default.service -n 100 --no-pager
```

**Compatibility warning:** Restoring an older binary does not guarantee that it can read data or configuration modified by a newer Tor version.

Avoid restoring old data directories over newer ones without understanding the consequences.

For additional recovery guidance, see [Rollback and Recovery](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Rollback-and-Recovery).

---

## 11. Post-Upgrade Checklist

After deploying the new binary:

- [ ] The Tor service starts successfully.
- [ ] The installed binary reports the expected version.
- [ ] The running process uses the intended executable.
- [ ] The existing configuration loads without unexpected errors.
- [ ] The original relay fingerprint is unchanged.
- [ ] The data directory remains accessible.
- [ ] Logs show no unexpected startup failures.
- [ ] Relay reachability is confirmed.
- [ ] Relay status and bandwidth activity are monitored.
- [ ] The previous binary and recovery backups remain available.

Do not remove recovery backups until you are satisfied that the upgraded relay is operating reliably.

---

## 12. Important Limitations

This procedure provides a general framework for manually upgrading an existing Tor relay.

It does not guarantee:

- Zero downtime.
- Compatibility with every Tor installation.
- Compatibility with every existing configuration.
- Successful rollback across all Tor versions.
- Preservation of relay flags or network status.
- Successful deployment on untested hardware.

The exact upgrade procedure depends on your operating system, Tor installation method, systemd configuration, and relay data directory.

**Manual upgrade and rollback procedures remain unverified end to end for this project.**

---

## Related Documentation

- [Getting Started](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Getting-Started)
- [Build Configuration](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Build-Configuration)
- [Testing and Validation](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Testing-and-Validation)
- [Security and Verification](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Security-and-Verification)
- [Rollback and Recovery](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Rollback-and-Recovery)
- [Troubleshooting](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Troubleshooting)

---

**Upgrade principle:** Protect your relay identity, validate the replacement binary, preserve a recovery path, and verify the running service after deployment.

[Return to Wiki Home](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki)
