# Skip Silence Video Player — legal documentation requirements

**Review snapshot:** 2026-12-15 · **Repository:** [Persie0/SkipSilencePlayer](https://github.com/Persie0/SkipSilencePlayer) · **Coverage:** Android main `7f7d35d27a660e1e6f3af283bd6afd406fb6841d`, pending Android legal PR #28 and iOS parity PR #27. Store release not independently verified. Source review, not a certified legal assessment.

## What the inspected source establishes

- Media3/ExoPlayer on Android and AVFoundation on iOS play video and audio. Silence analysis and playback occur on the device; original files are not rewritten.
- Library metadata, folder grants, thumbnails, playlists, positions, recent files, bookmarks, subtitles and preferences are used locally. Android has optional broad shared-storage discovery; individual files/folders can be opened through the system picker.
- No account, ad SDK or billing integration identified in the inspected builds. Crash reports use Sentry SDKs with opt-in, release-only configuration; the DSN is not supplied in source. Android auto-initialization is disabled. User fields, request, breadcrumbs and free-form exception messages are filtered; screenshots and view hierarchy are disabled.
- Android `allowBackup=true` permits system-managed backup of eligible data. The media catalog is stored under noBackupFilesDir; thumbnails in cacheDir.
- The adapted ExoPlayer silence processor retains the Apache 2.0 attribution and modification notice. Pending PR #28 bundles third-party licenses and generated runtime notices; iOS PR #27 bundles Sentry notices.

**Source evidence:**
- [Android manifest](https://github.com/Persie0/SkipSilencePlayer/blob/7f7d35d27a660e1e6f3af283bd6afd406fb6841d/kotlin-android/app/src/main/AndroidManifest.xml)
- [Android dependencies](https://github.com/Persie0/SkipSilencePlayer/blob/7f7d35d27a660e1e6f3af283bd6afd406fb6841d/kotlin-android/app/build.gradle.kts)
- [Android diagnostics](https://github.com/Persie0/SkipSilencePlayer/blob/7f7d35d27a660e1e6f3af283bd6afd406fb6841d/kotlin-android/app/src/main/java/at/persie0/skipsilenceplayer/PlayerApplication.kt)
- [iOS diagnostics](https://github.com/Persie0/SkipSilencePlayer/blob/6629331faba0d4379767e6d72a8b0b1c9ec107a3/swift-ios/SkipSilencePlayer/CrashMonitoring.swift)
- [Android legal PR](https://github.com/Persie0/SkipSilencePlayer/pull/28) · [iOS parity PR](https://github.com/Persie0/SkipSilencePlayer/pull/27)

## What the app-specific privacy policy must cover

### Data handled, origins and purposes

- Local media and subtitles, names, locations, metadata, thumbnails and detected silence intervals.
- Playback preferences, bookmarks, queue, recent files, position and consent choices.
- Optional crash diagnostics: app/build, exception types, stack traces and technical connection data. No DSN verified. Existing Frankfurt GlitchTip deployment and retention policy (14-day events, seven-day web-server logs, 30-day maintenance logs) apply only if this app is configured for that service.
- User-chosen cloud file providers or remote sources and operating-system backup may involve independent providers. Do not equate local processing with absence of every external network request.

Document purpose, applicable GDPR basis and device-access rules, recipients, retention, withdrawal, deletion and international transfers. Use separate voluntary consent for optional reporting.

### Third-party services, recipients and transfers

- Sentry client SDK → designated self-hosted GlitchTip (conditional); Oracle Cloud infrastructure in Frankfurt according to the existing operator documentation, subject to release confirmation.
- No active ad, billing, account or remote media-analysis service identified. Verify the merged manifests, resolved SDKs and real runtime traffic, not only direct dependencies.

## Additional app-specific disclosures and actions

- Explain Android media and folder permissions, iOS Files grants, background playback and OS backups. Broad all-files access is a Google Play release risk; verify actual eligibility and prefer scoped media/SAF access where sufficient.
- Explain that skipping may omit quiet speech, device/codec support varies, and originals remain unchanged. Preserve statutory consumer and software-interoperability rights.
- Keep open-source notices available offline; audit the final APK/AAB and iOS archive for all redistributed components and notice texts.
- Keep settings access to privacy, terms, imprint and crash-reporting withdrawal; do not make reporting a condition of playback.

## Documents and store submissions to prepare

- **Privacy policy:** [DE](https://persie0.github.io/legal/privacy/skip-silence-video-player/) · [EN](https://persie0.github.io/legal/privacy/skip-silence-video-player/en/).
- **Terms:** [DE](https://persie0.github.io/legal/terms/skip-silence-video-player/) · [EN](https://persie0.github.io/legal/terms/skip-silence-video-player/en/). Apple standard EULA remains the applicable store licence unless replaced.
- **Impressum:** [shared operator statement](https://persie0.github.io/translations_imprint/imprint-de.html).
- **Google Play:** truthful Data safety, privacy URL, media permission and foreground-service declarations as applicable; no account deletion flow needed if no accounts can be created.
- **Apple:** privacy labels, privacy URL, protected-resource descriptions where applicable, privacy manifests/required-reason API checks and EU trader information as applicable.
- **Rights and operations:** privacy contact, local reset instructions and diagnostic access/deletion process.

## Checks before publishing text as a factual privacy statement

- [ ] Verify the exact store build and active dependencies; record version and commit.
- [ ] Confirm the actual GlitchTip endpoint, hosting/processor agreements, retention and deletion; verify HTTPS and actual transmitted fields.
- [ ] Test opt-in, withdrawal and queued reports; confirm diagnostics do not restart unexpectedly after OS backup/restore.
- [ ] Verify Android media permission eligibility, local data/cache removal and background service behavior.
- [ ] Verify complete license/notice inventory and in-app accessibility.
- [ ] Ensure policy language and store disclosures match actual behavior on Android and iOS.

## Independent Austrian/EU examples (structure only — do not copy)

- [Auphonic privacy](https://eu1.auphonic.com/privacy)
- [Cryptomator privacy](https://cryptomator.org/privacy/)

Also see [EU app legal requirements](../APP_LEGAL_REQUIREMENTS_AT_EU.md), [provider-to-app coverage](../SERVICE_COVERAGE.md), and [official Apple/Google policies](../PER_APP_LEGAL_REQUIREMENTS.md).
