# ATAK-SDK — Plugin Template

A starter template for building [ATAK](https://tak.gov/) (Android Team Awareness Kit) plugins.

---

## Purpose and Capabilities

This repository provides a bare-bones ATAK plugin project that demonstrates the minimal
structure required to build, sign, and load a plugin into ATAK. Use it as a starting point
for new plugin development.

---

## Project Structure

```
ATAK-SDK/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/atakmap/android/plugintemplate/
│   │   │   │   ├── plugin/
│   │   │   │   │   ├── support/
│   │   │   │   │   │   ├── AbstractPluginLifecycle.java  (legacy support < 4.5.1)
│   │   │   │   │   │   └── AbstractPluginTool.java       (legacy support < 4.5.1)
│   │   │   │   │   ├── PluginNativeLoader.java
│   │   │   │   │   ├── PluginTemplateLifecycle.java
│   │   │   │   │   └── PluginTemplateTool.java
│   │   │   │   ├── PluginTemplateDropDownReceiver.java
│   │   │   │   └── PluginTemplateMapComponent.java
│   │   │   ├── res/
│   │   │   │   ├── drawable/
│   │   │   │   ├── layout/main_layout.xml
│   │   │   │   └── values/
│   │   │   └── AndroidManifest.xml
│   │   ├── gov/res/values/strings.xml   (GOV flavor overrides)
│   │   └── test/java/com/atakmap/android/test/ExampleTest.java
│   ├── build.gradle
│   └── proguard-gradle.txt
├── gradle/wrapper/
├── build.gradle
├── settings.gradle
├── gradle.properties
├── gradlew / gradlew.bat
└── template.local.properties
```

---

## Compilation

### Prerequisites

* Android Studio (latest stable) or the Android command-line tools
* Android SDK API 26+
* Access to the TAK artifact repository **or** a local copy of `atak-gradle-takdev.jar`

### Setup

1. Copy `template.local.properties` to `local.properties` and fill in your values:

   ```properties
   sdk.dir=/path/to/android/sdk
   takrepo.url=https://artifacts.tak.gov/artifactory/maven
   takrepo.user=<your username>
   takrepo.password=<your password>
   ```

   If you do **not** have TAK repo credentials, place `atak-gradle-takdev.jar` in the
   repository root and set:

   ```properties
   takdev.plugin=.
   ```

2. Configure signing keys in `local.properties`:

   ```properties
   takDebugKeyFile=/path/to/debug.keystore
   takDebugKeyFilePassword=android
   takDebugKeyAlias=androiddebugkey
   takDebugKeyPassword=android
   ```

3. Build:

   ```bash
   ./gradlew assembleCivDebug
   ```

   The resulting APK will be in `app/build/outputs/apk/civ/debug/`.

---

## Customization Checklist

When adapting this template for your own plugin:

- [ ] Rename the Java package (`com.atakmap.android.plugintemplate`) to your own package
- [ ] Update `package` in `AndroidManifest.xml`
- [ ] Replace `app_name` and `app_desc` in `res/values/strings.xml`
- [ ] Replace the `ic_launcher` drawable with your plugin icon
- [ ] Update `-repackageclasses` in `proguard-gradle.txt`
- [ ] Set `PLUGIN_VERSION` and `ATAK_VERSION` in `app/build.gradle`
- [ ] Implement your plugin logic in `PluginTemplateMapComponent` and
  `PluginTemplateDropDownReceiver`

---

## Point of Contact

See [3rdEyeOperation](https://github.com/3rdEyeOperation) for repository ownership.

---

## Equipment Required

* Android device running ATAK 4.5.1 or newer (API 21+, ARMv7, ARM64, or x86)

---

## Developer Notes

* `local.properties` is excluded from version control — never commit secrets.
* The `gov` product flavor overlays additional strings required for government distribution.
* The `support/` package contains deprecated fallback implementations of
  `AbstractPluginLifecycle` and `AbstractPluginTool` for compatibility with ATAK < 4.5.1.
* Native library loading uses absolute paths via `PluginNativeLoader` to satisfy security
  requirements (avoid `System.loadLibrary()`).
