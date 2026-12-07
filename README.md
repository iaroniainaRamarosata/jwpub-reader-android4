# JWPUB Lite for Android 4.0+ (API 14+)

A lightweight, zero-dependency Android app for opening `.jwpub` files on older Android phones and tablets (Android 4.0 Ice Cream Sandwich and newer).

## Key Features
- **Targets Android 4.0+ (`minSdkVersion 14`)**: Uses only built-in Android SDK APIs (`Holo` theme, `ListView`, `WebView`, `SQLiteDatabase`, `ZipInputStream`, `Cipher`, `Inflater`). No AndroidX or heavy third-party libraries.
- **Low-RAM Chapter Streaming**: Extracts the `.jwpub` database to app cache and decrypts/decompresses only the chapter currently being read.
- **Offline Reading**: Light, Sepia, and Dark themes, adjustable font sizes, embedded image support (`jwpub-media://`), and internal `jwpub://` chapter links.
- **Direct File Opening**: Open `.jwpub` files via the in-app picker or by tapping a `.jwpub` file in your device's File Manager / Downloads app.

## How to Build the APK
1. Open this folder (`jwpub-reader-android4`) in **Android Studio**.
2. Wait for Gradle sync to finish.
3. Click **Build > Build Bundle(s) / APK(s) > Build APK(s)** (or **Run** directly to a connected Android 4.0+ device via USB debugging).
4. Copy `app/build/outputs/apk/debug/app-debug.apk` to your old Android device and install it.
