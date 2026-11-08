
# Testing and Validation

This guide explains how to validate a Tor binary compiled using **tor-raspberry-pi-build**, run the Tor test suite, and interpret the results.

**Applicable release:** [v1.0.1](https://github.com/thewanderingodin/tor-raspberry-pi-build/releases/tag/v1.0.1)

The build script automatically checks that the compiled binary exists and reports the expected version. Running the Tor test suite is a separate, manual step.

---

## 1. Validation Overview

Validation consists of three stages:

| Stage | Purpose | Automatic? |
|---|---|---|
| Source verification | Authenticate the checksum signature and verify source integrity | Yes |
| Build verification | Confirm the compiled binary exists and reports the expected version | Yes |
| Tor test suite | Execute the source project's automated tests | No |

A successful build does not guarantee that the resulting binary is ready for production deployment.

---

## 2. Verify the Compiled Binary

After a successful build using the default settings, the Tor binary should be located at:

```text
~/tor-build/tor-0.4.9.16/src/app/tor
```

### Confirm the Binary Exists

```bash
ls -lh "$HOME/tor-build/tor-0.4.9.16/src/app/tor"
```

The command should display the compiled executable.

### Check the Binary Version

```bash
"$HOME/tor-build/tor-0.4.9.16/src/app/tor" --version
```

Confirm that the reported version matches the version selected during compilation.

### Compare Against the Installed Version

If Tor is already installed on the system:

```bash
tor --version
```

This checks the Tor executable resolved through your system's `PATH`.

The installed version may differ from the newly compiled version.

**Important:** The build script does not automatically replace the installed Tor binary.

---

## 3. Run the Tor Test Suite

The Tor source distribution includes automated tests that can be executed after compilation.

### Navigate to the Source Directory

For the default build:

```bash
cd "$HOME/tor-build/tor-0.4.9.16"
```

### Execute the Tests

```bash
make check
```

The test suite may take additional time on older Raspberry Pi hardware.

Allow the process to finish before evaluating the results.

### Check the Exit Status

Immediately after the command completes, run:

```bash
echo $?
```

An exit status of `0` indicates that `make check` completed successfully.

A nonzero status indicates an error or test failure that requires investigation.

### Save Test Output

To retain a log of the test run:

```bash
make check 2>&1 | tee "$HOME/tor-test-results.log"
```

When using this command, enable pipeline failure reporting first if you want the pipeline's exit status to reflect a failed `make check`:

```bash
set -o pipefail
make check 2>&1 | tee "$HOME/tor-test-results.log"
echo $?
```

The log can be useful when diagnosing failures or reporting issues.

---

## 4. Documented Test Results

The project was successfully compiled and tested on November 8, 2026.

### Tested Environment

| Component | Configuration |
|---|---|
| Hardware | Raspberry Pi 2 Model B Rev 1.1 |
| Operating System | Raspbian GNU/Linux 12 (Bookworm) |
| Architecture | ARMv7 (armhf) |
| Tor Version | `0.4.9.16` |
| Parallel Build Jobs | `2` |
| Test Command | `make check` |

### Test Results

| Result | Count |
|---|---:|
| Passed | 32 |
| Skipped | 2 |
| Failed | 0 |

**Result:** The documented test run completed without reported test failures.

These results apply to the tested environment. Other Raspberry Pi models, operating systems, and Tor versions have not been independently validated.

---

## 5. Understanding Test Results

### Passed

A passed test indicates that the tested functionality behaved as expected under the conditions exercised by that test.

### Skipped

A skipped test was not executed or was excluded under the test environment's conditions.

Skipped tests do not automatically indicate a problem, but the reason for skipping should be reviewed when evaluating a production build.

### Failed

A failed test indicates that a test did not meet its expected result.

Possible causes include:

- Missing or incompatible dependencies.
- Insufficient memory or system resources.
- Environment-specific incompatibilities.
- Problems with the compiled source.
- Test configuration or execution errors.

Do not assume a failed test is harmless without investigating its cause.

---

## 6. Troubleshooting Test Failures

### Confirm the Correct Source Directory

Make sure you are running the tests from the directory containing the compiled Tor source:

```bash
pwd
```

For the default build, this should be:

```text
/home/<username>/tor-build/tor-0.4.9.16
```

### Check Available Memory

```bash
free -h
```

### Check Disk Space

```bash
df -h
```

### Review Test Output

If you saved a test log:

```bash
less "$HOME/tor-test-results.log"
```

Look for failed test names, error messages, and relevant diagnostic output.

### Report Reproducible Failures

When reporting a failure, include:

- Raspberry Pi model.
- Operating system and architecture.
- Tor version.
- Build configuration.
- Command used.
- Relevant error messages and test results.

Do not include private relay keys, credentials, or other sensitive information in public reports.

[Report an Issue](https://github.com/thewanderingodin/tor-raspberry-pi-build/issues)

---

## 7. Validation Limitations

A successful build and test run provide useful evidence that the compiled software operates correctly in the tested environment.

However, they do not establish that:

- Every Tor feature has been tested.
- The binary is free from security vulnerabilities.
- The build is reproducible across different hardware.
- The binary is compatible with every existing Tor configuration.
- A manual upgrade or rollback will succeed.
- An existing relay will continue operating correctly after deployment.

**The manual upgrade and rollback procedures have not yet been independently tested end to end.**

Before deploying a compiled binary to an existing relay, preserve configuration and identity material, review the upgrade procedure, and prepare a recovery plan.

---

## 8. Validation Checklist

Before considering a compiled Tor binary for deployment:

- [ ] The source archive passed OpenPGP signature verification.
- [ ] The source archive passed SHA-256 verification.
- [ ] Compilation completed successfully.
- [ ] The compiled binary exists and is executable.
- [ ] The binary reports the expected Tor version.
- [ ] `make check` completed successfully.
- [ ] Any skipped tests have been reviewed.
- [ ] Test failures, if any, have been investigated.
- [ ] The existing Tor configuration and identity material are backed up.
- [ ] A rollback plan is available.

Completing this checklist improves deployment readiness but does not guarantee a successful production upgrade.

---

## Related Documentation

- [Getting Started](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Getting-Started)
- [Security and Verification](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Security-and-Verification)
- [Build Configuration](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Build-Configuration)
- [Upgrading an Existing Relay](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Upgrading-an-Existing-Relay)
- [Troubleshooting](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki/Troubleshooting)

---

**Validation principle:** Verify the source, confirm the binary, run the tests, and investigate failures before deployment.

[Return to Wiki Home](https://github.com/thewanderingodin/tor-raspberry-pi-build/wiki)
