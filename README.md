# Discipline Tracker

A fully offline, native Android habit tracker with a warm, tactile, skeuomorphic
interface. Built with Kotlin, Jetpack Compose, Material 3, Room, DataStore and
WorkManager. No internet permission, no analytics, no accounts, no cloud.

## What it does

- Starts empty. Add the tasks you want to keep up with.
- Tick tasks for the selected day. A day counts as complete only when it has at
  least one active task and every active task is done.
- Track day streak, perfect days, and complete days in the current month.
- Browse a month calendar with per-task dots, complete days, missed days, today,
  and the selected day.
- Removing a task closes it from today onwards; past history is preserved.
- Export and import a human-readable JSON backup through the system file picker.
- Reset all data with confirmation.
- Optional daily local reminder, rescheduled after reboots. Android 13+ asks for
  notification permission when the reminder is enabled.

## Requirements

- JDK 17 or newer (Android Studio's bundled JBR works).
- Android SDK Platform 37.2, Build Tools 37.0.0.
- The Gradle wrapper downloads Gradle automatically.

## Build and run

On Windows:

```powershell
$env:JAVA_HOME = 'C:\Program Files\Android\Android Studio\jbr'
.\gradlew.bat assembleDebug
adb install -r app\build\outputs\apk\debug\app-debug.apk
```

On macOS/Linux:

```bash
./gradlew assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

Run the unit tests:

```powershell
.\gradlew.bat test
```

The debug APK is at `app/build/outputs/apk/debug/app-debug.apk`.

## Release build

`assembleRelease` already produces an unsigned APK at
`app/build/outputs/apk/release/app-release-unsigned.apk`.

To ship a signed APK, create a keystore once:

```powershell
keytool -genkeypair -v -keystore discipline-release.jks `
  -alias discipline -keyalg RSA -keysize 2048 -validity 10000
```

Add a signing config to `app/build.gradle.kts` (keep secrets out of source
control, for example in `keystore.properties`):

```kotlin
android {
    signingConfigs {
        create("release") {
            storeFile = file("../discipline-release.jks")
            storePassword = System.getenv("DISCIPLINE_STORE_PASSWORD")
            keyAlias = "discipline"
            keyPassword = System.getenv("DISCIPLINE_KEY_PASSWORD")
        }
    }
    buildTypes {
        release {
            signingConfig = signingConfigs.getByName("release")
            isMinifyEnabled = false
        }
    }
}
```

Then:

```powershell
.\gradlew.bat assembleRelease
```

## Privacy

- The merged manifest contains **no `android.permission.INTERNET`**.
- The only permissions are notifications, boot-completed (to re-arm the local
  reminder), and the wake-lock / foreground-service plumbing that WorkManager
  adds for scheduled work.
- All data lives in the app's private Room database and DataStore.
- Backups are written only where you choose in the system file picker.

## Structure

- `domain/DayLogic.kt` - pure Kotlin rules for active tasks, complete days,
  streaks, perfect days, month totals, missed days, and calendar dots.
- `data/` - Room entities/DAOs, repository, DataStore settings, and the
  dependency-free JSON backup codec.
- `ui/` - single `MainViewModel` with one `UiState` StateFlow, the Compose
  screen, and the skeuomorphic component library (all drawn with Compose).
- `reminder/` - WorkManager reminder chain, notification channel, boot receiver.
- `app/src/test/` - JVM tests for the day rules and the backup round trip.
