<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Security and Verification</span></h1><p><strong><span>tor-raspberry-pi-build</span></strong><span> uses OpenPGP signatures and SHA-256 checksums to authenticate and verify Tor source archives before compilation.</span></p><p><span>This guide explains the security checks implemented in </span><code><span>build-tor.sh</span></code><span>, what they protect against, and their limitations.</span></p><p><strong><span>Applicable release:</span></strong><span> </span><a href="https://github.com/thewanderingodin/tor-raspberry-pi-build/releases/tag/v1.0.1"><span>v1.0.1</span></a></p><div><hr></div><h2><span>1. Verification Overview</span></h2><p><span>The build process uses two complementary cryptographic checks:</span></p><ol start="1"><li><p><strong><span>OpenPGP authentication:</span></strong><span> Verify that the downloaded checksum file was signed using an approved Tor release-signing key.</span></p></li><li><p><strong><span>SHA-256 integrity verification:</span></strong><span> Confirm that the downloaded source archive matches the authenticated checksum.</span></p></li></ol><h3><span>Verification Sequence</span></h3><pre><code><span>Official Tor Distribution Server
              |
              v
     Download Source Archive
              |
              v
    Download SHA-256 Checksum
      and OpenPGP Signature
              |
              v
    Retrieve Approved Keys
              |
              v
    Verify OpenPGP Signature
              |
              v
    Match Approved Fingerprint
              |
              v
     Verify SHA-256 Checksum
              |
              v
       Extract and Compile</span></code></pre><p><span>The checksum file is authenticated before its contents are trusted to validate the source archive.</span></p><p><span>This prevents an unauthenticated checksum file from being sufficient to authorize compilation.</span></p><div><hr></div><h2><span>2. OpenPGP Signature Verification</span></h2><p><span>OpenPGP provides cryptographic authentication of the checksum file.</span></p><p><span>The build script downloads the detached signature associated with the selected Tor source release and verifies it using GnuPG.</span></p><h3><span>Approved Signing-Key Fingerprints</span></h3><p><span>The script contains an explicit allowlist of signing-key fingerprints:</span></p><pre><code><span>514102454D0A87DB0767A1EBBE6A0531C18A9179
B74417EDDF22AC9F9E90F49142E86A2A11F48D36
2133BC600AB133E1D826D173FE43009C4607B1FB</span></code></pre><p><span>These are the fingerprints configured in the project's v1.0.1 build script.</span></p><p><strong><span>Security recommendation:</span></strong><span> Independently verify these fingerprints against authoritative Tor Project signing-key documentation before relying on them. Their current authorization and validity have not been independently reverified for this guide.</span></p><h3><span>Key Retrieval</span></h3><p><span>The script attempts to retrieve approved signing keys from:</span></p><pre><code><span>hkps://keys.openpgp.org</span></code></pre><p><span>GnuPG uses a temporary home directory created with:</span></p><pre><code><span>GPG_HOME="$(mktemp -d)"
chmod 700 "$GPG_HOME"</span></code></pre><p><span>This isolates the verification keys from the user's existing GnuPG keyring.</span></p><h3><span>Signature Validation</span></h3><p><span>The script invokes GnuPG with </span><code><span>--status-fd 1</span></code><span> to capture machine-readable verification results.</span></p><p><span>It examines the resulting status output for a </span><code><span>VALIDSIG</span></code><span> record matching an approved fingerprint.</span></p><p><span>The relevant logic is:</span></p><pre><code><span>verified=false

for key in "${TOR_SIGNERS[@]}"; do
  if awk -v key="$key" \
    '$1=="[GNUPG:]" &amp;&amp; $2=="VALIDSIG" &amp;&amp;
     ($3==key || $NF==key) {found=1}
     END {exit !found}' "$GPG_HOME/verify.log"; then
    verified=true
    break
  fi
done

[[ "$verified" == true ]] ||
  fail 'Signature does not match an approved Tor signing key.'</span></code></pre><p><span>A checksum file without a matching approved </span><code><span>VALIDSIG</span></code><span> record is rejected.</span></p><h3><span>Current Verification Limitations</span></h3><p><span>The implementation has several important limitations:</span></p><ul><li><p><span>It does not independently enforce every GnuPG trust, revocation, expiration, or policy status.</span></p></li><li><p><span>The GnuPG verification command uses </span><code><span>|| true</span></code><span>, so its overall exit status is not directly enforced.</span></p></li><li><p><span>Signature acceptance relies primarily on detecting an approved </span><code><span>VALIDSIG</span></code><span> record.</span></p></li><li><p><span>The configured fingerprint allowlist must be maintained as official signing keys change.</span></p></li></ul><p><span>These limitations do not mean that signature verification is absent. They identify areas where the implementation could be strengthened.</span></p><p><span>A future security-focused release should explicitly evaluate the complete GnuPG verification result and relevant key-status conditions.</span></p><div><hr></div><h2><span>3. SHA-256 Integrity Verification</span></h2><p><span>Once the checksum file passes OpenPGP authentication, the script verifies the downloaded source archive using SHA-256.</span></p><h3><span>Downloaded Files</span></h3><p><span>For the default Tor version, the verification process uses:</span></p>
File | Purpose
-- | --
tor-0.4.9.16.tar.gz | Source archive
tor-0.4.9.16.tar.gz.sha256sum | Expected SHA-256 checksum
tor-0.4.9.16.tar.gz.sha256sum.asc | OpenPGP signature

<p><span>These files are downloaded from the official Tor distribution server:</span></p><p><a href="https://dist.torproject.org/"><span>https://dist.torproject.org/</span></a></p><h3><span>Checksum Validation</span></h3><p><span>The script executes:</span></p><pre><code><span>sha256sum -c "${ARCHIVE}.sha256sum" ||
  fail 'Checksum mismatch.'</span></code></pre><p><span>A successful check should produce output similar to:</span></p><pre><code><span>tor-0.4.9.16.tar.gz: OK</span></code></pre><p><span>If the checksum does not match, compilation stops.</span></p><h3><span>Why Both Checks Are Necessary</span></h3><p><span>A SHA-256 checksum establishes whether a file matches an expected digest, but it does not independently establish who supplied that digest.</span></p><p><span>An attacker capable of replacing both a source archive and an unauthenticated checksum file could generate matching values.</span></p><p><span>OpenPGP authentication addresses this by requiring the checksum file to be associated with an approved signing key.</span></p><p><span>The two checks therefore serve different purposes:</span></p><ul><li><p><strong><span>OpenPGP:</span></strong><span> Authenticates the signed checksum file.</span></p></li><li><p><strong><span>SHA-256:</span></strong><span> Verifies the integrity of the source archive against that checksum.</span></p></li></ul><p><span>Neither mechanism guarantees that the official source code itself is free from vulnerabilities.</span></p><div><hr></div><h2><span>4. Verification Failure Handling</span></h2><p><span>The build script uses strict Bash error-handling options:</span></p><pre><code><span>set -Eeuo pipefail</span></code></pre><p><span>It also provides explicit failure messages when cryptographic verification cannot be established.</span></p><h3><span>Signature Verification Failure</span></h3><p><span>If no approved signature is detected, the script reports:</span></p><pre><code><span>[ERROR] Signature does not match an approved Tor signing key.</span></code></pre><p><span>Possible causes include:</span></p><ul><li><p><span>Signing keys could not be retrieved.</span></p></li><li><p><span>The signature is missing, corrupted, or invalid.</span></p></li><li><p><span>The release was signed using a key not included in the configured allowlist.</span></p></li><li><p><span>The checksum file or signature has been modified.</span></p></li></ul><h3><span>Checksum Verification Failure</span></h3><p><span>If the source archive does not match its authenticated checksum, the script reports:</span></p><pre><code><span>[ERROR] Checksum mismatch.</span></code></pre><p><span>Possible causes include:</span></p><ul><li><p><span>An incomplete download.</span></p></li><li><p><span>A corrupted archive.</span></p></li><li><p><span>A mismatch between the archive and checksum file.</span></p></li><li><p><span>Unauthorized modification of the downloaded content.</span></p></li></ul><h3><span>Recommended Response</span></h3><p><span>When cryptographic verification fails:</span></p><ol start="1"><li><p><span>Stop and review the error.</span></p></li><li><p><span>Confirm the requested Tor release exists.</span></p></li><li><p><span>Check connectivity to the official distribution server and signing-key server.</span></p></li><li><p><span>Independently confirm the approved signing-key fingerprints.</span></p></li><li><p><span>Retry only after identifying and resolving the problem.</span></p></li></ol><p><strong><span>Never bypass signature or checksum verification simply to complete a build.</span></strong></p><h3><span>Temporary GnuPG Data</span></h3><p><span>After successful verification, the script removes its temporary GnuPG directory.</span></p><p><span>However, if verification fails before cleanup, temporary files may remain.</span></p><p><span>An exit trap could improve cleanup reliability in a future release.</span></p><div><hr></div><h2><span>5. Security Scope and Limitations</span></h2><p><span>Cryptographic verification reduces the risk of compiling corrupted or unauthorized source archives, but it is not a complete software supply-chain security solution.</span></p><h3><span>Protections Provided</span></h3><p><span>The script helps protect against:</span></p><ul><li><p><span>Accidental corruption of downloaded Tor source archives.</span></p></li><li><p><span>Archives that do not match authenticated SHA-256 checksums.</span></p></li><li><p><span>Checksum files signed only by keys outside the configured fingerprint allowlist.</span></p></li><li><p><span>Compilation proceeding after failed required cryptographic checks.</span></p></li></ul><h3><span>Risks Outside Its Scope</span></h3><p><span>The script does not independently protect against:</span></p><ul><li><p><span>Compromised or incorrectly approved signing keys.</span></p></li><li><p><span>Vulnerabilities in official Tor source code.</span></p></li><li><p><span>Compromised operating systems or build tools.</span></p></li><li><p><span>Malicious changes to the build script itself.</span></p></li><li><p><span>Vulnerabilities in installed build dependencies.</span></p></li><li><p><span>Unsafe manual installation or deployment procedures.</span></p></li></ul><h3><span>Recommended Security Practices</span></h3><p><span>For users building Tor on production systems:</span></p><ul><li><p><span>Review the build script before execution.</span></p></li><li><p><span>Independently verify approved signing-key fingerprints.</span></p></li><li><p><span>Keep operating system packages and build tools maintained.</span></p></li><li><p><span>Review official Tor release notes and security advisories.</span></p></li><li><p><span>Run the Tor test suite after compilation.</span></p></li><li><p><span>Maintain backups and a rollback plan before deploying a new binary.</span></p></li></ul><p><span>For build testing instructions, see </span><a href="app://-/Testing-and-Validation"><span>Testing and Validation</span></a><span>.</span></p><p><span>For operational deployment precautions, see </span><a href="app://-/Upgrading-an-Existing-Relay"><span>Upgrading an Existing Relay</span></a><span>.</span></p><div><hr></div><h2><span>6. Reporting Security Vulnerabilities</span></h2><p><span>Security reports help improve the reliability and safety of this community project.</span></p><p><span>If you discover a potential vulnerability:</span></p><ol start="1"><li><p><span>Check whether the repository supports private vulnerability reporting through GitHub.</span></p></li><li><p><span>Prefer private disclosure for issues involving sensitive security details.</span></p></li><li><p><span>Include the affected project version, relevant conditions, and steps to reproduce where appropriate.</span></p></li><li><p><span>Avoid publicly sharing sensitive exploit details before the issue can be investigated.</span></p></li></ol><p><span>For general bugs, documentation improvements, and non-sensitive security suggestions:</span></p><p><a href="https://github.com/thewanderingodin/tor-raspberry-pi-build/issues"><span>Open a GitHub Issue</span></a></p><h3><span>Additional Resources</span></h3><ul><li><p><a href="https://www.torproject.org/"><span>Official Tor Project</span></a></p></li><li><p><a href="https://dist.torproject.org/"><span>Official Tor Source Distribution</span></a></p></li><li><p><a href="https://gnupg.org/documentation/"><span>GnuPG Documentation</span></a></p></li><li><p><a href="https://github.com/thewanderingodin/tor-raspberry-pi-build"><span>Project Source Code</span></a></p></li></ul><div><hr></div><p><strong><span>Security principle:</span></strong><span> Authenticate the checksum, verify the source, and never bypass a failed verification.</span></p><p><a href="app://-/Home"><span>Return to Wiki Home</span></a></p></body></html><!--EndFragment-->
</body>
</html># Security and Verification

**tor-raspberry-pi-build** uses OpenPGP signatures and SHA-256 checksums to authenticate and verify Tor source archives before compilation.

This guide explains the security checks implemented in `build-tor.sh`, what they protect against, and their limitations.

**Applicable release:** [[v1.0.1](https://github.com/thewanderingodin/tor-raspberry-pi-build/releases/tag/v1.0.1)](https://github.com/thewanderingodin/tor-raspberry-pi-build/releases/tag/v1.0.1)

---

## 1. Verification Overview

The build process uses two complementary cryptographic checks:

1. **OpenPGP authentication:** Verify that the downloaded checksum file was signed using an approved Tor release-signing key.
2. **SHA-256 integrity verification:** Confirm that the downloaded source archive matches the authenticated checksum.

### Verification Sequence

```text
Official Tor Distribution Server
              |
              v
     Download Source Archive
              |
              v
    Download SHA-256 Checksum
      and OpenPGP Signature
              |
              v
    Retrieve Approved Keys
              |
              v
    Verify OpenPGP Signature
              |
              v
    Match Approved Fingerprint
              |
              v
     Verify SHA-256 Checksum
              |
              v
       Extract and Compile
```

The checksum file is authenticated before its contents are trusted to validate the source archive.

This prevents an unauthenticated checksum file from being sufficient to authorize compilation.

---

## 2. OpenPGP Signature Verification

OpenPGP provides cryptographic authentication of the checksum file.

The build script downloads the detached signature associated with the selected Tor source release and verifies it using GnuPG.

### Approved Signing-Key Fingerprints

The script contains an explicit allowlist of signing-key fingerprints:

```text
514102454D0A87DB0767A1EBBE6A0531C18A9179
B74417EDDF22AC9F9E90F49142E86A2A11F48D36
2133BC600AB133E1D826D173FE43009C4607B1FB
```

These are the fingerprints configured in the project's v1.0.1 build script.

**Security recommendation:** Independently verify these fingerprints against authoritative Tor Project signing-key documentation before relying on them. Their current authorization and validity have not been independently reverified for this guide.

### Key Retrieval

The script attempts to retrieve approved signing keys from:

```text
hkps://keys.openpgp.org
```

GnuPG uses a temporary home directory created with:

```bash
GPG_HOME="$(mktemp -d)"
chmod 700 "$GPG_HOME"
```

This isolates the verification keys from the user's existing GnuPG keyring.

### Signature Validation

The script invokes GnuPG with `--status-fd 1` to capture machine-readable verification results.

It examines the resulting status output for a `VALIDSIG` record matching an approved fingerprint.

The relevant logic is:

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

A checksum file without a matching approved `VALIDSIG` record is rejected.

### Current Verification Limitations

The implementation has several important limitations:

- It does not independently enforce every GnuPG trust, revocation, expiration, or policy status.
- The GnuPG verification command uses `|| true`, so its overall exit status is not directly enforced.
- Signature acceptance relies primarily on detecting an approved `VALIDSIG` record.
- The configured fingerprint allowlist must be maintained as official signing keys change.

These limitations do not mean that signature verification is absent. They identify areas where the implementation could be strengthened.

A future security-focused release should explicitly evaluate the complete GnuPG verification result and relevant key-status conditions.

---

## 3. SHA-256 Integrity Verification

Once the checksum file passes OpenPGP authentication, the script verifies the downloaded source archive using SHA-256.

### Downloaded Files

For the default Tor version, the verification process uses:

| File | Purpose |
|---|---|
| `tor-0.4.9.16.tar.gz` | Source archive |
| `tor-0.4.9.16.tar.gz.sha256sum` | Expected SHA-256 checksum |
| `tor-0.4.9.16.tar.gz.sha256sum.asc` | OpenPGP signature |

These files are downloaded from the official Tor distribution server:

https://dist.torproject.org/

### Checksum Validation

The script executes:

```bash
sha256sum -c "${ARCHIVE}.sha256sum" ||
  fail 'Checksum mismatch.'
```

A successful check should produce output similar to:

```text
tor-0.4.9.16.tar.gz: OK
```

If the checksum does not match, compilation stops.

### Why Both Checks Are Necessary

A SHA-256 checksum establishes whether a file matches an expected digest, but it does not independently establish who supplied that digest.

An attacker capable of replacing both a source archive and an unauthenticated checksum file could generate matching values.

OpenPGP authentication addresses this by requiring the checksum file to be associated with an approved signing key.

The two checks therefore serve different purposes:

- **OpenPGP:** Authenticates the signed checksum file.
- **SHA-256:** Verifies the integrity of the source archive against that checksum.

Neither mechanism guarantees that the official source code itself is free from vulnerabilities.

---

## 4. Verification Failure Handling

The build script uses strict Bash error-handling options:

```bash
set -Eeuo pipefail
```

It also provides explicit failure messages when cryptographic verification cannot be established.

### Signature Verification Failure

If no approved signature is detected, the script reports:

```text
[ERROR] Signature does not match an approved Tor signing key.
```

Possible causes include:

- Signing keys could not be retrieved.
- The signature is missing, corrupted, or invalid.
- The release was signed using a key not included in the configured allowlist.
- The checksum file or signature has been modified.

### Checksum Verification Failure

If the source archive does not match its authenticated checksum, the script reports:

```text
[ERROR] Checksum mismatch.
```

Possible causes include:

- An incomplete download.
- A corrupted archive.
- A mismatch between the archive and checksum file.
- Unauthorized modification of the downloaded content.

### Recommended Response

When cryptographic verification fails:

1. Stop and review the error.
2. Confirm the requested Tor release exists.
3. Check connectivity to the official distribution server and signing-key server.
4. Independently confirm the approved signing-key fingerprints.
5. Retry only after identifying and resolving the problem.

**Never bypass signature or checksum verification simply to complete a build.**

### Temporary GnuPG Data

After successful verification, the script removes its temporary GnuPG directory.

However, if verification fails before cleanup, temporary files may remain.

An exit trap could improve cleanup reliability in a future release.

---

## 5. Security Scope and Limitations

Cryptographic verification reduces the risk of compiling corrupted or unauthorized source archives, but it is not a complete software supply-chain security solution.

### Protections Provided

The script helps protect against:

- Accidental corruption of downloaded Tor source archives.
- Archives that do not match authenticated SHA-256 checksums.
- Checksum files signed only by keys outside the configured fingerprint allowlist.
- Compilation proceeding after failed required cryptographic checks.

### Risks Outside Its Scope

The script does not independently protect against:

- Compromised or incorrectly approved signing keys.
- Vulnerabilities in official Tor source code.
- Compromised operating systems or build tools.
- Malicious changes to the build script itself.
- Vulnerabilities in installed build dependencies.
- Unsafe manual installation or deployment procedures.

### Recommended Security Practices

For users building Tor on production systems:

- Review the build script before execution.
- Independently verify approved signing-key fingerprints.
- Keep operating system packages and build tools maintained.
- Review official Tor release notes and security advisories.
- Run the Tor test suite after compilation.
- Maintain backups and a rollback plan before deploying a new binary.

For build testing instructions, see [[Testing and Validation](app://-/Testing-and-Validation)](Testing-and-Validation).

For operational deployment precautions, see [[Upgrading an Existing Relay](app://-/Upgrading-an-Existing-Relay)](Upgrading-an-Existing-Relay).

---

## 6. Reporting Security Vulnerabilities

Security reports help improve the reliability and safety of this community project.

If you discover a potential vulnerability:

1. Check whether the repository supports private vulnerability reporting through GitHub.
2. Prefer private disclosure for issues involving sensitive security details.
3. Include the affected project version, relevant conditions, and steps to reproduce where appropriate.
4. Avoid publicly sharing sensitive exploit details before the issue can be investigated.

For general bugs, documentation improvements, and non-sensitive security suggestions:

[[Open a GitHub Issue](https://github.com/thewanderingodin/tor-raspberry-pi-build/issues)](https://github.com/thewanderingodin/tor-raspberry-pi-build/issues)

### Additional Resources

- [[Official Tor Project](https://www.torproject.org/)](https://www.torproject.org/)
- [[Official Tor Source Distribution](https://dist.torproject.org/)](https://dist.torproject.org/)
- [[GnuPG Documentation](https://gnupg.org/documentation/)](https://gnupg.org/documentation/)
- [[Project Source Code](https://github.com/thewanderingodin/tor-raspberry-pi-build)](https://github.com/thewanderingodin/tor-raspberry-pi-build)

---

**Security principle:** Authenticate the checksum, verify the source, and never bypass a failed verification.

[[Return to Wiki Home](app://-/Home)](Home)