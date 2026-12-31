---
layout: legal
legal_kind: privacy-en
app_name: "RepLab"
package_id: "at.persie0.replab"
title: "Privacy Policy – RepLab (English)"
permalink: /privacy/replab/en/
---

# Privacy Policy for RepLab

**Last updated:** 31 December 2026

## 1. Scope and controller

This policy covers the native Android and iOS versions of RepLab (package/bundle identifier at.persie0.replab), a workout planner, exercise guide and training log.

**Marvin Perzi (Persie0)**, Angerdorf 6, 3822 Karlstein an der Thaya, Austria. Email: [persie0@protonmail.com](mailto:persie0@protonmail.com). Further details: [Imprint](https://persie0.github.io/translations_imprint/imprint-de.html).

## 2. Workout records and camera processing

You can train without a RepLab account. The app stores your selected exercises and plans, training preferences and schedule, learning progress, workout dates, duration, repetitions, loads, effort and set feedback, tracking mode and unfinished sessions in app-private storage (Android SharedPreferences or iOS UserDefaults, including migration of earlier local settings). These records can reveal information about fitness or health; treat them as sensitive. The app uses them to provide workout history, suggestions and progress estimates, not to diagnose health conditions. Where processing by us is required for the requested service, Art. 6(1)(b) GDPR applies; this is not a blanket legal basis for processing special-category health data under Art. 9 GDPR.

Optional camera tracking uses the device camera and an on-device MediaPipe pose model to calculate body landmarks, movement and estimated repetition counts. Frames and temporary landmarks are processed in memory; the app does not intentionally record video, save camera images or send them or workout content to a remote inference service. The recorded result is the workout log, not raw frames. Pose tracking is not used to identify people. Manual and paced tracking are alternatives; camera access is not necessary to use the app. You may deny or revoke the camera permission in your device settings. A camera permission is not consent for advertising or unrelated use of health data. Keep other people out of the camera view.

The native apps do not implement operator-provided workout cloud sync. Android or iOS system backups and selected sharing/document providers may separately handle local data according to your device and account settings. The optional JSON export writes the current app training data to a location you select on Android; on iOS, the app creates a temporary JSON file for the system share sheet. A cloud-backed provider or sharing recipient may receive it if you choose that destination. Copies outside the app are not automatically deleted by RepLab.

## 3. Purchases, advertising and external recipients

**Purchase status and restoration (Android only).** The native iOS version currently contains no purchase or advertising SDK. RevenueCat ([privacy notice](https://www.revenuecat.com/privacy/)) is configured on launch and uses an SDK-generated pseudonymous user ID, app/device and connection metadata, entitlement status, transaction/product identifiers, receipts and purchase information as relevant to checking and restoring Pro. Google Play processes purchases/payment under its own [privacy notice](https://policies.google.com/privacy). We do not receive payment card details through the app. The purposes are purchase fulfilment and entitlement checking (Art. 6(1)(b) GDPR), and reliable verification and fraud prevention where necessary (Art. 6(1)(f) GDPR). Records are retained as needed for entitlement, restoration, disputes, statutory obligations and applicable provider retention periods.

**Advertising (Android only).** When the purchase status indicates Pro is inactive, the app initializes [Appodeal](https://appodeal.com/privacy-policy/) with its explicitly integrated [BidMachine](https://www.bidmachine.com/privacy-policy) adapter for interstitial advertisements. The app checks whether ads may be shown via the SDK's consent manager, and applies local frequency limits after completed workouts. Advertising providers may process advertising or other SDK identifiers, IP address, device/app information, approximate location inferred from IP, ad interactions, consent signals and fraud-prevention information according to applicable choices, purposes and provider privacy notices. No workout or camera data is deliberately supplied as advertising targeting data in the app code.

Where required, non-essential device storage/access and personalised advertising require consent under Art. 6(1)(a) GDPR and § 165(3) Austrian TKG 2021; withdrawal does not affect prior lawful processing. Necessary fraud prevention may rely on Art. 6(1)(f) GDPR only within applicable legal limits. In Settings → Ad privacy options you can open the SDK privacy form when available; the app reports when it cannot open that form. Advertising partners and retention periods depend on the mediation configuration and region; consult the provider notices and consent form. Pro removes the app's interstitial advertising, but purchase verification still uses RevenueCat.

**Crash and error diagnostics (Android and iOS release builds).** The apps initialize Sentry-compatible SDKs in non-debug builds to send error reports to our self-operated GlitchTip installation in Frankfurt am Main, Germany (Oracle Cloud Infrastructure). The reports may contain app and operating-system version, device and installation context, error messages, stack traces, technical breadcrumbs and connection metadata, including the IP address visible to the receiving server. The purposes are diagnosing failures and maintaining app reliability and security (Art. 6(1)(f) GDPR). Performance tracing, automatic session tracking, screenshot and view-hierarchy attachments, and default inclusion of personal information are disabled in the source configuration. These settings do not guarantee anonymous events; incidental information can still appear in diagnostics. We do not deliberately include camera images, pose landmarks or workout logs in error reports. Our existing GlitchTip retention policy is 14 days for error events, seven days for rotated server access logs and 30 days for technical maintenance logs; the distributed build and server project configuration must be checked before final release.

**Support.** If you contact us, your contact details and message are used to answer your request (Art. 6(1)(b) or (f) GDPR) and kept only as long as needed for support, legal obligations or claims. Please do not send unneeded health information or camera recordings.

## 4. Retention and deletion

Workout history and settings are stored until you clear app storage (where available) or delete the app, subject to device backups and copies you've exported. Clearing app storage does not necessarily remove external backups, provider purchase records or an active subscription. Advertising preferences and frequency records remain locally until changed or reset; vendor retention and deletion options are described in their notices. You can contact us to exercise rights regarding personal data processed by us or request help identifying the relevant recipient.

## 5. International transfers and rights

The self-operated GlitchTip installation is located in Germany. RevenueCat, Appodeal, BidMachine, Google Play (Android), Apple system services if selected, and email providers may process data outside the EEA. Where GDPR applies, transfers require an applicable adequacy decision or other safeguards under Art. 44 et seq. GDPR; provider notices give further details. Contact us for information on applicable safeguards.

Under GDPR you have rights of access, correction, erasure, restriction, portability where applicable, objection to legitimate-interest processing and withdrawal of consent for the future. You may complain to a supervisory authority, including the [Austrian Data Protection Authority](https://dsb.gv.at/). Contact [persie0@protonmail.com](mailto:persie0@protonmail.com).

## 6. Children and changes

Applicable protections for minors and parental authorisation requirements remain in place. RepLab is not a medical assessment service. Material changes to data purposes or recipients require an update to this notice and a separate consent where necessary.

**Draft release check:** the actual advertising dashboard partner list, consent behaviour before SDK network requests, SDK data retention/transfer safeguards (including crash-event content and retention), and Android/iOS backup configuration must be reviewed against the distributed build before this working text is treated as final. No guarantee of SDK-side anonymisation or local-only processing of purchase/advertising metadata is made.
