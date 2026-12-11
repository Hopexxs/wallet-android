# Android example: wallet face login

Here is a Android project in Kotlin that handles this case. Signs a user into a mobile wallet with a live face check.

Used for login and small payments. Big transfers ask for a second check.

Face matching is done by the FaceOnLive engine. This project only wires it up.

## How to run it

1. Open the folder in Android Studio. There is no project file in here, so create an empty Android app and copy `app/` over.
2. Put `facerecognitionsdk.aar` in `libs/`. The release page has it.
3. Replace the license placeholder in `Check.kt` and run on a real arm64 phone. Emulators are no good for liveness.

## Files

- `app/build.gradle`
- `app/src/main/java/com/example/check/Check.kt`

## Gotchas

Use `FaceEngine.worker` or your own thread for every engine call. Calling it on the UI thread will freeze the screen.

Fixes and questions are welcome. Open an issue if something breaks.
