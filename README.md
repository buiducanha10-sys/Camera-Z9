# Camera-Z9

Android WebView camera app. The debug APK is built by the **Build APK** GitHub
Actions workflow and published as the `Camera-Z9-debug-apk` artifact.

To build locally with Android SDK and Gradle 8.10.2 installed:

```sh
gradle assembleDebug
```

The APK is written to `app/build/outputs/apk/debug/app-debug.apk`.