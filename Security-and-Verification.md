<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Security and Verification</span></h1><p><span>Security is a foundational principle of </span><strong><span>tor-raspberry-pi-build</span></strong><span>.</span></p><p><span>This project is designed to download, authenticate, and compile Tor from official source releases while minimizing the risk of building tampered source code or unintentionally modifying an existing Tor relay.</span></p><p><span>This guide explains the verification mechanisms implemented in </span><code><span>build-tor.sh</span></code><span>, their security benefits, and their limitations.</span></p><p><strong><span>Current project release:</span></strong><span> </span><a href="https://github.com/thewanderingodin/tor-raspberry-pi-build/releases/tag/v1.0.1"><span>v1.0.1</span></a></p><div><hr></div><h2><span>1. Security Philosophy</span></h2><p><span>The project follows four core principles:</span></p><ol start="1"><li><p><strong><span>Authenticate the source.</span></strong><span> Verify that release metadata was signed by an approved Tor release-signing key.</span></p></li><li><p><strong><span>Verify integrity.</span></strong><span> Confirm that the downloaded source archive matches its authenticated SHA-256 checksum.</span></p></li><li><p><strong><span>Separate building from deployment.</span></strong><span> Compile Tor without automatically installing it or modifying an existing relay.</span></p></li><li><p><strong><span>Fail when verification cannot be established.</span></strong><span> Do not proceed with compilation if required signature or checksum checks fail.</span></p></li></ol><p><span>These measures provide defense against several supply-chain risks, but they do not guarantee that the source code, compiler, operating system, or resulting binary is free from vulnerabilities.</span></p><div><hr></div><h2><span>2. Understanding the Verification Process</span></h2><p><span>The build script uses a two-stage cryptographic verification process.</span></p><pre><code><span>Official Tor Distribution Server
             |
             v
    Download Tor Source
      tor-X.Y.Z.W.tar.gz
             |
             +----------------------------+
             |                            |
             v                            v
   Download SHA-256 File       Download Detached Signature
   tor-X.Y.Z.W.tar.gz.sha256sum  tor-X.Y.Z.W.tar.gz.sha256sum.asc
             |                            |
             |                            v
             |                  Retrieve Approved Signing Keys
             |                            |
             |                            v
             |                  Verify OpenPGP Signature
             |                            |
             |                            v
             |                  Check Approved Fingerprint
             |                            |
             +-------------+--------------+
                           |
                           v
                  Verify SHA-256 Digest
                           |
                           v
                    Extract Source
                           |
                           v
                    Compile Tor
                           |
                           v
                 Verify Binary Version</span></code></pre><p><span>The critical distinction is that the script authenticates the checksum file first, then uses that authenticated checksum to verify the downloaded source archive.</span></p><div><hr></div><h2><span>3. Official Source Downloads</span></h2><p><span>The script retrieves source files from:</span></p><p><a href="https://dist.torproject.org/"><span>https://dist.torproject.org/</span></a></p><p><span>The default source version is:</span></p><pre><code><span>TOR_VERSION="${TOR_VERSION:-0.4.9.16}"</span></code></pre><p><span>For the default version, the script downloads:</span></p>
File | Purpose
-- | --
tor-0.4.9.16.tar.gz | Tor source archive
tor-0.4.9.16.tar.gz.sha256sum | Expected SHA-256 digest
tor-0.4.9.16.tar.gz.sha256sum.asc | Detached OpenPGP signature for the checksum file

<p><span>These are proposed improvements, not features already implemented in v1.0.1.</span></p><div><hr></div><h2><span>14. Reporting Security Issues</span></h2><p><span>If you discover a potential security vulnerability:</span></p><ul><li><p><span>Avoid publishing sensitive exploit details before the maintainer has an opportunity to investigate.</span></p></li><li><p><span>Check whether the repository provides a private vulnerability reporting option under GitHub's security settings.</span></p></li><li><p><span>If private reporting is unavailable, contact the maintainer through an appropriate private channel where possible.</span></p></li></ul><p><span>For non-sensitive bugs and feature requests, use:</span></p><p><a href="https://github.com/thewanderingodin/tor-raspberry-pi-build/issues"><span>GitHub Issues</span></a></p><div><hr></div><h2><span>15. Additional Resources</span></h2><ul><li><p><a href="https://www.torproject.org/"><span>Official Tor Project</span></a></p></li><li><p><a href="https://dist.torproject.org/"><span>Official Tor Source Distribution</span></a></p></li><li><p><a href="https://gnupg.org/documentation/"><span>GnuPG Documentation</span></a></p></li><li><p><a href="https://docs.github.com/en/actions/security-guides/security-hardening-for-github-actions"><span>GitHub Actions Security Guidance</span></a></p></li><li><p><a href="https://github.com/thewanderingodin/tor-raspberry-pi-build"><span>Project Source Code</span></a></p></li></ul><div><hr></div><h2><span>Summary</span></h2><p><span>The project uses a layered verification process:</span></p><p><strong><span>Approved OpenPGP signature → Authenticated SHA-256 checksum → Source compilation → Binary version verification</span></strong></p><p><span>These mechanisms improve confidence in the authenticity and integrity of the downloaded source and help keep compilation separate from deployment.</span></p><p><span>They do not replace independent key verification, software testing, operating system security, or careful relay upgrade procedures.</span></p><p><strong><span>Verify the source. Validate the build. Deploy deliberately.</span></strong></p></body></html><!--EndFragment-->
</body>
</html># Security and Verification

Security is a foundational principle of **tor-raspberry-pi-build**.

This project is designed to download, authenticate, and compile Tor from official source releases while minimizing the risk of building tampered source code or unintentionally modifying an existing Tor relay.

This guide explains the verification mechanisms implemented in `build-tor.sh`, their security benefits, and their limitations.

**Current project release:** [[v1.0.1](https://github.com/thewanderingodin/tor-raspberry-pi-build/releases/tag/v1.0.1)](https://github.com/thewanderingodin/tor-raspberry-pi-build/releases/tag/v1.0.1)

---

## 1. Security Philosophy

The project follows four core principles:

1. **Authenticate the source.** Verify that release metadata was signed by an approved Tor release-signing key.
2. **Verify integrity.** Confirm that the downloaded source archive matches its authenticated SHA-256 checksum.
3. **Separate building from deployment.** Compile Tor without automatically installing it or modifying an existing relay.
4. **Fail when verification cannot be established.** Do not proceed with compilation if required signature or checksum checks fail.

These measures provide defense against several supply-chain risks, but they do not guarantee that the source code, compiler, operating system, or resulting binary is free from vulnerabilities.

---

## 2. Understanding the Verification Process

The build script uses a two-stage cryptographic verification process.

```text
Official Tor Distribution Server
             |
             v
    Download Tor Source
      tor-X.Y.Z.W.tar.gz
             |
             +----------------------------+
             |                            |
             v                            v
   Download SHA-256 File       Download Detached Signature
   tor-X.Y.Z.W.tar.gz.sha256sum  tor-X.Y.Z.W.tar.gz.sha256sum.asc
             |                            |
             |                            v
             |                  Retrieve Approved Signing Keys
             |                            |
             |                            v
             |                  Verify OpenPGP Signature
             |                            |
             |                            v
             |                  Check Approved Fingerprint
             |                            |
             +-------------+--------------+
                           |
                           v
                  Verify SHA-256 Digest
                           |
                           v
                    Extract Source
                           |
                           v
                    Compile Tor
                           |
                           v
                 Verify Binary Version
```

The critical distinction is that the script authenticates the checksum file first, then uses that authenticated checksum to verify the downloaded source archive.

---

## 3. Official Source Downloads

The script retrieves source files from:

https://dist.torproject.org/

The default source version is:

```bash
TOR_VERSION="${TOR_VERSION:-0.4.9.16}"
```

For the default version, the script downloads:

| File | Purpose |
|---|---|
| `tor-0.4.9.16.tar.gz` | Tor source archive |
| `tor-0.4.9.16.tar.gz.sha256sum` | Expected SHA-256 digest |
| `tor-0.4.9.16.tar.gz.sha256sum.asc` | Detached OpenPGP signature for the checksum file |

The script uses HTTPS for these downloads.

### Why HTTPS Matters

HTTPS provides transport encryption and server authentication, helping protect downloads against network interception and modification.

However, HTTPS alone does not provide the same independent release-authentication assurance as verifying an approved OpenPGP signature.

That is why the script performs additional cryptographic checks.

---

## 4. OpenPGP Signature Verification

OpenPGP is used to authenticate the downloaded checksum file.

The script downloads the detached signature and verifies it using GnuPG.

### Approved Signing-Key Fingerprints

The uploaded `build-tor.sh` contains the following approved primary-key fingerprints:

```text
514102454D0A87DB0767A1EBBE6A0531C18A9179
B74417EDDF22AC9F9E90F49142E86A2A11F48D36
2133BC600AB133E1D826D173FE43009C4607B1FB
```

These fingerprints are embedded in the script as an allowlist.

**Important:** These are the fingerprints configured in this project. Before trusting them for a new deployment, independently compare them against authoritative Tor Project signing-key documentation. Their current validity and authorization have not been independently reverified as part of this Wiki guide.

### Key Retrieval

The script attempts to retrieve each approved key from:

```text
hkps://keys.openpgp.org
```

It uses a temporary GnuPG home directory rather than importing keys into the user's normal GnuPG keyring.

The temporary directory is created with:

```bash
GPG_HOME="$(mktemp -d)"
chmod 700 "$GPG_HOME"
```

This helps isolate the verification operation from existing personal GnuPG configuration.

### Signature Verification

The script uses GnuPG to verify the detached signature against the checksum file.

It captures GnuPG's machine-readable status output and searches for a `VALIDSIG` result matching an approved fingerprint.

The relevant verification logic is:

```bash
verified=false

for key in "${TOR_SIGNERS[@]}"; do
  if awk -v key="$key" \
    '$1=="[GNUPG:]" && $2=="VALIDSIG" &&
     ($3==key || $NF==key) {found=1}
     END {exit !found}' "$GPG_HOME/verify.log"; then
    verified=true
    break
  fi
done

[[ "$verified" == true ]] ||
  fail 'Signature does not match an approved Tor signing key.'
```

### What This Check Establishes

The script requires a GnuPG `VALIDSIG` status record that matches an approved fingerprint.

This helps prevent acceptance of a checksum file signed only by an unrelated key.

### Important Limitations

The current implementation checks for an approved `VALIDSIG` record but does not separately enforce every possible GnuPG trust, revocation, expiration, or policy status.

The key-retrieval and signature-verification commands also use `|| true`, allowing the script to collect and evaluate results without immediately terminating on those command failures.

The subsequent fingerprint check is the principal acceptance gate.

A future security-hardening release could strengthen this logic by explicitly checking GnuPG's overall verification exit status and relevant key-status conditions.

---

## 5. SHA-256 Checksum Verification

After authenticating the checksum file, the script verifies the downloaded Tor source archive.

The relevant command is:

```bash
sha256sum -c "${ARCHIVE}.sha256sum" ||
  fail 'Checksum mismatch.'
```

### What Is SHA-256?

SHA-256 is a cryptographic hash function that produces a 256-bit digest.

Even a small change to a file will, with overwhelming probability, produce a different digest.

The script compares the downloaded source archive against the digest provided in the authenticated checksum file.

### Successful Verification

For a valid source archive, the checksum tool should report a successful match.

For example:

```text
tor-0.4.9.16.tar.gz: OK
```

### Failed Verification

If the archive does not match the expected digest, the script stops.

It does not intentionally proceed to extraction and compilation after a failed checksum check.

### Why Signature Verification Comes First

An attacker who can replace both an archive and an unauthenticated checksum file could provide a matching digest for malicious content.

Authenticating the checksum file before relying on its digest helps address this risk.

---

## 6. Failure Handling

The build script uses:

```bash
set -Eeuo pipefail
```

These Bash options help detect command failures, unset variables, and pipeline errors.

The script also defines a failure handler:

```bash
fail() {
  printf '\n[ERROR] %s\n' "$*" >&2
  exit 1
}
```

An error trap provides additional diagnostic information when a command fails.

### Verification Failures

The script is designed to stop compilation when:

- No signature matches an approved fingerprint.
- The downloaded source archive fails SHA-256 verification.
- A required download or build command fails.
- The compiled Tor binary is missing.
- The compiled binary reports an unexpected version.

### Never Bypass Failed Verification

If signature or checksum verification fails:

1. Stop the build.
2. Check that the requested Tor version exists.
3. Confirm the official release-signing keys.
4. Inspect download and GnuPG errors.
5. Retry only after understanding the cause.

Do not disable signature verification or checksum validation merely to make the build succeed.

---

## 7. Protecting Existing Tor Relays

One of the project's most important safety features is its separation of compilation and deployment.

The script does not contain commands to install the compiled Tor binary into the system.

It also does not intentionally:

- Replace `/usr/bin/tor` or `/usr/local/bin/tor`.
- Edit Tor configuration files.
- Modify Tor relay identity keys.
- Replace systemd unit files.
- Stop or restart Tor services.
- Change relay network configuration.

### What the Script Does Change

The script is not entirely read-only.

It:

- Runs `sudo apt-get update`.
- Installs build dependencies using `sudo apt-get install`.
- Downloads files into the configured build directory.
- Removes an existing extracted source directory for the selected version inside the build directory.
- Extracts and compiles source code.

The dependency installation may change system packages or their dependencies.

For that reason, users should review the script and understand its system-level effects before execution.

### Relay Identity Preservation

Tor relay identity is associated with persistent cryptographic key material stored in the relay's data directory.

The build script does not intentionally access or modify that identity material.

However, a future manual installation or migration can affect relay operation if configuration or identity files are mishandled.

Always back up the relevant configuration and identity material before performing a manual upgrade.

See [[Upgrading an Existing Relay](app://-/Upgrading-an-Existing-Relay)](Upgrading-an-Existing-Relay).

---

## 8. Temporary GnuPG Directory

The script creates a temporary GnuPG home directory for key retrieval and verification.

After successful verification, it removes that directory:

```bash
rm -rf "$GPG_HOME"
```

This prevents verification keys and temporary GnuPG data from being unnecessarily retained after successful execution.

### Current Limitation

If verification fails before the cleanup command is reached, the temporary directory may remain on disk.

A future improvement could use an exit trap to guarantee cleanup on both success and failure.

---

## 9. Compiled Binary Verification

After compilation, the script locates the expected Tor binary:

```bash
BINARY="$PWD/src/app/tor"
```

It checks that the file exists and is executable:

```bash
[[ -x "$BINARY" ]] ||
  fail 'Compiled binary not found.'
```

It then executes the binary with:

```bash
"$BINARY" --version
```

Finally, it confirms that the reported version matches the requested Tor version.

### What This Verifies

These checks establish that:

- The expected binary file was produced.
- The file is executable.
- The binary reports the requested Tor version.

### What This Does Not Verify

The version check does not prove that:

- The compiled binary is free from vulnerabilities.
- Every Tor feature operates correctly.
- The build is reproducible across different systems.
- The binary is safe to deploy to an existing relay.

Additional testing is recommended.

---

## 10. Running the Tor Test Suite

The build script does not automatically run the full Tor test suite.

After a successful default build, users can run:

```bash
cd "$HOME/tor-build/tor-0.4.9.16"
make check
```

### Documented Validation Results

The project was tested on November 8, 2026, using a Raspberry Pi 2 Model B Rev 1.1 running Raspbian GNU/Linux 12 (Bookworm).

| Test Result | Count |
|---|---:|
| Passed | 32 |
| Skipped | 2 |
| Failed | 0 |

These results are specific to the documented test configuration.

They do not guarantee identical results on other hardware, operating systems, or Tor versions.

See [[Testing and Validation](app://-/Testing-and-Validation)](Testing-and-Validation).

---

## 11. Supply-Chain Security Considerations

Cryptographic verification is only one component of software supply-chain security.

### Threats Addressed

The current implementation helps protect against:

- Accidental source archive corruption.
- Source archives that do not match authenticated checksums.
- Checksum files signed only by keys outside the configured allowlist.
- Unintended replacement of a running Tor installation during compilation.

### Threats Not Fully Addressed

The script does not independently protect against every possible threat, including:

- Compromised or incorrectly approved signing keys.
- Vulnerabilities in the official Tor source code.
- Compromised build dependencies.
- A compromised compiler or operating system.
- Malicious modifications to the build script itself.
- Incorrect or unsafe manual deployment procedures.
- Compromised GitHub accounts or repository permissions.

### Recommended Practices

Before using the project on a production system:

1. Review the build script.
2. Independently verify the approved signing-key fingerprints.
3. Review the selected Tor release notes.
4. Keep the operating system and build dependencies maintained.
5. Run the Tor test suite after compilation.
6. Maintain secure backups of existing relay configuration and identity material.
7. Test manual deployment and rollback procedures before relying on them operationally.

---

## 12. GitHub Actions Security

The repository includes two GitHub Actions workflows.

### Bash Validation

This workflow performs:

- Bash syntax checking using `bash -n`.
- ShellCheck static analysis.

It helps identify scripting mistakes before changes are released.

Passing these checks does not establish that the script is free from security vulnerabilities.

### Tor Release Monitor

This workflow:

- Reads the configured Tor version from `build-tor.sh`.
- Checks the official Tor source distribution directory.
- Compares stable four-component version numbers.
- Is designed to create a GitHub Issue when a newer version is detected.
- Checks for existing issues to avoid duplicate notifications.

The monitoring workflow does not automatically download, compile, install, or deploy new Tor versions.

### Validation Status

As of November 8, 2026:

- Bash Validation completed successfully.
- Tor Release Monitor successfully detected the configured and latest available source versions.
- Automatic GitHub Issue creation had not yet been independently tested.

---

## 13. Security Improvement Roadmap

Potential future improvements include:

| Improvement | Purpose |
|---|---|
| Enforce complete GnuPG verification status | Strengthen signature acceptance conditions |
| Verify signing-key status explicitly | Improve handling of expired or revoked keys |
| Guarantee temporary directory cleanup | Remove verification artifacts after failures |
| Add optional `make check` execution | Make post-build testing easier |
| Pin GitHub Actions to immutable commit hashes | Reduce exposure to mutable action references |
| Add automated security analysis | Detect additional script and workflow risks |
| Validate additional Raspberry Pi platforms | Expand independently tested compatibility |
| Test complete upgrade and rollback procedures | Improve confidence in operational recovery |

These are proposed improvements, not features already implemented in v1.0.1.

---

## 14. Reporting Security Issues

If you discover a potential security vulnerability:

- Avoid publishing sensitive exploit details before the maintainer has an opportunity to investigate.
- Check whether the repository provides a private vulnerability reporting option under GitHub's security settings.
- If private reporting is unavailable, contact the maintainer through an appropriate private channel where possible.

For non-sensitive bugs and feature requests, use:

[[GitHub Issues](https://github.com/thewanderingodin/tor-raspberry-pi-build/issues)](https://github.com/thewanderingodin/tor-raspberry-pi-build/issues)

---

## 15. Additional Resources

- [[Official Tor Project](https://www.torproject.org/)](https://www.torproject.org/)
- [[Official Tor Source Distribution](https://dist.torproject.org/)](https://dist.torproject.org/)
- [[GnuPG Documentation](https://gnupg.org/documentation/)](https://gnupg.org/documentation/)
- [[GitHub Actions Security Guidance](https://docs.github.com/en/actions/security-guides/security-hardening-for-github-actions)](https://docs.github.com/en/actions/security-guides/security-hardening-for-github-actions)
- [[Project Source Code](https://github.com/thewanderingodin/tor-raspberry-pi-build)](https://github.com/thewanderingodin/tor-raspberry-pi-build)

---

## Summary

The project uses a layered verification process:

**Approved OpenPGP signature → Authenticated SHA-256 checksum → Source compilation → Binary version verification**

These mechanisms improve confidence in the authenticity and integrity of the downloaded source and help keep compilation separate from deployment.

They do not replace independent key verification, software testing, operating system security, or careful relay upgrade procedures.

**Verify the source. Validate the build. Deploy deliberately.**