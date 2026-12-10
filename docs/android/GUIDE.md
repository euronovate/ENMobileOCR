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

### Android

1. Copy the `android/maven/` folder from this zip into your project, for
   example as `third-party/euronovate-maven/`, and declare it as a repository:

```groovy
// settings.gradle
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven { url = uri("third-party/euronovate-maven") }
    }
}
```

2. Add the dependency. Transitive dependencies are resolved from the POM: the
   Euronovate libraries (licensing core `com.euronovate.mobilesdk:core`, `ENLibPdfAar`)
   come from the folder above, all the others from Google Maven and Maven Central.
   Requirements: **Kotlin 2.1** or later, **Hilt 2.57** or later, JDK 17 or later,
   `compileSdk` 36. Jetpack Compose resolves to 1.9.

   `android/sample` in this zip is a complete project that does all the steps of this
   section: open it in Android Studio to see a working setup.

```groovy
// app/build.gradle
dependencies {
    implementation "com.euronovate.mobile:ocr-vision:2.1.0"
}
```

3. Enable Hilt. The SDK is obtained by dependency injection, not through a
   public builder:

```groovy
// app/build.gradle
plugins {
    id 'kotlin-kapt'
    id 'com.google.dagger.hilt.android'
}
dependencies {
    implementation "com.google.dagger:hilt-android:2.57.2"
    kapt "com.google.dagger:hilt-android-compiler:2.57.2"
}
```

```kotlin
@HiltAndroidApp
class YourApplication : Application()

@HiltViewModel
class YourViewModel @Inject constructor(
    val ocrSdk: ENMobileOcrSDK,
    val visionSdk: ENMobileVisionSDK,
) : ViewModel()
```

   You can also use `@AndroidEntryPoint` on an Activity with
   `@Inject lateinit var ocrSdk: ENMobileOcrSDK`.

4. **TLS on Android 13 and older.** Some Euronovate endpoints use a Let's
   Encrypt certificate chain that ends at *ISRG Root X2*. That root is missing
   from the system trust store of older Android versions, so connections fail
   with `CertPathValidatorException`. Bundle the root certificate from this
   zip (`android/tls/isrg_root_x2.pem`) as `res/raw/isrg_root_x2.pem`, then
   trust it **in addition to** the system roots, only for the Euronovate
   domains. TLS validation stays fully active:

```xml
<!-- res/xml/network_security_config.xml -->
<network-security-config>
    <domain-config>
        <domain includeSubdomains="true">euronovate.com</domain>
        <domain includeSubdomains="true">euronovategroup.com</domain>
        <trust-anchors>
            <certificates src="system" />
            <certificates src="@raw/isrg_root_x2" />
        </trust-anchors>
    </domain-config>
</network-security-config>
```

```xml
<!-- AndroidManifest.xml -->
<application android:networkSecurityConfig="@xml/network_security_config" ...>
```

   The SDK manifest declares the permissions it needs (`CAMERA`,
   `RECORD_AUDIO`, `INTERNET`, `VIBRATE`), and they are merged into your app
   automatically. The SDK screens request the runtime permissions themselves.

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


```kotlin
// file placed in res/raw/enauth_license.enlic
val enAuthJwt = context.resources.openRawResource(R.raw.enauth_license)
    .bufferedReader().use { it.readText() }.trim()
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

### Android

```kotlin
viewModelScope.launch {
    val result = ocrSdk.init(
        initializationConfiguration = ENMobileOcrSDK.InitializationConfiguration(
            context = context,
            ocrServiceUrl = "<OCR_SERVICE_URL>",
            authenticationUrl = "<AUTHENTICATION_URL>",
            authenticationTenant = "<TENANT>",
            authenticationUser = "<USER>",
            authenticationPassword = "<PASSWORD>",
            authenticationClientId = "<CLIENT_ID>",
            authenticationGrantType = "password",
            customizedColors = null,
            customizedStrings = null,
            localization = "en",           // "en", "it", "ar"; falls back to English
            logLevel = LogLevel.INFO,
            enAuthServerUrl = null,        // null: offline license (enAuthJwt below)
            enAuthLicenseKey = null,
            enAuthJwt = "<ENAUTH_LICENSE_JWT>",
        )
    )
    when (result) {
        ENMobileOcrSDK.InitializationResult.Ok -> {
            // Non-fatal: the OCR service did not answer the probe or the document list.
            // MRZ and barcode reading still work.
            ocrSdk.initializationWarnings.forEach { Log.w("OCR", it.message) }
        }
        is ENMobileOcrSDK.InitializationResult.Error -> showError(result.message)
    }
}
```

`ENMobileVisionSDK.init()` takes the same kind of `InitializationConfiguration`,
with `visionServiceUrl` instead of `ocrServiceUrl`. `ocrEngineVersion` is
optional and defaults to `OcrEngineVersion.V2`. `removeLogsOlderThanDays` is
optional and defaults to 14.

## 4. OCR usage

To build a document picker, call `getSupportedDocuments()` after a successful
init. It lists the document types (`country`, `type`, `version`,
`isDoubleSide`, thumbnails) that the connected OCR service supports. On
Android it is a plain function; on iOS it is `async`.

### Android (Jetpack Compose)

```kotlin
ocrSdk.Read(
    documentCountry = doc.country,
    documentType = doc.type,
    documentVersion = doc.version.toInt(),
    returnAcquiredImage = true,
    autoCaptureEnabled = true,          // shoots automatically when the document is steady
    photoQualityCheckEnabled = true,    // rejects blurry/dark shots before sending
    autoCaptureMotionThreshold = 9.0,   // higher = triggers more easily (9.0 tuned on tablets held in hand)
    hapticFeedbackEnabled = true,
    onBackPressed = { navController.popBackStack() },
    onResult = { result ->
        when (result) {
            is ENMobileOcrSDK.OcrResult.Ok -> handleJson(result.result)   // + acquiredFrontImage/BackImage
            ENMobileOcrSDK.OcrResult.Cancel -> {}
            else -> handleOcrError(result)
        }
    },
)
```

`ReadMrz(...)` and `ReadBarcode(...)` take the same parameters, without
`documentCountry` / `documentType` / `documentVersion`.

## 5. Liveness / face match

### Android

```kotlin
visionSdk.Liveness(
    acquisitionDurationSeconds = 5,
    threshold = 0.5,
    faceMatchImageAndThreshold = null,   // or Pair(referenceBitmap, 0.7) to also compare faces
    phrases = null,                      // or a list of phrases the user reads aloud
    autoCaptureEnabled = true,           // starts recording when the face is steady in the frame
    onResult = { result ->
        when (result) {
            is ENMobileVisionSDK.LivenessResult.Ok -> handle(result.livenessResult, result.livenessVideoPath)
            ENMobileVisionSDK.LivenessResult.Cancel -> {}
            else -> handleLivenessError(result)
        }
    },
)
```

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

```kotlin
val zip: File? = ocrSdk.createLogsZipFile(context)   // attach to the support request
ocrSdk.cleanLogZip(context)                          // delete the zip afterwards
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
| Android `com.euronovate.mobile:ocr-vision` (OCR + Liveness in one AAR) | 2.1.0 |
| Android `com.euronovate.mobilesdk:core` (Euronovate licensing, shared with ENMobileSDK) | 2.0.1 |

Android and iOS share the version number of each release. On Android, OCR and Liveness ship in the same
artifact; on iOS they are two separate frameworks with the same version. Before upgrading, read the
"Before you upgrade" notes of each version in `CHANGELOG.md`.
