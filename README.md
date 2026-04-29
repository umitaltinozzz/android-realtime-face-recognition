# Android Realtime Face Recognition

**Android Java prototype for realtime camera-based face detection and on-device face recognition.**

[![Android](https://img.shields.io/badge/Android-Java-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com/)
[![TensorFlow Lite](https://img.shields.io/badge/TensorFlow_Lite-Mobile_AI-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)](https://www.tensorflow.org/lite)
[![ML Kit](https://img.shields.io/badge/Google_ML_Kit-Face_Detection-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://developers.google.com/ml-kit)
[![Gradle](https://img.shields.io/badge/Gradle-Kotlin_DSL-02303A?style=for-the-badge&logo=gradle&logoColor=white)](https://gradle.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](./LICENSE)
[![Status](https://img.shields.io/badge/Status-Coursework-blue?style=for-the-badge)]()

---

## Overview

Android Realtime Face Recognition is a native Android coursework prototype that combines camera preview, ML Kit face detection, TensorFlow Lite face embeddings, and local face registration.

The app opens a live camera feed, detects faces, recognizes registered people with an on-device model, draws tracking overlays, and stores registered face data locally on the device.

## Features

- Realtime Camera2 preview
- ML Kit face detection
- TensorFlow Lite face recognition model integration
- On-device face registration dialog
- Local serialized face storage
- Bounding-box overlay drawing
- Front/back camera switching

## Project Status

Completed coursework prototype. This repository is kept public as a portfolio reference for Android camera, ML Kit, and TensorFlow Lite integration.

## Tech Stack

| Layer | Technology |
|---|---|
| Platform | Android |
| Language | Java |
| AI/ML | TensorFlow Lite, ML Kit Face Detection |
| Build | Gradle Kotlin DSL |
| UI | XML layouts, Camera2 preview, custom overlay |

## Local Development

Open the project in Android Studio and run the `app` configuration on a physical Android device. Camera permission is required.

Command-line build:

```bash
./gradlew assembleDebug
```

## Notes

The app uses local on-device registration data. No personal face dataset is included in this public repository.

## License

MIT License. See [LICENSE](LICENSE).
