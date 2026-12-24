---
layout: legal
legal_kind: privacy-en
app_name: "Vitamin D Tracker"
package_id: "at.persie0.vitamindtracker"
title: "Privacy Policy – Vitamin D Tracker (English)"
permalink: /privacy/vitamin-d-tracker/en/
---

# Privacy Policy – Vitamin D Tracker

**Last updated:** 24 December 2026

## 1. Who does this policy apply to?

This policy applies to **Vitamin D Tracker**, an application for keeping vitamin D and sun exposure records with optional weather/UV queries. Health information may constitute specially protected data within the meaning of Art. 9 GDPR. The app asks you for separate, explicit health-data consent before unlocking its health-related functions. A general EULA acceptance cannot replace that consent. For external websites or voluntarily connected online accounts, the operators' own privacy notices may additionally apply.

## 2. Who is the controller?

**Marvin Perzi (Persie0)**, Angerdorf 6, 3822 Karlstein an der Thaya, Austria. Email: [persie0@protonmail.com](mailto:persie0@protonmail.com). Further [provider identification and contact options](https://persie0.github.io/translations_imprint/imprint-de.html).

## 3. At a glance

- Your vitamin D, supplement, sun exposure and blood test records are stored locally on your device; no user account is required.
- The app records explicit health-data consent separately from acceptance of its terms; the consent decision, version and timestamp are stored on your device.
- Optional: UV/weather values via OpenWeather with your own API key, backup/export via Google Drive, Pro unlockings via the app store (verification via RevenueCat).
- Error reports go to a self-operated GlitchTip installation in Frankfurt am Main.

## 4. Processing by purpose

We distinguish between information processed exclusively in the private storage of your device and information that arises with network services. Signing in to an app store does not automatically mean that Persie0 receives all data stored by that store.

**Local app function**

- Data: vitamin D estimates and history; supplements, sun exposure, skin type and details of the exposed body area; blood test values; reminders, settings, the consent record, cached coordinates and the OpenWeather API key.
- Legal basis: function you requested; where we process personal data ourselves, Art. 6(1)(b) GDPR. For processing of health-related data within our responsibility, Art. 9(2)(a) GDPR through explicit consent.
- Recipients: none; the processing takes place on your device.
- Retention/deletion: until you delete it, reset the app data or uninstall.

**Enable payment features, restore purchases, prevent fraud and provide support** *(optional)*

- Data: pseudonymous/anonymous app user identifier, product and entitlement identifiers, purchase/subscription status, store transaction metadata, technical app/device data and the IP visible in network logs. Persie0 receives no payment card data.
- Legal basis: Art. 6(1)(b) GDPR (purchase/service) and Art. 6(1)(f) (fraud prevention and reliable entitlement status).
- Recipients: RevenueCat and the selected app store; the store is independently responsible for payment (see section 6).
- Retention: for the purchase/subscription relationship and as necessary for restoration, disputes and statutory bookkeeping/claim periods; thereafter deletion or de-identification.

**Providing local UV and weather values** *(optional, at your request)*

- Data: latitude/longitude as supplied by the device (or cached from an earlier lookup), IP/request metadata, time and your OpenWeather API key.
- Legal basis: Art. 6(1)(b) GDPR and, for health-related use, Art. 9(2)(a) GDPR through express consent. The location permission alone is not consent to other purposes.
- Recipients: the operating system's geocoding service for the location name; OpenWeather for UV/weather requests when an API key is configured (see section 6).
- Retention: Persie0 does not store the request on a server; local results/histories remain until you delete them. OpenWeather stores request/account logs according to its policy.

**Choosing regional defaults, currency, language or the consent flow**

- Data: public IP address, request metadata and a country/region derived from them; no GPS location for this country lookup. The app can also use its device locale and time zone if network lookup fails.
- Legal basis: Art. 6(1)(f) GDPR (minimal regional configuration). Regional settings can be overridden where offered.
- Recipients: whichever country-lookup service is available first (see section 6).
- Retention: the response is used transiently or cached locally; Persie0 keeps no server log. Providers store request logs according to their policies.

**Backing up, restoring and exporting your data on request** *(optional)*

- Data: Google account authorisation, the selected account's email address, access to Drive app data, database backup, settings and generated table/export summaries with possible vitamin D, supplement, sun exposure and blood test data.
- Legal basis: Art. 6(1)(a)/(b) GDPR and, for health-related data, Art. 9(2)(a) GDPR through express consent. Synchronisation is optional; once connected, the app may synchronise changes automatically. You can stop future synchronisation by signing out of Google Drive.
- Recipients: Google; the data is stored in the Google Drive account you select (see section 6).
- Retention: until you delete the backup/export in Drive or close the Google account; limited Google backup/deletion cycles may persist. Disconnecting or uninstalling the app alone does not delete existing copies in Drive.

**Error analysis**

- Data: error message, stack trace, app version, system characteristics and network metadata.
- Legal basis: Art. 6(1)(f) GDPR, insofar as no other legal basis is required.
- Recipients: self-operated GlitchTip installation (see section 6).
- Retention: 14 days for error events.

## 5. Data on the device and permissions

For the processes you start, in particular vitamin D estimates and history, supplements, sun exposure, skin type and details of the exposed body area, blood test values, reminders, settings and your OpenWeather API key are processed. This information serves the app function and is not automatically available to all external companies. Data in the app can – depending on the deletion function offered – be removed individually, deleted by resetting the app data or removed by uninstalling. A file you exported yourself remains in the chosen destination directory.

- Exact or approximate location: calculate local UV/weather values at your request.
- Notifications/exact alarms: reminders you have set up.
- Files: export or import your data.

A system permission serves solely the designated device access. It does not replace any further consent for another processing purpose.

## 6. External services and recipients

### Purchases and entitlements (RevenueCat)

To verify purchased Pro unlockings we use RevenueCat; purchase and payment data are processed by the respective app store. [Provider privacy notice](https://www.revenuecat.com/privacy/)

### UV/weather retrieval (OpenWeather)

When you use the location/UV-weather function, the app may obtain your location name using the platform geocoding service. With a configured API key, the app sends coordinates and your API key to OpenWeather over HTTPS. Cached coordinates may be reused for subsequent refreshes. [Provider privacy notice](https://openweather.co.uk/privacy-policy)

### Country lookup

For regional defaults, the app first attempts an HTTPS IP-country lookup using ipapi.co or FreeIPAPI, falling back to the device locale or time zone if needed. [ipapi.co privacy notice](https://ipapi.co/privacy/) · [FreeIPAPI privacy notice](https://freeipapi.com/privacy)

### Optional Google Drive backup and export

Backup and export go to the Google account you select. Once configured, automatic synchronisation may resume on later app launches. [Google privacy policy](https://policies.google.com/privacy) · [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy).

### Error diagnosis (GlitchTip, self-operated)

To fix errors we use our own GlitchTip installation on Oracle Cloud Infrastructure in Frankfurt am Main (Germany, region eu-frankfurt-1). Technical error reports may contain stack traces, app/system versions and connection data. The current app initializes the error-reporting SDK after consent and removes the event's user, request, tags and detailed device context before sending. Error events are stored for 14 days; rotated web-server access logs are purged after seven days and maintenance logs after 30 days.

## 7. Retention and deletion

Local records generally remain until voluntary removal or uninstallation. For network services, retention and deletion periods follow the purpose described in section 4 and, where applicable, the respective recipient's own rules. Uninstalling does not end a subscription obtained via the store and does not automatically delete separately exported files or Drive backups. Where a function was set up with consent, withdrawal is possible for the future. We support the exercise of data-subject rights for data in our area of responsibility at [persie0@protonmail.com](mailto:persie0@protonmail.com).

## 8. Transfers to third countries

The self-operated GlitchTip installation is located in Frankfurt am Main (Germany); for this error data there is no transfer to a third country. RevenueCat, the country-lookup services and Google may also process data outside the EEA; the app stores process payment transactions in their own systems. OpenWeather is based in the United Kingdom. Insofar as the GDPR applies, such transfers are based on a permissible ground under Art. 44 et seq. GDPR, such as an adequacy decision or suitable contractual safeguards.

## 9. Your rights

Under the GDPR you may request information, rectification, erasure, restriction, objection and, where applicable, data portability. Processing based on consent can be ended for the future by withdrawing it, without affecting the lawfulness of the processing already carried out. The competent complaints authority includes the [Austrian Data Protection Authority](https://www.dsb.gv.at/).

## 10. Data security, children and updates

We take account of data minimisation and appropriate security measures. No technical transmission is entirely risk-free. Insofar as the product is directed at minors, additional protection and consent requirements apply. We will inform you about material changes to the data processing in an updated policy; any new consents required are not deemed given merely by continued use.
