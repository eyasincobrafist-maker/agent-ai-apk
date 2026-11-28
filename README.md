# Agent AI — Native Android (Kotlin + Jetpack Compose)

Complete native Android Studio project implementing **Agent AI** using Kotlin, Jetpack Compose Material 3, Android Keystore (`EncryptedSharedPreferences`), CameraX, `SpeechRecognizer`, `TextToSpeech`, `AccessibilityService`, and a battery-conscious `WakeWordForegroundService` for `"Hey Agent"`.

## Universal Compatibility & Debug APK Build

- **Supported ABIs**: Universal debug APK configured for 32-bit (`armeabi-v7a`, `x86`) and 64-bit (`arm64-v8a`, `x86_64`) Android devices running **Android 7.0 (API 24) to Android 15**.
- **Option A — Android Studio**:
  1. Extract this project and open the folder in **Android Studio Hedgehog (2023.1.1)** or newer.
  2. Ensure **JDK 17** and **Android SDK 34** are installed via SDK Manager.
  3. Wait for Gradle Sync, then click **Build > Build Bundle(s) / APK(s) > Build APK(s)** (outputs `app/build/outputs/apk/debug/app-debug.apk`).
- **Option B — Command Line**:
  ```bash
  gradle assembleDebug
  adb install -r app/build/outputs/apk/debug/app-debug.apk
  ```
- **Option C — GitHub Actions (No Local Android Studio Needed)**:
  Push this folder to a GitHub repository and run the included `.github/workflows/build-debug-apk.yml` workflow to download `AgentAI-app-debug-apk`.

## Provider Configuration Inside the App

1. Open **Settings > API Configuration**.
2. Enter your **Google Gemini API** key and/or **OpenRouter API** key independently (keys are encrypted with Android Keystore `MasterKey` via `EncryptedSharedPreferences` and never written to logs).
3. Tap **Test Connection** to verify live authentication against the official provider endpoints.
4. Open **Settings > AI Models** to browse the dynamically retrieved Gemini catalog (with **Free Models Only** enabled by default) or OpenRouter **free-only** models (`:free` / zero-cost pricing).

## Background Wake Word ("Hey Agent")

1. Grant **Microphone (`RECORD_AUDIO`)** and **Notifications (`POST_NOTIFICATIONS`)** permissions in **Settings > Permissions**.
2. Enable **Wake Word ("Hey Agent")** to launch `WakeWordForegroundService` (`foregroundServiceType="microphone"`).
3. For uninterrupted background standby on OEM devices (Xiaomi, Samsung, OnePlus), set **App Battery Usage** to **Unrestricted** in Android System Settings.
4. When `"Hey Agent"` is detected, Agent AI responds `"Yes, Boss!"`, captures your command, executes the supported Android intent or Accessibility action, and returns immediately to silent standby.
