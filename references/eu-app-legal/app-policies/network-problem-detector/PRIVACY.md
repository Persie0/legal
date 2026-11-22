---
layout: legal
legal_kind: privacy-en
app_name: "Network Problem Detector"
package_id: "at.persie0.networkdoctor"
title: "Privacy Policy – Network Problem Detector (English)"
permalink: /privacy/network-problem-detector/en/
---

# Privacy Policy – Network Problem Detector

**Last updated: 22 November 2026**

## 1. Controller

**Marvin Perzi (Persie0)**, Angerdorf 6, 3822 Karlstein an der Thaya, Austria. Contact: [persie0@protonmail.com](mailto:persie0@protonmail.com). [Imprint](https://persie0.github.io/translations_imprint/imprint-de.html).

This policy concerns the **Network Problem Detector** Android app (`at.persie0.networkdoctor`) and features reviewed against its source code and project-specific privacy information. The version actually installed is authoritative.

## 2. At a glance

The app requires no account and, in the reviewed version, includes no advertising or usage analytics. Diagnostic results and up to 20 recent summaries are stored locally and are not uploaded to the developer. **Exceptions are connections to external test and DNS services required for diagnosis and error reporting in release builds.**

## 3. Local diagnostics and storage

For its core function the app examines network status, connection type, routing and DNS properties, VPN indicators, Wi-Fi characteristics and connectivity-test results. These are used to display diagnoses and suggested troubleshooting steps. Up to 20 diagnostic summaries (timestamps, scores and finding identifiers or titles) are stored in private app preferences.

The app uses the Android permissions `ACCESS_NETWORK_STATE`, `ACCESS_WIFI_STATE` and `INTERNET`. It does not request location or phone permissions and, according to its documented functions, does not read Wi-Fi SSID/BSSID, contacts, advertising identifiers or the installed-app inventory. Android cloud backup is disabled for the app. You can delete locally stored information by clearing app data or uninstalling the app.

## 4. External connectivity tests

During diagnosis the app contacts public internet endpoints, notably those operated by Google, Cloudflare and example.com, and the DNS servers configured for your network. Tests may involve HTTP/HTTPS requests, DNS lookups (including DNS-over-HTTPS and, when strict Private DNS is configured, DNS-over-TLS), TCP reachability tests and a brief throughput test on unmetered connections. Tests may start automatically when the app opens or the network changes.

As with ordinary internet traffic, contacted services and network operators can technically see the public IP address, request times, queried names and other connection metadata, and may process them under their own privacy policies. The developer does not add the saved diagnostic history, contact information or advertising identifiers to these requests. Independent service providers are responsible for describing their own processing and legal bases.

## 5. Crash reports (release builds only)

For unexpected errors, the app can use the Sentry library to send a crash report to the developer's self-hosted **GlitchTip** instance. Reports may include stack traces, app version and technical error events. The configured reporting pipeline removes user, device, OS, GPU and culture fields, and does not intentionally attach screenshots, screen views or full diagnostic results. The receiving server also observes the public IP address used for the connection. Complete anonymity of all error information cannot be guaranteed.

The purpose is diagnosing and fixing problems (legitimate interest in technical reliability, Article 6(1)(f) GDPR where applicable). According to the source code, debug builds do not send crash reports. The reviewed app does not offer an in-app opt-out switch.

## 6. Optional sharing

Only when you choose Share does the app pass a text summary to Android's share sheet. The summary is designed to exclude network addresses and identifiers. You decide whether and where to send it. The recipient's privacy practices may then apply.

## 7. Retention, recipients and international transfers

The local history is limited to 20 runs and can be deleted by clearing the app's data. Crash reports and necessary server logs are kept only as long as needed for troubleshooting, security and operation; a verified numerical retention period for the server was not documented in the reviewed sources and should be added before publication. External test services may have their own retention periods and processing locations. International processing by these independent services is possible; refer to their privacy notices for safeguards.

## 8. Your rights and contact

Where the controller processes personal data, GDPR rights may include access, rectification, erasure, restriction, data portability where applicable, and objection. Requests: [persie0@protonmail.com](mailto:persie0@protonmail.com). Complaints may be lodged with a competent data-protection authority, including the [Austrian Data Protection Authority](https://dsb.gv.at/).

## 9. Changes

This policy will be updated if the processing materially changes. Separate consent will be obtained where legally required.
