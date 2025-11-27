# Releasing IRC Android

This page mirrors `RELEASING.md` from the repository and describes how to cut signed builds locally or through GitHub Actions.

## Prereqs

- Temurin/OpenJDK 17 with `jlink` available (the GitHub Actions workflow installs Temurin 17). Set `JAVA_HOME` accordingly, e.g.:

```bash
export JAVA_HOME="/usr/lib/jvm/java-17-openjdk-amd64"
```

- Android SDK installed (`$HOME/Android/Sdk`) with `platform-tools` on your `PATH`
- Signing keystore at `keystore/ircclient.keystore` plus passwords in `local.properties`
- `versionCode`/`versionName` bumped inside `app/build.gradle.kts` before tagging

## Build Artifacts

### Release APK

```bash
JAVA_HOME="/usr/lib/jvm/java-17-openjdk-amd64" ./gradlew assembleRelease
# Output: app/build/outputs/apk/release/app-release.apk
```

### Play App Bundle

```bash
JAVA_HOME="/usr/lib/jvm/java-17-openjdk-amd64" ./gradlew bundleRelease
# Output: app/build/outputs/bundle/release/app-release.aab
```

## Local Install Options

Install the signed APK onto a connected device:

```bash
export PATH="$HOME/Android/Sdk/platform-tools:$PATH"
adb install -r app/build/outputs/apk/release/app-release.apk
```

Install the AAB via bundletool:

```bash
curl -L -o bundletool.jar https://github.com/google/bundletool/releases/download/1.17.2/bundletool-all-1.17.2.jar
PW=$(grep '^RELEASE_STORE_PASSWORD=' local.properties | cut -d= -f2)
java -jar bundletool.jar build-apks \
  --bundle=app/build/outputs/bundle/release/app-release.aab \
  --output=app/release.apks \
  --ks=keystore/ircclient.keystore \
  --ks-pass=pass:$PW \
  --ks-key-alias=$(grep '^RELEASE_KEY_ALIAS=' local.properties | cut -d= -f2) \
  --key-pass=pass:$PW \
  --connected-device
java -jar bundletool.jar install-apks --apks=app/release.apks
```

## Verification Checklist

1. **Connect a device**
   - USB debugging: enable Developer Options, run `adb devices -l`.
   - Wireless debugging (Android 11+): `adb pair <ip>:<pair-port>` then `adb connect <ip>:<adb-port>`.
2. **Install & launch**

```bash
adb install -r -d app/build/outputs/apk/release/app-release.apk
adb shell am start -n com.example.ircclient/.MainActivity
```

1. **Sanity checks**
   - Default config: `irc.libera.chat`, port `6697`, TLS on, channel `#android`.
   - Ensure JOIN happens automatically after 001/376.
   - Send a message and confirm it appears in-channel.
1. **Logcat (optional)**

```bash
adb logcat -s IrcClient AndroidRuntime
```

Look for connection numerics, JOIN messages, PING/PONG flow.

## Troubleshooting

| Issue | Fix |
| --- | --- |
| `adb devices` empty | Reconnect USB, switch to File Transfer mode, or use wireless debugging. |
| `INSTALL_FAILED_OLDER_SDK` | Device must be API 24+. |
| Connection timeout | Verify host/port/TLS; try mobile data vs Wi-Fi. |
| TLS handshake errors | Ensure SNI/host correct; confirm `JAVA_HOME` points to full JDK with `jlink`. |
| "no external messages" | Wait for JOIN complete; app auto-joins after 001/376. |

## Google Play Upload

1. Create/choose app in Play Console (`com.example.ircclient`).
2. Upload `app-release.aab` to Internal Testing.
3. Provide release notes, roll out to testers.
4. Promote to Closed/Open/Production after review.

## Versioning Rules

- Increment `versionCode` every release; update `versionName` to the human-readable string.
- Values live under `defaultConfig` in `app/build.gradle.kts`.

## Keystore Safety

- Back up `keystore/ircclient.keystore` offline; losing it blocks Play updates.
- Never commit the keystore or passwords—`local.properties` stays git-ignored.

## GitHub Actions Automation

The `.github/workflows/release.yml` workflow performs signed release builds.

### Required Secrets

- `RELEASE_KEYSTORE_B64` – base64 of `keystore/ircclient.keystore`.
- `RELEASE_STORE_PASSWORD` – keystore password.
- `RELEASE_KEY_ALIAS` – alias inside the keystore.
- `RELEASE_KEY_PASSWORD` – key password.

### Triggering a Release

1. Bump versions, update docs/changelog, commit.
2. Tag the commit or run the workflow manually:
   - `git tag v1.2.0 && git push origin v1.2.0`
   - Or GitHub → Actions → **Release APK** → **Run workflow** (enter tag).

Workflow steps:

1. Install Temurin 17 + Android SDK.
2. Accept licenses and install build-tools/platform-tools.
3. Decode keystore + create `local.properties` from secrets.
4. Run `./gradlew testDebugUnitTest` and `./gradlew lint`; any failure aborts the workflow.
5. Run `./gradlew assembleRelease bundleRelease` to produce both artifacts.
6. Upload the APK/AAB plus their SHA256 files as workflow artifacts and GitHub Release assets.
7. When `workflow_dispatch`, retag/push the supplied tag.

Re-run via `workflow_dispatch` to rebuild an existing tag (e.g., after fixing secrets) without new commits.

> **Note:** The keystore decode step fails fast if `RELEASE_KEYSTORE_B64` is missing/blank, giving early feedback before Gradle runs.
