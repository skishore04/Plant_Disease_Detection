# Plant Disease Detection App

## Project Title, Badges, & Executive Summary
![App Version](https://img.shields.io/badge/version-1.0-blue)
![Android Min SDK](https://img.shields.io/badge/minSdk-24-green)
![Android Target SDK](https://img.shields.io/badge/targetSdk-34-orange)
![TensorFlow Lite](https://img.shields.io/badge/TFLite-ML-yellow)

The **Plant Disease Detection App** is an Android mobile application designed to empower farmers and plant enthusiasts to instantly identify diseases in plant leaves using captured camera images. By running machine learning classification locally via TensorFlow Lite, the application delivers rapid, offline-capable diagnoses for conditions such as Potato Blight and Tomato Mosaic Virus.

---

## Key Features & Tech Stack Table

| Layer | Technology | Purpose |
|---|---|---|
| Mobile UI & Framework | Android Studio / Java | Native Android app development and user interface rendering. |
| Machine Learning | TensorFlow Lite (`org.tensorflow:tensorflow-lite-support`) | On-device inference using optimized ML models for image classification. |
| UI Components | AndroidX & Material Design (`com.google.android.material:material`) | Modern UI widgets, constraint layouts, and card views. |

---

## System Architecture

The project follows a standard modern Android app architecture built around Activities, XML layouts, and local ML binding:

- **`SplashActivity`**: The launcher activity (`android.intent.action.MAIN`) that displays the splash screen for 5 seconds before transitioning smoothly to the main application interface.
- **`MainActivity`**: The core operational screen handling camera permissions, image capturing via `MediaStore.ACTION_IMAGE_CAPTURE`, thumbnail extraction, and classification processing.
- **`app/src/main/ml/` (Model Binding)**: Integrates TensorFlow Lite model components (`DiseaseDetection`) directly through Gradle's `mlModelBinding` feature.
- **`res/layout/`**: Contains UI design definitions (`activity_main.xml`, `activity_splash.xml`) utilizing custom fonts and shapes.

---

## Exported SDK Functions / Component Reference Table

Since this is an Android mobile application rather than an HTTP server, the table below outlines the core activities and internal classification routines:

| Component | Method / Action | Description | Parameters / Requirements |
|---|---|---|---|
| `SplashActivity` | `onCreate()` / Timer Task | Displays the splash screen logo for 5 seconds and launches `MainActivity`. | `Bundle savedInstanceState` |
| `MainActivity` | `onClick()` (Camera Button) | Triggers device camera permission checks and fires the image capture intent. | Camera hardware permission (`Manifest.permission.CAMERA`) |
| `MainActivity` | `onActivityResult()` | Receives captured bitmap images from the camera intent and prepares them for classification. | `int requestCode`, `int resultCode`, `Intent data` |
| `MainActivity` | `classifyImage(Bitmap image)` | Resizes the captured leaf image to 224x224 and feeds tensor buffers into the TFLite model. | `Bitmap image` |

---

## Local Setup & Environment Variables Guide

### Prerequisites
- **Android Studio** (Koala or newer recommended)
- **Android SDK Platform 34**
- Android physical device or emulator running **API Level 24 (Nougat)** or higher with camera support.

### Step-by-Step Installation
1. **Clone the Repository:**
   ```bash
   git clone https://github.com/skishore04/Plant_Disease_Detection.git
   cd Plant_Disease_Detection
   ```
2. **Open in Android Studio:**
   - Launch Android Studio, select **Open**, and choose the root directory of the cloned project.
3. **Sync Gradle:**
   - Allow Android Studio to download dependencies and sync the Gradle build files (`app/build.gradle`).
4. **Run the App:**
   - Connect an Android device with USB Debugging enabled or start an emulator, then click the **Run** (`Shift + F10`) button.

### Environment Variables
This project does not require external environment variables or backend API keys as all inference runs locally on the device using TensorFlow Lite.