<p align="center">
  <img src="assets/logo-128.png" width="128" alt="ENMobileOCR logo">
</p>

<h1 align="center">ENMobileOCR</h1>

<p align="center">
  Native Android and iOS SDKs to read identity documents, MRZ and barcodes, and to verify liveness and face match.<br>
  <a href="https://github.com/euronovate/ENMobileOCR/releases/latest"><b>Download the latest release</b></a> ·
  <a href="https://github.com/euronovate/ENMobileOCR/wiki">Documentation</a> ·
  <a href="docs/README.md">Integration guides</a> ·
  <a href="https://github.com/euronovate/ENMobileOCR/wiki/Video-Tutorials">Video tutorials</a> ·
  <a href="CHANGELOG.md">Changelog</a>
</p>

---

## What it does

Two SDKs with ready-made camera screens, for onboarding and identity verification (KYC) flows:

**OCR SDK**
- **Identity documents**: ID cards, passports, driving licences and more — front and back, with automatic capture
  when the document is steady and in focus, and a quality check before sending.
- **MRZ** reading (passports, ID cards).
- **Barcodes** (PDF417 and others on identity documents).
- Structured JSON result with the document fields and optionally the captured images.

**Vision SDK**
- **Liveness**: short video with face detection, optionally with phrases to read aloud.
- **Face match** against a reference photo (for example the one on the document).

| | Android | iOS |
|---|---|---|
| UI | Jetpack Compose | SwiftUI |
| Minimum OS | Android <MIN_SDK> | iOS 15.0 |
| Languages | English, Italian, Arabic (right-to-left) | English, Italian, Arabic (right-to-left) |
| Integration | Local Maven repository in the zip | Local Swift package / XCFrameworks in the zip |

Recognition runs on the Euronovate OCR and Vision services: you receive service URLs and an account together with
your license.

## No private repositories

Each release is a **complete zip** with both SDKs, every Euronovate library they need, sample apps, documentation and
a diagnostic tool. Unzip it, point your project at the folder and build: no private repositories, no accounts. The
open-source libraries the SDKs use are downloaded as usual by Gradle and by Xcode (Swift packages).

## Get started

1. Download the zip for your platform (`ENMobileOCR-<version>-android.zip` or `ENMobileOCR-<version>-ios.zip`) from the
   [latest release](https://github.com/euronovate/ENMobileOCR/releases/latest) and check `SHA256SUMS.txt`.
2. **Request a license and a service account** (see below).
3. Run `tools/enmobile-doctor.sh`: it checks your tools, network, account and license.
4. Follow the [Android quick start](https://github.com/euronovate/ENMobileOCR/wiki/Android-Quick-Start) or the
   [iOS quick start](https://github.com/euronovate/ENMobileOCR/wiki/iOS-Quick-Start), or open the sample app in the
   zip. Full integration guides: [Android](docs/android/GUIDE.md) · [iOS](docs/ios/GUIDE.md).

### Build your first app with AI

Using an AI coding assistant? Paste the `AI_PROMPT.md` of the zip into it, together with the path of the unzipped
package, and it will create a basic Android or iOS app that reads an MRZ and runs a liveness check. See the wiki page
[Build an App with AI](https://github.com/euronovate/ENMobileOCR/wiki/Build-an-App-with-AI).

## Video tutorials

Short videos with captions, from the release zip to an MRZ read and a liveness check: [Android quick start](https://youtu.be/7L7xTZ22gxo) · [iOS quick start](https://youtu.be/czST60fg0MY). All videos are listed in the wiki page [Video Tutorials](https://github.com/euronovate/ENMobileOCR/wiki/Video-Tutorials).

## License

Commercial software. Downloading is free; **using it requires a license and a service account** issued by Euronovate.
The terms of use are set out in your commercial agreement with Euronovate.
© Euronovate SA. All rights reserved.

## Contacts

| | |
|---|---|
| **Request a license and service account / technical support** | [support@euronovate.com](mailto:support@euronovate.com?subject=ENMobileOCR%20license%20request) — company, app name, package name / bundle id, platforms, OCR and/or Vision, expected volume |
| **Sales and pricing** | [info@euronovate.com](mailto:info@euronovate.com?subject=ENMobileOCR) |
| **Security issues** | [SECURITY.md](SECURITY.md) |
| **Website** | [www.euronovate.com](https://www.euronovate.com) |

Questions and bugs: [GitHub issues](https://github.com/euronovate/ENMobileOCR/issues) (never attach licenses,
passwords or images of real documents).

## Versions

| Line | Status | Where |
|---|---|---|
| **2.x** | Current | [Releases](https://github.com/euronovate/ENMobileOCR/releases) |
| 1.x (Android 1.0.16, iOS 1.0.4) | Maintenance only | [Legacy 1.x](https://github.com/euronovate/ENMobileOCR/wiki/Legacy-1.x) |

© 2026 Euronovate SA. All rights reserved.
