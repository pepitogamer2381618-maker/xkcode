# xKCode Android starter

This folder is a clean Android application scaffold for a future port.

## Important

This is **not** a conversion of the Windows xKCode 2.6.0 executable. The repository currently contains legacy exported projects, and the matching source code for that Windows application has not been identified.

The current app is only a placeholder screen. Its original features must be reimplemented or ported from the correct source before it can be considered an Android version.

## Build

Open this `android-app` folder in Android Studio, or run:

```bash
gradle assembleDebug
```

The debug APK is generated at:

`app/build/outputs/apk/debug/app-debug.apk`

A GitHub Actions workflow is included at `.github/workflows/android-build.yml`.
