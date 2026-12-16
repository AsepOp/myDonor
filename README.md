# myDonor

An Android application built with **Kotlin**, **Material Components**, and **ViewBinding** (`my.edu.umt.campusconnect`).

## 📲 Download APK

Download the latest Android APK directly from the [Releases](https://github.com/AsepOp/myDonor/releases/latest) page:
- Go to **Releases → Latest** and download `myDonor-debug.apk`
- Install on an Android device (Android 8.0 / API 26 or higher)

## ✨ Features

- **Explicit Intent (`ExplicitSenderActivity` → `ExplicitReceiverActivity`)** — navigate between activities and pass data explicitly, including `Parcelable` `Student` objects.
- **Implicit Intent (`ImplicitActivity`)** — trigger system actions using Android implicit intents.
- **Share Receiver (`ShareReceiverActivity`)** — receive shared content from other Android apps.

## 🛠️ Tech Stack

- **Language:** Kotlin
- **UI:** AndroidX AppCompat, ConstraintLayout, Material Components, ViewBinding
- **Build System:** Gradle Kotlin DSL (`compileSdk 37`, `minSdk 26`, `targetSdk 37`)

## 🚀 Run Locally

1. Clone this repository:
   ```bash
   git clone https://github.com/AsepOp/myDonor.git
   ```
2. Open the folder in **Android Studio**.
3. Let Gradle sync, then click **Run** on an emulator or physical Android device.
