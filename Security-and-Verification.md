# Security and Verification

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

A checksum file without a matching approved `