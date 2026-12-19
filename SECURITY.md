# Security Policy

## Supported versions

Only the latest signed release published in [GitHub Releases](https://github.com/adnaan-tariq/solar-observatory-android/releases) is supported.

## Reporting a vulnerability

Do not open a public GitHub issue for security vulnerabilities.

Instead, report vulnerabilities privately through GitHub's private vulnerability reporting:

1. Open the [Security tab](https://github.com/adnaan-tariq/solar-observatory-android/security) of this repository.
2. Select **Report a vulnerability** (or go directly to [New security advisory](https://github.com/adnaan-tariq/solar-observatory-android/security/advisories/new)).
3. Include the app version, Android version, clear steps to reproduce, and the potential impact.

Reports are reviewed privately by the repository owner. Please wait for confirmation and a coordinated fix before disclosing details publicly.

## Release verification

Every official APK is signed with the same upload certificate. Before installing or investigating a suspected tampered build, compare the APK checksum against its published `.apk.sha256` file and verify the signing certificate SHA-256 fingerprint listed in [README.md](README.md#verify-your-download).
