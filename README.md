# Solar Observatory Android

Solar Observatory is a personal solar monitoring app. This repository builds and publishes the Android app from a private source repository.

## Install and update

In Obtainium, choose **Add App**, enter `https://github.com/adnaan-tariq/solar-observatory-android`, and keep GitHub as the source. Choose the latest signed APK. Public releases work without a GitHub token. [Download from Releases](https://github.com/adnaan-tariq/solar-observatory-android/releases)

## Verify a download

Download the APK and its `.apk.sha256` file from the same release. In the download folder, verify the checksum and signature, substituting your APK filename.

```bash
sha256sum -c solar-observatory-1.0.7-7.apk.sha256
apksigner verify --print-certs solar-observatory-1.0.7-7.apk
```

On Windows, use `Get-FileHash -Algorithm SHA256 -LiteralPath <APK-filename>` and compare the hash with the checksum file. The signer certificate SHA-256 must match this fingerprint.

`8b967039651bb26db0f2dbf260c5cf44d52cb43a6862c68c798260492b7b2f29`
