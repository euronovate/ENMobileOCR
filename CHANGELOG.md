# Changelog

Changes to the ENMobileOCR SDKs (Android `com.euronovate.mobile:ocr-vision`, iOS
`ENMobileOCRSDK` / `ENMobileVisionSDK` / `ENMobileUtils`) that matter to integrators. Sample app
changes are listed only when they show how to use the SDK.

One section per release, newest first, with the platform in brackets. Read the "Before you upgrade" notes of every
version between yours and the new one.

## 2.1.0 — 2026-12-10 (Android and iOS)

### Before you upgrade
- [Android and iOS] The SDKs now use the Euronovate licensing core of **ENMobileSDK 2.0.1** (Android
  `com.euronovate.mobilesdk:core:2.0.1`, which depends on `com.euronovate.libpdf:ENLibPdfAar:2.4.17`; iOS
  `ENMobileSDK` / `ENUtils` 2.0.1) instead of 1.3.x. The core
  is included in the release package: the Euronovate Artifactory and the `euronovate-pods` spec repository are
  no longer needed. An app can now use ENMobileOCR and ENMobileSDK (signature) together.
- [Android] The SDK is compiled with **Kotlin 2.2**: your app needs Kotlin 2.1 or later, and Hilt 2.57 or later
  (older Hilt versions cannot read the SDK metadata). OkHttp moves to 5.x and jjwt to 0.13 (declared in the POM).
  Jetpack Compose resolves to **1.9** (required by the licensing core): `KeyboardOptions(autoCorrect = …)` becomes
  `autoCorrectEnabled` and `rememberRipple` becomes `ripple` if your app uses them.

- [iOS] **Swift Package Manager instead of CocoaPods.** The release zip contains two local Swift packages: `ENMobileOCR`
  (products `ENMobileOCRSDK`, `ENMobileVisionSDK`) and `ENMobileSDK` (licensing core). Copy them side by side and add
  `ENMobileOCR` as a local package; remove the Euronovate pods, the `euronovate-pods` source and the `post_install` hook
  from your `Podfile`, and do not add Factory, Alamofire, ZIPFoundation, SwiftJWT or Reachability again (the packages
  contain them). See `GUIDE.md`, section 1.
- [iOS] The licensing core validates TLS certificates by default (`ENNetworkConfig(skipSSL:)` now defaults to `false`,
  as on Android). This matters only if your app also uses ENMobileSDK networking (online license activation,
  SoftServer) with a test server that has a self-signed certificate: pass `skipSSL: true` there.
- [iOS] `ENMobileOCRSDK` and `ENMobileVisionSDK` both declare `Configuration`: create each configuration in a file that
  imports only that module.

### Changed
- [Android] If your app has already initialized ENMobileSDK (signature) when you call `init`, the OCR and Vision
  SDKs no longer reset it: they verify their license offline (signature, expiry and product of the `enAuthJwt`
  license) and leave the signature SDK untouched. In this case `enAuthJwt` is required. When ENMobileSDK is not
  initialized, the license check works as before and releases the licensing core afterwards.
- [Android and iOS] `init` now fails with "license does not include product …" when the license does not
  contain the OCR or Vision product of the platform (`EN_MAP_AND_ENMOBOCRSDK` / `EN_MAP_AND_ENMOBVISSDK`,
  `EN_MAP_IOS_ENMOBOCRSDK` / `EN_MAP_IOS_ENMOBVISSDK`). Before, any valid Euronovate license was accepted.
- [iOS] With an online license (no `enAuthJwt`) the OCR and Vision SDKs store their activation in their own
  keychain entries, so they no longer overwrite the license saved by ENMobileSDK (signature) in the same app.
  Requires ENMobileSDK 2.0.1.

### Fixed

- [Android] Inside a parent that forces a minimum size on its content (for example a Material3 `Surface`), the OCR
  and liveness screens drew their top bar over the whole screen: the camera preview was about 50% darker and the bar
  text sat at the bottom, under the shutter button. The SDK screens now lay out the same way in any host.
- [Android] Auto-capture rarely fired on tablets held in hand: the default `autoCaptureMotionThreshold` is now 9.0
  (was 4.0). If you pass your own value, 9.0 is the recommended starting point on Android (6.8 on iOS); the sample
  apps have a slider to tune it on your devices.
- [iOS] Liveness failed with "API Network error" (HTTP 404) when `visionServiceUrl` ended with `/`: the SDK built
  `.../v1//liveness/check`. Base URL and path are now joined with a single `/`, as on Android (`ENMobileUtils` 2.0.1).


## 2.0.0 — 2026-11-19 (Android and iOS)

Version 2.0.0 restarts the numbering from the new repository and aligns the platforms: Android
(previously 1.0.16), iOS `ENMobileOCRSDK` / `ENMobileVisionSDK` (previously 1.0.4) and
`ENMobileUtils` (previously 1.0.2, a name already used by a different published build) all become
2.0.0. **No source changes are required** to upgrade: the public API is unchanged. Some behaviours
change and are listed below; check them if your app reacts to liveness cancellations or uses
Arabic.

### Fixed
- [Android] Liveness delivers exactly one result per session. Pressing back while the recorded
  video was being checked delivered `Cancel` and then, when the service answered, also `Ok` or
  `Error`. Back now stops the check and any later result is discarded.
- [Android] The SDK screens follow the language configured in the SDK for the layout direction:
  right-to-left for Arabic, left-to-right otherwise. They used to inherit the host app direction,
  so Arabic text could appear in a left-to-right layout, or English screens mirrored inside a
  right-to-left app.
- [Android] English error texts: "Something wen wrong please retry" and "Countdown expired please
  retry" corrected, aligned with iOS.
- [Android] The published POM of `ocr-vision` now declares all transitive dependencies (with the
  Compose and OkHttp BOMs). It used to be empty, so apps consuming the AAR from a Maven repository
  had to declare every dependency by hand, and mismatched Compose versions could crash at runtime
  with `NoSuchMethodError`.
- [iOS] `setup` no longer waits for a hanging network request after the 15-second limit of the
  non-blocking init probes (OCR service version, supported documents list). With an unreachable
  OCR service, `setup` returned after about 110 seconds instead of 30; it now returns on time with
  the warning in `initializationWarnings`.
- [iOS] Liveness delivers exactly one result per session. After a successful liveness the SDK also
  sent `.cancel` when the screen closed, and the back button sent `.cancel` twice. Integrators that
  react to `.cancel` (closing a flow, showing "cancelled", analytics) no longer see a spurious one.
- [iOS] Liveness recording lasts the requested duration: it used to record about one second longer
  and leave "0" on screen for a full second.
- [iOS] Right-to-left layout follows the language configured in the SDK and is recomputed at every
  `setup`. Switching from Arabic to another language no longer leaves the SDK screens mirrored
  until the app restarts, and a device set to Arabic no longer mirrors the SDK when it is configured
  in English or Italian. With no language configured, the system direction is used.
- [iOS] Liveness with phrases shows the phrases again after the app returns from the background.
- [iOS] Initialization errors that are not network, authentication, license or recognition errors
  now include the original error type and description instead of a generic "unknown error".
- [iOS] OCR English strings: "Cancel" was shown as "Annulla".
- [iOS] Log messages that were still in Italian are now in English.

## iOS 1.0.4 — 2026-11-05

### Fixed
- [iOS] Crash (stack overflow) when the OCR service answered HTTP 400, for example with an
  `ocrServiceUrl` ending in `/v2/`: describing the error recursed forever.
- [iOS] Builds with Xcode 27 (deployment target 15.0 for the third-party pods, see the Podfile hook
  in the integration guide).

Earlier releases (Android 1.0.x, iOS 1.0.x) are not listed here.
