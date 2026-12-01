<img src="[AGOS/Sagap_banner.webp](https://github.com/Yrish-1/SAGAP/blob/master/SAGAP_logo.jpg)" width="500" alt="SAGAP logo">

# 📡 SAGAP — Smart Academic & Campus Study Spot Wi-Fi Guidance System
**BatStateU Alangilan Campus**

![Android](https://img.shields.io/badge/Platform-Android-green.svg)
![Kotlin](https://img.shields.io/badge/Language-Kotlin_100%25-blue.svg)
![Compose](https://img.shields.io/badge/UI-Jetpack_Compose_Material3-brightgreen.svg)
![MinSDK](https://img.shields.io/badge/MinSDK-API_26_(Android_8.0)-orange.svg)
![License](https://img.shields.io/badge/License-Academic-lightgrey.svg)

---

## 📌 About SAGAP

**SAGAP** (*Smart Academic & Campus Study Spot Wi-Fi Guidance System*) is a native Android application designed specifically for **BatStateU Alangilan Campus** students. It provides a real-time Wi-Fi performance guide, speed testing tool, interactive campus building blueprint explorer, and connectivity reporting system.

With SAGAP, students can discover optimal campus study locations, test live network speeds, inspect floor blueprints with interactive zoom controls, and report dead-zones directly to campus administrators.

---

## ✨ Key Features

- ⚡ **Live Wi-Fi Speed Test Engine:** Measures download bandwidth via Cloudflare CDN endpoints, multi-sample round-trip ping latency, and RSSI signal strength over active Wi-Fi.
- 📶 **Real-Time SSID & Connection Detection:** Automatically detects and displays connected Wi-Fi names (*e.g. `PLDTHOMEFIBR`, `BatStateU_Student`*), frequency band (*5 GHz / 2.4 GHz*), and link speeds.
- 🏢 **Interactive Campus Floor Blueprints:** Renders floor plans for **Albert Einstein Building** (2 floors), **CICS Building** (5 floors), and **Sparta Gymnasium** (1 floor).
- 🔍 **Pinch-to-Zoom & Pan Controls:** Built-in zoom toolbar (`+`, `-`, `Reset`) and gesture controls so students can zoom into floor plans to read room labels clearly.
- 🎯 **Room Selection Chips:** Tap room chips (*e.g. Room 101, Lab 1, Cafeteria, Library*) to view specific Wi-Fi metrics for each area.
- 📊 **24-Hour Test History & Local Storage:** Automatically logs completed speed tests into `ResultStore` via `SharedPreferences`.
- ✉️ **Campus Problem & Dead-Zone Reporting:** Generates pre-filled report emails with attached Wi-Fi metrics sent via Android intent (`mailto:`).

---

## 🏗️ System Architecture & Tech Stack

SAGAP is built following **Clean MVVM Architecture**, **Jetpack Compose UI**, and **Unidirectional Data Flow**.

| Layer | Component | Description |
| :--- | :--- | :--- |
| **Language** | **Kotlin 100%** | Native Android codebase (`compileSdk = 37`, `minSdk = 26`) |
| **UI Framework** | **Jetpack Compose** | Declarative Material 3 design system |
| **State Management** | **`AndroidViewModel` + `StateFlow`** | Reactive UI state management (`SagapState`, `TestUiState`, `WifiInfoUiState`) |
| **Asynchronous Tasks** | **Kotlin Coroutines** | Non-blocking background speed and latency testing (`Dispatchers.IO`) |
| **Navigation** | **Navigation Compose** | Typed screen route definitions and backstack management |
| **Local Storage** | **`SharedPreferences` + JSON** | `ResultStore` and `ReportStore` offline persistence |
| **Speed Test Server** | **Cloudflare CDN** | Payload streaming (`https://speed.cloudflare.com/__down?bytes=5000000`) |

---

## 📂 Project Directory Structure

```text
SAGAP/
├── app/
│   └── src/main/
│       ├── java/com/example/sagap/
│       │   ├── data/
│       │   │   ├── model/         # Spot, Floor, Area, TestResult models
│       │   │   ├── repository/    # SpotRepository (averages & grades)
│       │   │   └── sample/        # FloorData & SampleData definitions
│       │   ├── domain/            # RatingEngine & Suitability calculators
│       │   ├── navigation/        # Routes & Navigation graphs
│       │   ├── ui/
│       │   │   ├── components/    # Reusable Compose UI components (Cards, Header, Chips)
│       │   │   ├── screens/       # Screen composables (Test, Map, FloorMap, History, Report)
│       │   │   └── SagapViewModel.kt # Main ViewModel & StateFlow manager
│       │   ├── NetworkTools.kt    # Wi-Fi SSID reader & socket tools
│       │   ├── ResultStore.kt     # SharedPreferences test result storage
│       │   ├── ReportStore.kt     # SharedPreferences report storage
│       │   ├── ReportEmail.kt     # Email intent generator
│       │   ├── WifiTester.kt      # Coroutine speed test engine
│       │   ├── SagapApp.kt        # Main Scaffold & Bottom Navigation
│       │   └── MainActivity.kt    # Android Activity & Runtime Permissions
│       └── res/
│           ├── drawable/          # Floor blueprint PNGs & logos
│           └── values/            # Colors, strings, themes
```

---

## 🚀 Getting Started & Installation

### System Requirements
- **Android Studio:** Ladybug (2024.2.1) or newer
- **JDK Version:** JDK 17
- **Target Device:** Android device or emulator running **Android 8.0 (API Level 26)** or higher
- **Network:** Connected to Wi-Fi with active Internet connection for speed testing

### How to Clone & Run

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/Yrish-1/SAGAP.git
   cd SAGAP
   ```

2. **Open in Android Studio:**
   - Launch Android Studio.
   - Select **Open an existing project** and choose the `SAGAP` root folder.
   - Wait for Gradle sync to complete.

3. **Build & Install:**
   ```bash
   # Build debug APK
   ./gradlew assembleDebug

   # Install onto connected device/emulator
   ./gradlew installDebug
   ```

4. **Run on Device/Emulator:**
   - Select `app` run configuration in Android Studio.
   - Click the green **Run** ▶ button or press `Shift + F10`.
   - On first launch, grant **Location & Nearby Wi-Fi permissions** when prompted to allow Android OS to display your active Wi-Fi name.

---

## 👥 Authors & Team

Designed and developed for **BatStateU Alangilan Campus**.
- Repository: [https://github.com/Yrish-1/SAGAP](https://github.com/Yrish-1/SAGAP)
- Branch: `master`
