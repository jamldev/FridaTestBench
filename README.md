<div align="center">

# Frida Test Bench

**An Android playground for dynamic instrumentation, reverse engineering and application security testing.**

![Android](https://img.shields.io/badge/Android-12L%2B-3DDC84?logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-2.0.21-7F52FF?logo=kotlin&logoColor=white)
![Frida](https://img.shields.io/badge/Instrumentation-Frida-EF6C00)
![Native](https://img.shields.io/badge/Native-C%2B%2B%20%2F%20JNI-00599C?logo=cplusplus)

[Download APK](app-debug.apk) · [Features](#features) · [Getting started](#getting-started) · [Play Integrity setup](PLAY_INTEGRITY.md)

</div>

## Overview

Frida Test Bench is a purpose-built Android application for practicing and validating runtime instrumentation in a controlled environment. Instead of relying on third-party applications, use predictable, repeatable test cases covering Java/Kotlin APIs, native library loading, networking, cryptography, dynamic code loading, persistent storage and Android security mechanisms.

The Material 3 dashboard displays the results of each diagnostic. Most checks run automatically at launch and can be rerun individually, making it easy to compare baseline behavior with instrumented behavior. URL-loading tests are triggered manually. Distinct Logcat messages help correlate runtime activity with the corresponding benchmark.

## Features

| Test area | What the app exercises |
| --- | --- |
| **Security & system** | Battery percentage, root and emulator indicators, developer settings and ADB status. |
| **Google Play Integrity** | Standard integrity requests and independent BASIC, DEVICE and STRONG device verdict labels. |
| **URL loading & WebView** | `WebView.loadUrl`, `Intent.ACTION_VIEW`, Chrome-compatible Custom Tabs and `WebView.evaluateJavascript` with logged results. |
| **HTTPS networking** | The same GET request through `HttpsURLConnection` and a raw `SSLSocket`; displays HTTP status and parsed JSON URL payloads. |
| **Startup & native loading** | JSON construction, file operations, `System.load` with an absolute path and `System.loadLibrary` by library name. |
| **Dynamic code loading (DCL)** | A bundled local DEX/JAR payload loaded through `DexClassLoader`, followed by class loading and reflective method invocation. |
| **Carrier & locale** | SIM state, operator name/code, MCC, device language, time zone and currency inferred from SIM country. |
| **Encryption utilities** | Base64 encoding/decoding and AES-256-CBC encryption/decryption with visible test plaintext, ciphertext, key and IV. |
| **String decryption** | Five example strings for each of StringFog (XOR), AES-256-GCM and custom XOR. |
| **Local persistence** | Internal file read/write, SharedPreferences and SQLite database operations with displayed round-trip results. |
| **Android component & manifest analysis** | Intentionally exported activity, service, broadcast receiver and content provider; declaration-only permission fixtures and deliberately permissive manifest flags. |

### Android component fixtures

The app exposes four minimal components without caller permissions for controlled IPC and manifest-analysis exercises:

| Component | Purpose |
| --- | --- |
| `ExportedTestActivity` | Displays a fixed test message. |
| `ExportedTestService` | Logs service starts and exposes a basic Binder. |
| `ExportedTestReceiver` | Logs incoming test broadcasts. |
| `ExportedTestProvider` | Queries, reads and writes a single dummy sample file. |

See [TEST_COMPONENTS.md](TEST_COMPONENTS.md) for the complete component contract, provider URI and ADB examples.

## Getting started

### Option 1 — Install the included APK

Requirements: an Android 12L (API 32) or newer device or emulator, and ADB for installation from a computer.

Download [`app-debug.apk`](app-debug.apk), then run:

```bash
adb install -r app-debug.apk
adb shell am start -n com.example.fridatestbench/.MainActivity
```

### Option 2 — Build from source

Requirements: Android Studio or a compatible Gradle environment, JDK 17, Android SDK 36, Android NDK and CMake.

```bash
git clone https://github.com/jamldev/FridaTestBench.git
cd FridaTestBench
./gradlew :app:assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

On Windows, use `gradlew.bat` instead of `./gradlew`.

### Instrumentation workflow

1. Launch the app and record the baseline diagnostic results.
2. Attach Frida using your configured test device or emulator.
3. Select **Run again** on the diagnostic you want to observe, or press a URL-loading button.
4. Compare the displayed results and Logcat output with the baseline.

For an already configured Frida server setup, use the app package as the target:

```bash
frida-ps -Uai
frida -U -f com.example.fridatestbench
```

Frida is an external tool; this repository does not bundle or install Frida server. See the [Frida Android guide](https://frida.re/docs/android/) for environment setup.

## Google Play Integrity

The Play Integrity panel is optional and requires a linked Google Cloud/Play Console project, appropriate Play distribution/testing setup and a configured HTTPS verification backend. The included Node.js service decodes Google integrity tokens and validates request binding and freshness.

An unconfigured or failed check is not treated as a negative integrity verdict. BASIC and STRONG labels also require the corresponding optional response settings in Play Console.

See [PLAY_INTEGRITY.md](PLAY_INTEGRITY.md) for setup, Gradle properties, the backend contract and testing instructions.

## Project structure

```text
FridaTestBench/
├── app/
│   ├── src/main/
│   │   ├── java/com/example/fridatestbench/
│   │   │   ├── checks/       # Device, carrier and integrity diagnostics
│   │   │   ├── components/   # Exported Android component fixtures
│   │   │   ├── crypto/       # Encryption and string decryption
│   │   │   ├── network/      # HTTPS transport examples
│   │   │   ├── startup/      # Startup operations and DCL
│   │   │   ├── storage/      # File, preferences and SQLite fixtures
│   │   │   └── ui/           # Compose theme
│   │   ├── cpp/              # Native C++ libraries and CMake
│   │   └── assets/           # Bundled local code-loading payload
│   ├── dcl-payload-src/       # Source for the local DCL payload
│   ├── src/test/              # JVM unit tests
│   └── src/androidTest/       # Android instrumentation tests
├── integrity-backend/         # Node.js integrity verification service
├── app-debug.apk              # Included debug APK
├── PLAY_INTEGRITY.md
└── TEST_COMPONENTS.md
```

## Running tests

```bash
# JVM unit tests and Android lint
./gradlew :app:testDebugUnitTest :app:lintDebug

# Android instrumentation tests (connected device/emulator required)
./gradlew :app:connectedDebugAndroidTest

# Play Integrity backend tests (Node.js 20+)
cd integrity-backend
npm ci
npm test
```

## Technical details

| | |
| --- | --- |
| Application ID | `com.example.fridatestbench` |
| Minimum Android version | Android 12L / API 32 |
| Compile & target SDK | API 36 |
| App stack | Kotlin, Jetpack Compose, Material 3, C++/NDK, CMake |
| Android build | Gradle, Android Gradle Plugin 8.13.2 |
| Optional backend | Node.js 20+, Google Play Integrity API |

## Security notice

> **This application is intentionally designed for security testing, not production use.**

Fixed cryptographic test material, exported components, debuggable builds, manifest flags and dummy data are deliberate fixtures. Root and emulator checks are heuristic rather than definitive. Keep the app in a controlled test environment, use only non-sensitive test data, and do not treat its diagnostics as production security controls. The app also makes external HTTPS requests as part of its network diagnostics.

Use instrumentation only on applications and devices you own or are authorized to test.
