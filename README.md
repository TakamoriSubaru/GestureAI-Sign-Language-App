# GestureAI

An Android app that reads sign language letters from the camera in real time, on the device.

<!-- Add a screenshot or GIF here -->

## Features

- Live camera preview with the predicted letter on screen
- Recognises 24 letters (all except F and N)
- The model runs on the phone, with no server

## Tech stack

Kotlin, CameraX, TensorFlow Lite, Android 7.0+ (API 24)

## Technical highlights

- **Smooth preview.** Classification runs on a background thread and old frames are dropped: [`MainActivity.kt`](app/src/main/java/com/example/gestureai/MainActivity.kt)
- **On-device model.** Each frame is resized to 224x224 and normalised before classification: [`SignClassifier.kt`](app/src/main/java/com/example/gestureai/SignClassifier.kt)

## How to run

1. Open the project in Android Studio.
2. Run it on a real Android phone.
3. Allow camera access and show a sign to the front camera.

## Limitations

It reads single letters, not words or movement, and always shows its best guess even when unsure.
