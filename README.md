# Notepad

Offline Android text editor with syntax highlighting for code and other text files.

Download `Notepad-source-v1.0.zip` at the repo root for the complete project: full source, icons and resources, build and test scripts. Unpack it and run `build.sh` to produce the signed APK.

## Features

- Create and edit files with any filename and extension.
- Highlight syntax for HTML, CSS, JavaScript, JSON, Markdown, Python, Java, XML, Shell, and Batch.
- Use a dark theme, recent-files list, and adjustable font size.
- Open files from other apps and use Android's file picker to open, save, or save as.
- Warn about unsaved changes before leaving the editor.
- Work locally on the device. The app has no Internet permission, account, or cloud sync.

## Build

The build script uses the Android SDK build tools directly. Gradle and Android Studio are not required.

Requirements:

- JDK 17
- Android SDK Platform 34
- Android SDK Build Tools 34.0.0

Set the SDK and JDK paths, then run the build script:

```bash
export ANDROID_SDK_ROOT="$HOME/Android/Sdk"
export JAVA_HOME="/path/to/jdk-17"
./build.sh
```

The first build needs a signing keystore password in the `KS_PASS` environment variable. The script creates a signing keystore under `keys/` if none is supplied. Keep the keystore and its password private and backed up; they are needed to sign updates. The `.gitignore` excludes keys, generated build files, and APKs.

The APK is written to `build/Notepad-v1.0.apk`.

## Install

Build the APK, transfer it to an Android 7.0 or newer device, and install it with Android's package installer. Keep the same signing keystore for future updates.

## Tests

Run the JVM logic tests with:

```bash
./run-tests.sh
```

The included test report describes the coverage. Android's file picker and actual file read/write need testing on a physical device.

## License

License: MIT. See [LICENSE](LICENSE).
