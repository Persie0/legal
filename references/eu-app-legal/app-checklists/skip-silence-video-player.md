# Skip Silence Video Player — legal documentation requirements

**Review snapshot:** 2026-12-15 · **Repository:** [Persie0/SkipSilencePlayer](https://github.com/Persie0/SkipSilencePlayer) · Android main `7f7d35d27a660e1e6f3af283bd6afd406fb6841d`, pending iOS PR #27 `0823db2474ffce18119b9cfea0c2d5fab06aba52`.

- Local playback, silence analysis, history, thumbnails, bookmarks, subtitle files, library selection and preferences.
- Android currently requests MANAGE_EXTERNAL_STORAGE optionally; Google Play media access policy must be checked and restricted for a Play release if necessary. Android allowBackup=true; OS backups are distinct from app uploads.
- No advertising, account or payment SDK identified. Sentry/GlitchTip is release-only and opt-in; DSN must be configured per build. No DSN was verified. The published policy describes the existing Frankfurt installation conditionally; confirm actual endpoint and retention settings before enabling diagnostics.
- Verify consent withdrawal, cached events and actual network traffic; ensure Sentry attachments, free-form messages and sensitive metadata remain disabled or filtered. Confirm Play Data safety and App Store privacy labels from the final release, including backup and media permissions.
- Privacy URLs: [German](https://persie0.github.io/legal/privacy/skip-silence-video-player/) / [English](https://persie0.github.io/legal/privacy/skip-silence-video-player/en/). Android general EULA and iOS Apple standard EULA remain in use.

This is a source review, not a certified legal assessment.
