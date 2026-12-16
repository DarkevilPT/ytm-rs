# ytm-rs for Android

A native Android client (Kotlin + Jetpack Compose, Media3 for playback) for the
same YouTube Music engine the desktop app in this repository uses. Browsing,
search, library, playback and lyrics come from a shared Rust core,
[`crates/ytm-core`](../crates/ytm-core), reached from Kotlin through UniFFI
([`crates/ytm-android-ffi`](../crates/ytm-android-ffi)).

The desktop app is unaffected: `crates/` is a separate Cargo workspace and
nothing at the repository root builds or links it.

## Attribution

This Android app is **based on [thanhhungtn1/ytm-rs-android](https://github.com/thanhhungtn1/ytm-rs-android)**,
the Android port of [grapedjuice/ytm-rs](https://github.com/grapedjuice/ytm-rs).
`android/`, `crates/ytm-core/` and `crates/ytm-android-ffi/` are that port's
work, imported here and rebranded as ytm-rs. The three data layer and
the user-visible behavior are theirs; see that repository for its history and
its own upstream contributions.

Everything is licensed **GPL-3.0-only**, the same license as the desktop app
([LICENSE](../LICENSE)). ytm-rs is unofficial and not affiliated with YouTube
or Google.

## What is here

| Path | What it is |
| --- | --- |
| `android/app/src/main/kotlin/` | Kotlin sources: Compose UI for phone, TV and car displays, `PlaybackService` (Media3, background playback, Android Auto media library), WebView/QR sign-in, stream cache, offline downloads |
| `android/app/src/main/res/` | Resources: launcher icons, strings, themes |
| `crates/ytm-core/` | The pure-Rust YouTube Music engine: InnerTube browsing/search/library, stream and video resolution, lyrics, SponsorBlock, canvas, song recognition |
| `crates/ytm-android-ffi/` | The UniFFI bridge and the `uniffi-bindgen` binary that generates the Kotlin bindings |
| `android/app/src/main/jniLibs/`, `android/app/src/main/java/uniffi/` | **Generated** by the build, gitignored, never commit them |

## Building

Two steps, in this order: the Rust core for the Android ABIs, then Gradle. A
fresh clone does not compile until step 1 has produced the JNI libraries and
the generated Kotlin bindings.

### Prerequisites

- Rust (stable) and [`cargo-ndk`](https://github.com/bbqsrc/cargo-ndk)
  (`cargo install cargo-ndk`).
- Android SDK with platform 35 (`compileSdk`/`targetSdk` 35, `minSdk` 26) and an
  Android NDK; set `ANDROID_HOME` and let `cargo-ndk` find the NDK, or set
  `ANDROID_NDK_HOME` yourself.
- JDK 17 or newer (the Gradle wrapper brings its own Gradle).
- `libclang`, which `rquickjs` bindgen needs (`apt install libclang-dev` on
  Debian/Ubuntu, `xcode-select --install` on macOS, MinGW-w64 with
  `libclang.dll` on Windows).

The build was verified with NDK 27.2.12479018, SDK platform 35, build-tools
35.0.0 and JDK 21.

### Step 1 - Rust core and UniFFI bindings

From the repository root:

```sh
cargo ndk -t arm64-v8a -o android/app/src/main/jniLibs --platform 26 \
  build --manifest-path crates/Cargo.toml -p ytm-android-ffi

cargo run --manifest-path crates/Cargo.toml --bin uniffi-bindgen -- generate \
  --library crates/target/aarch64-linux-android/debug/libytm_android_ffi.so \
  --language kotlin --out-dir android/app/src/main/java
```

Add `-t armeabi-v7a -t x86_64` to the first command for 32-bit phones and
emulators. `--release` builds the stripped release core; then generate the
bindings from a host build instead (`cargo build --manifest-path
crates/Cargo.toml -p ytm-android-ffi`, and pass
`crates/target/debug/libytm_android_ffi.so`), because the release `.so` carries
no UniFFI metadata.

`android/build-rust.ps1` does both steps on Windows.

Re-run step 1 whenever anything under `crates/` changes.

### Step 2 - assemble the APK

```sh
cd android
./gradlew :app:assembleDebug     # debug-signed, for sideloading
./gradlew :app:assembleRelease   # minified, still signed with the debug key
```

The APK lands in `android/app/build/outputs/apk/debug/app-debug.apk` or
`android/app/build/outputs/apk/release/app-release.apk`.

```sh
adb install -r android/app/build/outputs/apk/debug/app-debug.apk
adb shell am start -n com.darkevilpt.ytmrs/com.ytmrs.android.MainActivity
```

## Notes

- `applicationId` is `com.darkevilpt.ytmrs`. The Kotlin package is still
  `com.ytmrs.android`, as in the upstream Android port.
- Release builds currently sign with the debug key. That is fine for
  sideloading and is not a Play Store configuration.
- `crates/ytm-core` is a snapshot of the desktop engine taken from upstream
  around v0.4.2, not a build of the desktop code in `src/`. Fixes made to the
  desktop's transport or parsers do not reach the Android app on their own.
