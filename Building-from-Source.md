# Building from Source

This guide walks you through setting up the development environment and building THD Room Finder from source.

## Prerequisites

| Requirement | Version | Notes |
|-------------|---------|-------|
| **Android Studio** | Latest stable (Ladybug+) | Includes bundled JDK 21 and Android SDK manager |
| **JDK** | 21 | AGP 9 requires JDK 21. Android Studio bundles a compatible JDK. |
| **Android SDK** | API 36 | Install via Android Studio's SDK Manager |
| **Git** | Any recent version | For cloning the repository |

## Clone the Repository

```bash
git clone --recurse-submodules https://github.com/HlexNC/THD-Room-Finder.git
cd THD-Room-Finder
```

The `--recurse-submodules` flag pulls the `docs/` wiki submodule.

## Set Up JAVA_HOME

AGP 9 requires JDK 21. If your system's default Java is not JDK 21, you must set `JAVA_HOME` explicitly.

### Windows (Command Prompt)

```cmd
set JAVA_HOME=C:\Program Files\Android\Android Studio\jbr
```

### Windows (PowerShell)

```powershell
$env:JAVA_HOME = "C:\Program Files\Android\Android Studio\jbr"
```

### macOS

```bash
export JAVA_HOME="/Applications/Android Studio.app/Contents/jbr/Contents/Home"
```

### Linux

```bash
export JAVA_HOME="$HOME/android-studio/jbr"
```

> **Tip:** Add the export to your shell profile (`.bashrc`, `.zshrc`, etc.) to make it persistent.

## Build Commands

```bash
# Build debug APK
./gradlew assembleDebug

# Build release APK (unsigned unless KEYSTORE_FILE env var is set)
./gradlew assembleRelease

# Run all unit tests
./gradlew test

# Run lint checks
./gradlew lint

# Clean build artifacts
./gradlew clean

# Install debug APK on a connected device/emulator
./gradlew installDebug
```

On Windows, use `gradlew.bat` instead of `./gradlew`, or run from Git Bash.

## Opening in Android Studio

1. Open Android Studio
2. Select **File → Open** and navigate to the cloned `THD-Room-Finder` directory
3. Wait for Gradle sync to complete (first sync may take several minutes to download dependencies)
4. Select a device or emulator from the device dropdown
5. Click **Run** (green play button)

## Project Configuration Files

| File | Purpose |
|------|---------|
| `build.gradle.kts` (root) | Plugin declarations |
| `app/build.gradle.kts` | App module config, dependencies, signing |
| `settings.gradle.kts` | Module includes, repository config |
| `gradle/libs.versions.toml` | Version catalog (all dependency versions) |
| `gradle.properties` | Gradle JVM args, AndroidX, KSP flag |

### Key Properties (`gradle.properties`)

```properties
org.gradle.jvmargs=-Xmx2048m -Dfile.encoding=UTF-8
android.useAndroidX=true
kotlin.code.style=official
android.nonTransitiveRClass=true
android.disallowKotlinSourceSets=false  # Required for KSP + AGP 9
```

## Common Issues

### Build fails with JDK version errors

**Symptom:** `"invalid source release"` or `"Unsupported class file major version"`

**Fix:** Ensure `JAVA_HOME` points to JDK 21. AGP 9 does not support JDK 8 or 17. Check with:

```bash
java -version
echo $JAVA_HOME
```

### Hilt compilation fails with "BaseExtension not found"

**Symptom:** Annotation processing error during Hilt compilation

**Fix:** Ensure Hilt version is **2.59.1 or higher**. Earlier versions (2.56, 2.58) are not compatible with AGP 9. The version is defined in `gradle/libs.versions.toml`.

### Windows: file lock errors on `app/build/test-results/`

**Symptom:** `"The process cannot access the file because it is being used by another process"`

**Fix:** Kill orphaned Java/Gradle processes and clear the locked directory:

```bash
taskkill /F /IM java.exe
rm -rf app/build/test-results
```

### KSP errors about Kotlin source sets

**Symptom:** KSP annotation processing fails with source set errors

**Fix:** Ensure `android.disallowKotlinSourceSets=false` is set in `gradle.properties`. This is required for KSP compatibility with AGP 9.

### Gradle sync takes very long

**Symptom:** First sync downloads hundreds of MB

**Fix:** This is normal for the first build. Subsequent builds use the Gradle cache. Ensure you have a stable internet connection and at least 4GB of free RAM.
