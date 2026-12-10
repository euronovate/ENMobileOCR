> Online copy of `GUIDE.md` from the ENMobileOCR 2.1.0 release zips. Paths such as `sample/` refer to the unzipped package: [download it](https://github.com/euronovate/ENMobileOCR/releases/latest).

# EN Mobile OCR/Vision SDK — integration guide

Android and iOS work the same way. Initialize each SDK once, check the
result, then present the ready-made camera screens and read their result
callbacks. Every value shown as `<...>` is issued by Euronovate (see section 2). Never
commit real values to your repository.

Before you start, and whenever something does not work, run
`tools/enmobile-doctor.sh` (section 7): it checks your tools, network access,
the backend credentials, the license and your project setup, and tells you
what to fix.

---

## 1. Installation

### iOS

The zip contains two local Swift packages, already compiled (XCFrameworks with library evolution, Xcode 26 or later,
iOS 15 or later):

| Package | Products | Contents |
|---|---|---|
| `ios/ENMobileOCR` | `ENMobileOCRSDK`, `ENMobileVisionSDK` | OCR, Vision, `ENMobileUtils`, Factory, Alamofire |
| `ios/ENMobileSDK` | `ENMobileSDK` | Euronovate licensing core (ENMobileSDK 2.0.1) and the libraries it uses |

No CocoaPods and no private repositories. `ios/sample` is a complete project that does the steps of this section.

1. Copy the two folders `ios/ENMobileOCR` and `ios/ENMobileSDK` into your project, **side by side** (for example
   `Packages/ENMobileOCR` and `Packages/ENMobileSDK`): `ENMobileOCR` finds the licensing core in `../ENMobileSDK`.
2. In Xcode: *File > Add Package Dependencies… > Add Local…*, select `ENMobileOCR`. Add the products
   `ENMobileOCRSDK` and/or `ENMobileVisionSDK` to your app target.
3. Add `NSCameraUsageDescription` and `NSMicrophoneUsageDescription` to your `Info.plist`, because liveness records
   video.

**With ENMobileSDK (signature) in the same app**: keep a single `ENMobileSDK` folder next to `ENMobileOCR`, the one of
the ENMobileSDK release (2.0.1 or later), which contains everything the OCR needs. The binaries are the same.

**Do not add** Factory, Alamofire, ZIPFoundation, SwiftJWT or Reachability again from their public Swift packages or
from CocoaPods: the Euronovate frameworks link the copies in the two packages, and a second copy makes the app crash at
startup or the build fail with duplicate symbols. If your app already uses one of these libraries, use the one in the
packages (same module name).

**`Configuration` in both modules.** `ENMobileOCRSDK` and `ENMobileVisionSDK` both declare a `Configuration` type. In a
file that imports both modules the name is ambiguous, and `ENMobileOCRSDK.Configuration` does not help (the module also
has a class with its own name): create each configuration in a file that imports only that module, as `ios/sample`
does (`OCRSetup.swift`, `VisionSetup.swift`).

---

## 2. Backend credentials

Euronovate sends you a backend account together with the service URLs. Both
SDKs use the **same account**: pass the same values to the OCR and Vision
configurations. Each SDK logs in on its own at init.

### Where each value goes

| Value from Euronovate | Android field | iOS field | Notes |
|---|---|---|---|
| Authentication URL | `authenticationUrl` | `authenticationUrl` | Base URL of the token endpoint, **without** the tenant, e.g. `https://<auth-host>/api/token` |
| Tenant | `authenticationTenant` | `authenticationTenant` | Appended by the SDK: the request goes to `<authenticationUrl>/<tenant>` |
| Client id | `authenticationClientId` | `authenticationClientId` | |
| User | `authenticationUser` | `authenticationUser` | |
| Password | `authenticationPassword` | `authenticationPassword` | |
| — | `authenticationGrantType` | `authenticationGrantType` | Always `"password"` |
| OCR service URL | `ocrServiceUrl` (OCR SDK) | `ocrServiceUrl` (OCR `Configuration`) | Base URL as delivered, without the `/v2` path: the SDK appends it |
| Vision service URL | `visionServiceUrl` (Vision SDK) | `visionServiceUrl` (Vision `Configuration`) | |
| ENAuth license (`.enlic` file content) | `enAuthJwt` | `enAuthJwt` | String field, not a file: its value is the **text** of the `.enlic` file sent separately (see below); `enAuthServerUrl` / `enAuthLicenseKey` stay `null` / `nil` |

The SDK gets an access token at init and renews it on its own before it
expires, using the refresh token or a new login. Your app never handles the
token.

### The license file (`enAuthJwt`)

`enAuthJwt` is the name of the configuration field, not of a file. Euronovate
sends one `.enlic` file per platform (for example `<Customer>_SDK-Mobile-Android.enlic` and `<Customer>_SDK-Mobile-iOS.enlic`).
The file contains a JWT as plain text; pass that text to `enAuthJwt`. For
example:

```swift
let url = Bundle.main.url(forResource: "<Customer>_SDK-Mobile-iOS", withExtension: "enlic")!
let enAuthJwt = try String(contentsOf: url, encoding: .utf8)
    .trimmingCharacters(in: .whitespacesAndNewlines)
```


Use the `.enlic` file issued for the platform you are building.

### Check the account before integrating

To tell a credentials problem from an integration problem, call the token
endpoint directly (same request the SDK makes):

```bash
curl -X POST "<AUTHENTICATION_URL>/<TENANT>" \
  --data-urlencode "username=<USER>" \
  --data-urlencode "password=<PASSWORD>" \
  --data-urlencode "client_id=<CLIENT_ID>" \
  --data-urlencode "grant_type=password"
```

- HTTP 200 with an `access_token`: the account is fine, the same values will
  work in the SDK.
- HTTP 401 `{"error":"invalid_grant","error_description":"Invalid user credentials"}`:
  wrong user or password, **or wrong tenant** (a wrong tenant looks exactly like
  a wrong password).
- HTTP 404: the tenant is missing from the URL, or `authenticationUrl` is wrong.

### Keeping the credentials safe

The SDK needs the user and password on the device, so they end up inside your
app and can be extracted from it. The account Euronovate gives you only has the
permissions needed for OCR and Vision, but still:

- Do not hard-code them in source code or commit them to your repository. Load
  them from your build configuration or from your backend, and keep them in
  secure storage on the device (Android `EncryptedSharedPreferences` / Keystore,
  iOS Keychain).
- Use different accounts for test and production if Euronovate provides them,
  and ask Euronovate to rotate the password if you think it has leaked.
- The SDKs never write the password or the tokens to their log files.

---

## 3. Initialization

Call `init` / `setup` once per app session, before showing any SDK screen.
Each call runs the same three steps: (1) offline check of the ENAuth license,
(2) authentication against the backend, (3) probe of the service. The
backend token is renewed automatically before it expires, so there is no need
to initialize again during a long session.

### iOS

```swift
import ENMobileOCRSDK

// In a file that imports only ENMobileOCRSDK (see section 1: both modules declare `Configuration`).
let ocrConfiguration = Configuration(
    ocrServiceUrl: "<OCR_SERVICE_URL>",
    authenticationUrl: "<AUTHENTICATION_URL>",
    authenticationTenant: "<TENANT>",
    authenticationUser: "<USER>",
    authenticationPassword: "<PASSWORD>",
    localization: "en",
    logLevel: .info,
    removeLogsOlderThanDays: 14,
    enAuthJwt: "<ENAUTH_LICENSE_JWT>",
    authenticationClientId: "<CLIENT_ID>",
    authenticationGrantType: "password"
)

switch await ENMobileOCRSDK.shared.setup(usingConfiguration: ocrConfiguration) {
case .ok:
    ENMobileOCRSDK.shared.initializationWarnings.forEach { print($0.message) }
case .error(let message):
    showError(message)
@unknown default:
    break
}
```

`ENMobileVisionSDK.shared.setup(usingConfiguration:)` takes
`Configuration(visionServiceUrl: ...)`, with the same other fields. Both
SDKs also offer a completion-handler variant,
`setup(usingConfiguration:completion:)`.

---

## 4. OCR usage

To build a document picker, call `getSupportedDocuments()` after a successful
init. It lists the document types (`country`, `type`, `version`,
`isDoubleSide`, thumbnails) that the connected OCR service supports. On
Android it is a plain function; on iOS it is `async`.

### iOS (SwiftUI)

```swift
.fullScreenCover(isPresented: $showDocument) {
    ReadDocumentView(documentCountry: doc.country,
                     documentType: doc.type,
                     documentVersion: doc.version,
                     isReadDocumentPresented: $showDocument,
                     returnAcquiredImage: true,
                     autoCaptureEnabled: true,
                     photoQualityCheckEnabled: true,
                     autoCaptureMotionThreshold: 6.8,
                     hapticFeedbackEnabled: true,
                     onBackPressed: { showDocument = false },
                     onResult: { result in
                         if case .ok(let json, let front, let back, _) = result { handle(json, front, back) }
                     })
}
```

`ReadMrzView(isReadMrzPresented:...)` and
`ReadBarcodeView(isReadBarcodePresented:...)` take the same parameters,
without the document fields.

---

## 5. Liveness / face match

### iOS

```swift
LivenessView(isLivenessPresented: $showLiveness,
             acquisitionDurationSeconds: 5,
             threshold: 0.5,
             faceMatchImageAndThreshold: nil,     // or (referenceImage, 0.7)
             phrases: nil,
             autoCaptureEnabled: true,
             onResult: { result in
                 if case .ok(let json, let videoPath) = result { handle(json, videoPath) }
             })
```

When auto-capture is enabled, a manual record button still appears if no face
is detected, so the user is never stuck.

---

## 6. Error handling

### Initialization

| Android | iOS | Meaning |
|---|---|---|
| `InitializationResult.Ok` | `.ok` | Ready. Check `initializationWarnings` (OCR SDK only) for non-fatal service problems. |
| `InitializationResult.Error(message)` | `.error(message)` | Init failed. Every SDK screen will then return `SdkNotInitialized`. |

Messages you may see in `Error`:

- `ENAuth license expired on <yyyy-MM-dd> (product <PRODUCT_CODE>): contact Euronovate to renew it`:
  the offline license JWT has expired. The SDK checks this offline, before any
  network call, and fails immediately. Ask Euronovate for a new JWT and pass
  it in `enAuthJwt`.
- `ENAuth verification KO: ...`: the license JWT is invalid in another way
  (wrong or altered token, not issued for this product).
- Authentication errors (for example HTTP 401 `invalid_grant`): wrong user,
  password, tenant or client id. Check the account with the `curl` command in
  section 2.
- Network errors: the authentication or service URL cannot be reached.

`initializationWarnings` (OCR only) can contain
`OcrServiceUnreachable` / `.ocrServiceUnreachable` (the OCR service did not
answer the version probe within 15 s) and `SupportedDocumentsUnavailable` /
`.supportedDocumentsUnavailable` (the document list could not be downloaded,
so generic document OCR is unavailable). MRZ and barcode keep working in both
cases.

### OCR results (`OcrResult` / `OCRResult`)

`Ok` (JSON result, optional front/back images, request metrics), `Cancel` (the
user backed out), `SdkNotInitialized`, `DocumentNotSupported`,
`CannotGetSupportedDocuments`, `IssueWithImages` (capture or quality problem),
`Error(error)` (network, HTTP or parsing failure).

### Liveness results (`LivenessResult`)

`Ok` (JSON result, path of the recorded video), `Cancel`,
`SdkNotInitialized`, `Error(error)`.

Each liveness session delivers **exactly one** result. Since 2.0.0 the SDK no
longer sends a `Cancel` after a successful result (iOS) and no longer sends a
result after the user went back while the video was being checked (Android).
If your app reacts to `Cancel` (closing a flow, showing "cancelled",
analytics), you can rely on it meaning that the user really cancelled.

### Language and layout direction

The `localization` you pass at initialization chooses the language of the SDK
screens (`en`, `it`, `ar`) and also their layout direction: right-to-left for
`ar`, left-to-right otherwise, regardless of the direction of your app. It is
applied again at every initialization, so you can switch language at runtime
by initializing again. On iOS, without a `localization` the SDK follows the
device language and direction.

---

## 7. Logging & diagnostics

Both SDKs write log files locally. Files older than `removeLogsOlderThanDays`
are deleted at init. To collect the logs for a support request:


```swift
let zipURL = try await ENMobileOCRSDK.shared.createLogsZipFile()
try await ENMobileOCRSDK.shared.cleanLogZip()
```

The same functions exist on `ENMobileVisionSDK`.

### Environment check (`tools/enmobile-doctor.sh`)

The script checks your development machine and your project without
changing anything. It runs on macOS (Android and iOS) and Linux (Android
only), and needs `bash` and `curl`; with `python3` and `openssl` it also
decodes the license and checks the TLS chains.

| Area | What it checks |
|---|---|
| Tools | Xcode, iOS SDK and simulator; JDK 17, Android SDK with platform 36, connected Android devices |
| Network | The repositories the Android dependencies come from: Google Maven, Maven Central (iOS needs none). Useful behind a corporate proxy or firewall |
| Backend | Token endpoint and login, OCR service and supported documents list, Vision service, TLS chain (old Android devices), clock offset |
| License | Expiry of the license products used by the SDKs, damaged or modified `.enlic` file |
| Your projects | iOS: the two local Swift packages side by side, linked products, no second copy of their libraries, camera and microphone usage descriptions. Android: dependency, local Maven repository, Hilt, `compileSdk`, `network_security_config` |

```bash
cd tools
cp enmobile-doctor.conf.example enmobile-doctor.conf   # fill in your values
./enmobile-doctor.sh --config enmobile-doctor.conf --ask-password
./enmobile-doctor.sh --help                           # all options
```

Every line is `[ OK ]`, `[WARN]`, `[FAIL]` or `[SKIP]`. Fix the `[FAIL]`
items first: each one breaks the build or the SDK at runtime. The exit code
is 1 when there is at least one failure, so the script can also run in CI.

The password is never read from the configuration file: pass it with
`--ask-password` or the `ENM_AUTH_PASSWORD` environment variable. With
`--report doctor-report.txt` the script also writes its results to a file
without passwords, tokens or license content: attach it, together with the
SDK log zip, to a support request.

---

## 8. Versioning

| Package | Version |
|---|---|
| iOS `ENMobileOCRSDK` | 2.1.0 |
| iOS `ENMobileVisionSDK` | 2.1.0 |
| iOS `ENMobileUtils` (support library, required by both) | 2.0.1 |
| iOS `ENMobileSDK` (Euronovate licensing, shared with ENMobileSDK) | 2.0.1 |

Android and iOS share the version number of each release. On Android, OCR and Liveness ship in the same
artifact; on iOS they are two separate frameworks with the same version. Before upgrading, read the
"Before you upgrade" notes of each version in `CHANGELOG.md`.
