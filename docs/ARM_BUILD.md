# Building UpgradeAll on ARM (Termux / Linux ARM64)

How to build UpgradeAll on ARM64 — on an Android device through
[Termux](https://termux.dev), or on any ARM64 Linux host. Verified end-to-end against
current `master` on a Samsung Galaxy S24 FE (ARM64, Android 17 / API 37): the debug APK
builds and contains the Rust `libapi_proxy.so` compiled from source.

## The one step ARM needs

Android's build tools are published as **x86-64 Linux binaries**. On ARM64 the resource
compiler `aapt2` cannot execute:

```text
aapt2: cannot execute: required file not found
```

That is an instruction-set mismatch, not a PATH/syscall problem, so a different `sdk.dir`,
`proot`, or binary translation will not fix it. Gradle/AGP resolve `aapt2` from the Maven
repository per platform, and on ARM64 Linux that artifact is the x86-64 one.

Termux ships a **native ARM64 `aapt2`** linked against Android's bionic libc, so it runs
directly on-device. Point AGP at it and the rest of the chain (Kotlin, `d8`/`r8`,
`zipalign`, `apksigner` are pure JVM; the Rust crates have native ARM64 targets) needs no
special handling:

```bash
./gradlew assembleDebug \
  -Pandroid.aapt2FromMavenOverride="$PREFIX/bin/aapt2"
```

`$PREFIX` is `/data/data/com.termux/files/usr` under Termux. The override is a Gradle
property, so it can equally live in `gradle.properties`:

```properties
android.aapt2FromMavenOverride=/data/data/com.termux/files/usr/bin/aapt2
```

> Note: this is read as a **Gradle** property. Putting it only in `local.properties` is not
> reliable — AGP may still fall back to the x86-64 Maven `aapt2` and fail with
> `AAPT2 ... Daemon startup failed`.

## Toolchain versions (verified)

| Component | Version |
|---|---|
| compileSdk / targetSdk | 37 (Android 17), minSdk 23 |
| Gradle | 9.4.1 (wrapper) |
| Android Gradle Plugin | 9.2.1 |
| Kotlin | 2.4.21 |
| JDK | 21 (Termux `openjdk-21`) |
| Android NDK | 29.0.14206865 |
| aapt2 (Termux, native ARM64) | 2.20-android-16.0.0_r4 |
| Rust | stable, `aarch64-linux-android` target |

## Prerequisites (Termux on Android ARM64)

Install Termux from F-Droid or its GitHub release (not the Play Store build), then:

```bash
pkg update
pkg install -y git openjdk-21 rust aapt2
```

You still need an Android SDK for the platform and build tools; set `sdk.dir` in
`local.properties`. `aapt2` itself comes from the Termux package above.

## Build

```bash
git clone --recurse-submodules https://github.com/DUpdateSystem/UpgradeAll.git
cd UpgradeAll

./gradlew assembleDebug -Pandroid.aapt2FromMavenOverride="$PREFIX/bin/aapt2"
```

The Rust crates under `core-getter` (the `getter` submodule and `api_proxy`) are compiled by
the android-rust Gradle plugin for the ABIs listed in `core-getter/build.gradle`. Install the
matching Rust target(s):

```bash
rustup target add aarch64-linux-android
```

## Verify

```bash
APK=$(ls app/build/outputs/apk/debug/*-debug.apk | head -1)
unzip -l "$APK" | grep 'lib/arm64-v8a/libapi_proxy.so'
```

Seeing `lib/arm64-v8a/libapi_proxy.so` confirms the Rust component was compiled from source
for ARM64. Install with `adb install -r "$APK"` to test on a device.

## Known limitations

- **32-bit ARM (armeabi-v7a) Rust builds** require the armv7 compiler-rt builtins
  (`libclang_rt.builtins` for `armv7-linux-androideabi`). Some Termux toolchain setups ship
  only the aarch64 builtins; if the armv7 Rust target fails to link, either install the armv7
  builtins or narrow `moduleConfig.targets` in `core-getter/build.gradle` to `["arm64"]`.
- **Flaky subprocess kills:** some Android builds deliver `SIGRTMIN+2` from `traced_perf` to
  short-lived child processes, which can terminate Gradle/Rust subprocesses mid-build. If
  failures look random, run the build from a script whose first line is `trap '' 36`.

---

*Verified on a live Termux-on-ARM64 environment (Samsung Galaxy S24 FE, Exynos 2400,
Android 17 / API 37).*