<div align="center">

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/brand/horizontal-on-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/brand/horizontal-ink.svg">
  <img alt="Solar Observatory" src="assets/brand/horizontal-ink.svg" width="320">
</picture>

<br><br>

<p><strong>Live solar power flow, energy analytics, net-metering bills, and grid alerts on Android.</strong></p>

<p>
  <a href="https://github.com/adnaan-tariq/solar-observatory-android/releases">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/github/v/release/adnaan-tariq/solar-observatory-android?label=release&style=flat&labelColor=0e0f0c&color=9fe870">
      <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/github/v/release/adnaan-tariq/solar-observatory-android?label=release&style=flat&labelColor=e8ebe6&color=0e0f0c">
      <img alt="Latest release" src="https://img.shields.io/github/v/release/adnaan-tariq/solar-observatory-android?label=release&style=flat&labelColor=e8ebe6&color=0e0f0c">
    </picture>
  </a>
  <a href="#install">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Android-7.0%2B-9fe870?style=flat&labelColor=0e0f0c">
      <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/Android-7.0%2B-0e0f0c?style=flat&labelColor=e8ebe6">
      <img alt="Requires Android 7.0 or newer" src="https://img.shields.io/badge/Android-7.0%2B-0e0f0c?style=flat&labelColor=e8ebe6">
    </picture>
  </a>
  <a href="https://github.com/adnaan-tariq/solar-observatory-android/releases">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/github/downloads/adnaan-tariq/solar-observatory-android/total?label=downloads&style=flat&labelColor=0e0f0c&color=9fe870">
      <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/github/downloads/adnaan-tariq/solar-observatory-android/total?label=downloads&style=flat&labelColor=e8ebe6&color=0e0f0c">
      <img alt="Total release downloads" src="https://img.shields.io/github/downloads/adnaan-tariq/solar-observatory-android/total?label=downloads&style=flat&labelColor=e8ebe6&color=0e0f0c">
    </picture>
  </a>
</p>

<p>
  <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22pk.adnantariq.solarobservatory%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2Fadnaan-tariq%2Fsolar-observatory-android%22%2C%22author%22%3A%22adnaan-tariq%22%2C%22name%22%3A%22Solar%20Observatory%22%2C%22additionalSettings%22%3A%22%7B%5C%22includePrereleases%5C%22%3Afalse%2C%5C%22filterReleaseTitlesByRegEx%5C%22%3A%5C%22%5ESolar%20Observatory%20Android%201%5C%5C%5C%5C.0%5C%5C%5C%5C.%5B0-9%5D%2B%24%5C%22%2C%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Esolar-observatory-1%5C%5C%5C%5C.0%5C%5C%5C%5C.%5B0-9%5D%2B-%5B0-9%5D%2B%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22versionDetection%5C%22%3Atrue%2C%5C%22useVersionCodeAsOSVersion%5C%22%3Afalse%2C%5C%22allowedSigningCertHashes%5C%22%3A%5C%228b967039651bb26db0f2dbf260c5cf44d52cb43a6862c68c798260492b7b2f29%5C%22%7D%22%7D">
    <img alt="Get it on Obtainium" src="assets/badges/get-it-on-obtainium.png" width="161">
  </a>
</p>

</div>

---

## Screenshots

<!-- TODO: Replace this notice with the 3 screenshots saved under assets/screenshots/ once provided:
<p align="center">
  <img src="assets/screenshots/01-dashboard.png" alt="Solar Observatory Dashboard showing live solar, home, and grid power flow" width="31%">&nbsp;&nbsp;
  <img src="assets/screenshots/02-power-curve.png" alt="Solar Observatory intraday power curve comparing solar and home demand against a typical day" width="31%">&nbsp;&nbsp;
  <img src="assets/screenshots/03-analytics.png" alt="Solar Observatory Analytics screen showing period totals and produced vs used energy charts" width="31%">
</p>
-->

> **TODO:** App screenshots (Dashboard, Power curve, and Analytics) will be added to `assets/screenshots/` once captured.

## Features

- **Live power flow** — Real-time solar generation, home load, grid import and export, per-string DC readings, and explicit stale-reading indicators when updates pause.
- **Intraday power curve** — Today's solar and home demand curves compared against a seven-day typical-day baseline, alongside seven-day production history.
- **Energy analytics** — Billing-cycle, 7-day, 30-day, yearly, and custom date-range breakdowns with interactive charts, self-consumption splits, yield heatmaps, and estimated avoided CO₂.
- **Net-metering bills and forecasts** — Monthly statement summaries, banked export units, meter-versus-inverter comparisons, and a running estimate for the current billing cycle.
- **Grid demand limits and alerts** — Half-hour export and import demand gauges against approved limits, with separate Android notification channels for grid limits, daily summaries, and collection status.
- **Accessible by design** — TalkBack support with chart adjust actions, stacked large-font layouts, reduced-motion transitions, and 48 dp touch targets.

## Install

Solar Observatory supports **Android 7.0 (API 24) and newer** on `arm64-v8a` and `x86_64` devices (package ID `pk.adnantariq.solarobservatory`).

### With Obtainium (recommended)

Obtainium tracks [GitHub Releases](https://github.com/adnaan-tariq/solar-observatory-android/releases), checks the signing certificate automatically, and installs updates in place without a GitHub token.

1. Install [Obtainium](https://obtainium.imranr.dev/) on your Android device.
2. Tap the **Get it on Obtainium** badge above, or open Obtainium, tap **Add App**, and paste `https://github.com/adnaan-tariq/solar-observatory-android` with **GitHub** selected as the source.
3. Review the pre-filled release filters and certificate hash, then tap **Add** and **Install**.

<details>
<summary>Manual Obtainium configuration</summary>

| Setting | Value |
| --- | --- |
| Source URL | `https://github.com/adnaan-tariq/solar-observatory-android` |
| Filter release titles by regex | `^Solar Observatory Android 1\.0\.[0-9]+$` |
| Filter links by regex | `^solar-observatory-1\.0\.[0-9]+-[0-9]+\.apk$` |
| Reconcile version string with OS | On |
| Use app versionCode as OS version | Off |
| Include prereleases and drafts | Off |
| Expected certificate hash | `8b967039651bb26db0f2dbf260c5cf44d52cb43a6862c68c798260492b7b2f29` |

</details>

### Direct APK from Releases

1. Download the latest `solar-observatory-*.apk` and its matching `.apk.sha256` file from [GitHub Releases](https://github.com/adnaan-tariq/solar-observatory-android/releases).
2. Verify the checksum and signing certificate using the steps below.
3. Open the APK on your phone, allow **Install unknown apps** for the file manager if prompted, install the app, and turn that permission back off afterward.

## Verify your download

Check the downloaded APK against the `.apk.sha256` file published in the same release:

```bash
sha256sum -c solar-observatory-<version>-<code>.apk.sha256
```

On Windows PowerShell, run `Get-FileHash -Algorithm SHA256 -LiteralPath solar-observatory-<version>-<code>.apk` and compare the output with the `.apk.sha256` file.

Every official release is signed with the same upload certificate. Its SHA-256 fingerprint must match:

```text
8b967039651bb26db0f2dbf260c5cf44d52cb43a6862c68c798260492b7b2f29
```

Verify the APK signature with Android SDK `apksigner`:

```bash
apksigner verify --print-certs solar-observatory-<version>-<code>.apk
```

## How releases are made

```mermaid
flowchart LR
  A["Approved merge"] --> B["Owner approval"]
  B --> C["Build and sign on GitHub"]
  C --> D["GitHub Release"]
  D --> E["Obtainium update"]
```

The signing keystore is stored in a protected GitHub environment and is only accessible to the workflow after the repository owner explicitly approves each release run.

## Privacy and access

- **Invited access only:** Sign-in is required (password or emailed one-time code). Registration is restricted, and access is limited to accounts on an owner-managed email allow-list.
- **What the app reads:** Read-only power and energy telemetry, historical daily totals, grid demand figures, monthly utility bill summaries, and the configured billing-cycle reading day for the monitored installation.
- **Permissions and device data:** The app requests only network access, vibration for touch feedback, and optional Android notification permission. Storage and overlay permissions are blocked in the Android manifest, Android cloud backup is disabled, and push notifications store only a random installation ID in Android secure storage (unregistered on sign-out).
- **No ads or trackers:** The Android app includes no advertising SDKs, third-party analytics, or behavioral tracking libraries.
- **No affiliation:** Solar Observatory is an independent personal project and is not affiliated with or endorsed by any inverter manufacturer, monitoring platform, or electricity utility.

## FAQ

**Why isn't Solar Observatory on the Google Play Store?**
It is a private-access companion app built for a monitored solar installation rather than a general-audience consumer release. Distributing signed APKs through GitHub Releases and Obtainium keeps updates automatic and cryptographically verifiable without Play Store distribution overhead.

**Where is the source code?**
The application source code is kept in a private repository. This public repository exists solely to build, sign, and publish verified Android releases.

**Can I connect my own solar system?**
Not currently. The app connects to a single private backend and requires an invited account.

**How do I report a bug or a security vulnerability?**
Open a [bug report](https://github.com/adnaan-tariq/solar-observatory-android/issues/new/choose) for app issues. For security issues, follow [SECURITY.md](SECURITY.md) to report privately through GitHub.

---

<p align="center">© 2026 Adnan Tariq. All rights reserved.</p>
