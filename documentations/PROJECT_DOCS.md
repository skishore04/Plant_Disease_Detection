# Plant Disease Detection App

![Android Version](https://img.shields.io/badge/Android-Min%20Sdk%2024%20%7C%20Target%20Sdk%2034-brightgreen)
![Java](https://img.shields.io/badge/Language-Java-orange)
![TensorFlow Lite](https://img.shields.io/badge/ML-TensorFlow%20Lite-yellow)

## Executive Summary
The Plant Disease Detection App is an Android application designed to help farmers and plant enthusiasts identify plant leaf diseases efficiently using on-device machine learning. By capturing images through the phone's camera, the app leverages TensorFlow Lite models to offer instant classification results and actionable insights for conditions like Potato Blight, Tomato Mosaic Virus, and more.

## Key Features & Tech Stack Table

| Layer | Technology | Purpose |
|---|---|---|
| Application Framework | Android SDK (API 24 - 34) | Core application platform and UI rendering |
| Language | Java | Application logic and activity controllers |
| Machine Learning | TensorFlow Lite (`org.tensorflow:tensorflow-lite-support`) | On-device plant disease image classification |
| UI & Layouts | Android ConstraintLayout, CardView, XML Drawables | Responsive and intuitive mobile interface |

## System Architecture
The project is structured as a standard Android application module (`app/`) containing:
- **`SplashActivity`**: The launcher activity displaying the application logo and title before seamlessly transitioning to the main interface after a 5-second delay.
- **`MainActivity`**: The core screen handling camera permissions, image capture via `MediaStore.ACTION_IMAGE_CAPTURE`, bitmap scaling (`224x224`), and inference execution using the bundled TensorFlow Lite model (`DiseaseDetection`).
- **ML Model Integration**: Uses Android Gradle `mlModelBinding` to compile and bind the `.tflite` model directly into the app binary for efficient offline inference.

## API Endpoints & Components Reference Table

Since this is an offline Android mobile application rather than an HTTP backend server, the following table lists the primary internal components and exported UI activities/actions:

| Type | Component / Action | Description | Parameters / Extras |
|---|---|---|---|
| Activity | `SplashActivity` | Initial launch screen with timer transition | None |
| Activity | `MainActivity` | Primary inspection and classification view | None |
| Intent Action | `MediaStore.ACTION_IMAGE_CAPTURE` | Triggers device camera app to capture leaf image | Request Code: `1` |
| ML Interface | `DiseaseDetection` | TFLite model binding wrapper for tensor input/output | Input: `TensorBuffer` (224x224x3) |

## Local Setup & Environment Variables Guide

### Prerequisites
- **Android Studio** (Koala / Iguana or newer recommended)
- **Android SDK Platform 34**
- **Java Development Kit (JDK) 8** or higher

### Installation Steps
1. Clone the repository:
   ```bash
   git clone https://github.com/skishore04/Plant_Disease_Detection.git
   ```
2. Open Android Studio and select **Open an Existing Project**, choosing the cloned repository directory.
3. Allow Gradle to sync and download all dependencies specified in `app/build.gradle`.
4. Connect an Android device with USB Debugging enabled or start an Android Emulator (API 24+).
5. Click **Run** (`Shift + F10`) to build and deploy the application.

### Environment Variables
This project does not require any external environment variables or API keys for local execution.