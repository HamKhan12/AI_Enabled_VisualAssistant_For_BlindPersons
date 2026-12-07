# Smart Assist — AI Visual Assistant for Blind Persons

<div align="center">

![Android](https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![TensorFlow Lite](https://img.shields.io/badge/TensorFlow%20Lite-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![YOLOv8](https://img.shields.io/badge/YOLOv8-00FFFF?style=for-the-badge&logo=yolo&logoColor=black)
![OpenAI](https://img.shields.io/badge/OpenAI%20GPT--4o--mini-412991?style=for-the-badge&logo=openai&logoColor=white)
![License](https://img.shields.io/badge/License-Academic-blue?style=for-the-badge)

**An Android application that empowers visually impaired users to understand their surroundings through real-time AI-powered object detection, scene description, and voice feedback.**

[Features](#-features) • [Tech Stack](#-tech-stack) • [Architecture](#-architecture) • [Getting Started](#-getting-started) • [Usage](#-usage) • [Author](#-author)

</div>


## 📖 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Permissions](#permissions)
- [Model Details](#-model-details)
- [Usage](#-usage)
- [Testing](#-testing)
- [Known Limitations](#-known-limitations)
- [Future Improvements](#-future-improvements)
- [Achievements](#-achievements)
- [Author](#-author)
- [Acknowledgements](#-acknowledgements)
- [License](#-license)

---

## 🔍 Overview

**Smart Assist** is a native Android application built with **Kotlin** that acts as a visual assistant for blind and visually impaired users. Using the device camera, on-device object detection, and cloud-based AI, the app identifies objects in the user's environment and communicates them through text-to-speech — enabling greater independence in daily life.

> 🏆 Developed as a **Final Year Project (FYP)** and secured **2nd position in EXPO 2026 (Market Ready Project Category)**.

---

## ✨ Features

| Feature | Description |
|---|---|
| 🎯 **Real-time Object Detection** | Detects objects in the camera feed using YOLOv8 + TensorFlow Lite (on-device, offline-capable) |
| 🤖 **AI Scene Description** | Generates natural-language scene descriptions using OpenAI GPT-4o-mini and Agentic AI |
| 🔊 **Voice Feedback** | Speaks detected objects and scene descriptions aloud using Google Text-to-Speech |
| 📷 **Live Camera Feed** | Built with CameraX for smooth, continuous image analysis |
| 🖼️ **Image Analysis** | Uses Google ML Kit for additional on-device vision tasks |
| 📳 **Haptic Feedback** | Alerts users via the Android Vibration API (useful in noisy environments) |
| 🔋 **Battery-Aware Operation** | Monitors battery state via BatteryManager API to optimize performance |
| 💾 **Offline History** | Stores detection history locally using Room Database and SQLite |
| ⚙️ **User Preferences** | Saves settings with SharedPreferences |
| 🎨 **Accessible UI** | Built with Material Design 3 for a clean, high-contrast, screen-reader-friendly interface |

---

## 🛠️ Tech Stack

<table>
<tr>
<td valign="top" width="50%">

**Core**
- Kotlin
- Android Studio
- Material Design 3

**AI / ML**
- YOLOv8
- TensorFlow Lite
- Google ML Kit
- OpenAI GPT-4o-mini
- Agentic AI

</td>
<td valign="top" width="50%">

**Camera & Speech**
- CameraX
- Google Text-to-Speech

**Data & Networking**
- SQLite
- Room Database
- SharedPreferences
- OkHttp

**Device APIs**
- Android Vibration API
- BatteryManager API

**Version Control**
- Git · GitHub

</td>
</tr>
</table>

---

## 🏗️ Architecture

The app follows a **modular, layered architecture** separating UI, business logic, and data layers:

```
┌─────────────────────────────────────────────┐
│                  UI Layer                    │
│   (Activities, Fragments, Material Design)   │
└───────────────────┬─────────────────────────┘
                    │
┌───────────────────▼─────────────────────────┐
│              ViewModel Layer                 │
│        (State management, lifecycle)         │
└───────────────────┬─────────────────────────┘
                    │
┌───────────────────▼─────────────────────────┐
│             Repository Layer                 │
│  (Data sources, API calls, caching logic)    │
└───────┬─────────────────────┬───────────────┘
        │                     │
┌───────▼────────┐   ┌────────▼──────────────┐
│  Local Sources  │   │   Remote Sources       │
│  Room / SQLite  │   │   OpenAI / Gemini API  │
│  SharedPrefs    │   │   OkHttp networking    │
└─────────────────┘   └────────────────────────┘
        │                     │
┌───────▼─────────────────────▼───────────────┐
│            AI / ML Engine                    │
│   YOLOv8 + TensorFlow Lite (on-device)       │
│   Google ML Kit (image analysis)             │
└──────────────────────────────────────────────┘
```

### 🔄 Data Flow

1. **CameraX** captures frames continuously.
2. Frames are passed to the **YOLOv8/TFLite** detector for on-device inference.
3. Detected objects are sent to the **LLM (GPT-4o-mini)** for scene description when network is available.
4. Results are converted to speech via **Google TTS** and optionally announced with haptic feedback.
5. Detection history is persisted in **Room Database**.

---

## 📂 Project Structure

```
SmartAssist/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/smartassist/
│   │   │   │   ├── ui/               # Activities, Fragments, Compose/XML layouts
│   │   │   │   ├── viewmodel/        # ViewModels & UI state
│   │   │   │   ├── data/
│   │   │   │   │   ├── local/        # Room DB, DAOs, SharedPreferences
│   │   │   │   │   ├── remote/       # OpenAI/API clients (OkHttp)
│   │   │   │   │   └── repository/   # Repository implementations
│   │   │   │   ├── ml/               # YOLOv8, TFLite, ML Kit wrappers
│   │   │   │   ├── tts/              # Text-to-speech manager
│   │   │   │   └── utils/            # Helpers (battery, vibration, permissions)
│   │   │   ├── assets/               # YOLOv8 .tflite model, labels
│   │   │   └── res/                  # Resources (strings, drawables, themes)
│   │   └── test/                     # Unit tests
│   └── build.gradle
├── gradle/
├── build.gradle
├── settings.gradle
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

| Requirement | Details |
|---|---|
| **Android Studio** | Latest stable version |
| **Android SDK** | Minimum SDK 24 (Android 7.0) or higher |
| **Kotlin** | 1.9+ |
| **Gradle** | 8+ |
| **Device** | Physical Android device with camera (recommended) or emulator with camera support |
| **API Key** | OpenAI API key (for scene description features) |

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/Hamkhan12/SmartAssist.git
cd SmartAssist
```

**2. Open in Android Studio**

```
File → Open → select the project folder
```

**3. Add your API key**

Create or edit `local.properties` in the project root:

```properties
OPENAI_API_KEY=your_api_key_here
```

> Alternatively, add it to `gradle.properties` and reference it via `BuildConfig`.

**4. Sync Gradle**

Click **"Sync Now"** when prompted.

**5. Build and Run**

```bash
./gradlew assembleDebug
```

Or press **Run ▶** in Android Studio with your device connected.

### Permissions

The app requests the following permissions at runtime:

| Permission | Purpose |
|---|---|
| `CAMERA` | Live object detection |
| `RECORD_AUDIO` | Voice input (if enabled) |
| `INTERNET` | LLM API calls |
| `VIBRATE` | Haptic feedback |

---

## 🧠 Model Details

| Property | Details |
|---|---|
| **Model** | YOLOv8 (converted to TensorFlow Lite for on-device inference) |
| **Input** | Camera frames (resized per model input size) |
| **Output** | Bounding boxes + class labels + confidence scores |
| **Optimization** | Quantized TFLite model for reduced size and faster inference on mid-range devices |
| **Fallback** | Google ML Kit used for supplementary on-device vision tasks |

> 📁 The `.tflite` model is stored in `app/src/main/assets/`. If you retrain the model, replace the file and update the label map accordingly.

---

## 🎯 Usage

1. **Launch the app** and grant camera permission.
2. **Point the camera** at your surroundings — the app announces detected objects in real time.
3. **Tap the describe button** (or use the accessibility shortcut) to get a full AI-generated scene description.
4. **Review history** in the app to revisit past detections.
5. **Adjust settings** — toggle TTS speed, haptic feedback, and battery-saver mode.

---

## 🧪 Testing

- Unit tests are located in `app/src/test/`
- Run tests with:

```bash
./gradlew test
```

- ✅ Manual testing is recommended on a **physical device** for camera and TTS behavior.

---

## ⚠️ Known Limitations

- On-device detection accuracy depends on lighting conditions and model quantization.
- LLM scene description requires an internet connection; offline mode falls back to object labels only.
- TTS language support depends on the device's installed voice data.

---

## 🔮 Future Improvements

- [ ] Add multi-language TTS support (Urdu, etc.)
- [ ] Implement fully offline scene description with a lightweight on-device LLM
- [ ] Add navigation assistance (obstacle distance estimation)
- [ ] Wearable integration (smartwatch haptic alerts)
- [ ] Continuous learning from user feedback

---

## 🏆 Achievements

- 🥈 **2nd Position — EXPO 2026**, Market Ready Project Category
- 🎓 Final Year Project, BS Software Engineering (CGPA 3.76/4)

---

## 👩‍💻 Author

**Hamna Anwar**
*Software Engineer — International Islamic University Islamabad*

<div align="center">

[![Email](https://img.shields.io/badge/Email-ham2023iiui@gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:ham2023iiui@gmail.com)
[![Phone](https://img.shields.io/badge/Phone-%2B92%20332%209697%20491-25D366?style=flat-square&logo=whatsapp&logoColor=white)](tel:+923329697491)
[![GitHub](https://img.shields.io/badge/GitHub-Hamkhan12-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Hamkhan12)
[![Location](https://img.shields.io/badge/Location-Rawalpindi%2C%20Pakistan-EA4335?style=flat-square&logo=googlemaps&logoColor=white)](#)

</div>

---

## 🙏 Acknowledgements

- [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics)
- [TensorFlow Lite](https://www.tensorflow.org/lite)
- [Google ML Kit](https://developers.google.com/ml-kit)
- [CameraX](https://developer.android.com/training/camerax)
- [OpenAI API](https://platform.openai.com/)

---

## 📄 License

This project is developed for **academic purposes** as a Final Year Project.
For usage or collaboration inquiries, please contact the author.

---

<div align="center">

**⭐ If you find this project helpful, please consider giving it a star! ⭐**

Made with ❤️ by [Hamna Anwar](https://github.com/Hamkhan12)

</div>

---

> **📌 Note:** Replace placeholder links (GitHub repo URL, demo video, screenshots) with your actual project links. Adding a **screenshots section** and a **short demo GIF** significantly improves a README's impact for portfolios and recruiters — see the template below:

<details>
<summary><b>📸 Suggested Screenshots Section (click to expand)</b></summary>

```markdown
## 📸 Screenshots

<div align="center">

| Object Detection | Scene Description | History |
|:---:|:---:|:---:|
| ![Detection](screenshots/detection.png) | ![Description](screenshots/description.png) | ![History](screenshots/history.png) |

</div>
```

</details>
