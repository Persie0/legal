**Interne Klärungen:** [Offene technische Fakten und Rückfragen](INTERNAL_OPEN_QUESTIONS.md) (nicht Bestandteil veröffentlichter Rechtstexte).

# Austrian and EU mobile-app legal references

Curated **primary-source legal documents and store listings**, checked **16 October 2026**, for comparing privacy policies, EULAs, usage terms, subscriptions, advertising disclosures and related consumer information.

**Scope:** 6 Austria-based app publishers, 8 more EU-based publishers, plus Apple's standard App Store EULA. **32 linked documents.**

**[Complete app-specific privacy policies and terms (32 released apps + Skip Silence pre-release)](app-policies/README.md)** — draft Datenschutzerklärungen and AGB, plus Austrian Impressum, deletion, health-consent and ad information. **Unverified facts are marked and drafts are not yet safe to publish.**

**[Individual code-informed legal requirements for all released apps](app-checklists/README.md)** — 32 released-app Markdown files plus the Skip Silence pre-release audit, with links to source, required privacy/terms/consent/store sections, and open verification items.

**[Per-app requirements (31 Android + macOS) and what stores/Appodeal already handle](PER_APP_LEGAL_REQUIREMENTS.md)** — feature-based checklist. No app-code or existing implementation assessment.

**[What each Austrian/EU app legally needs and how to write it](APP_LEGAL_REQUIREMENTS_AT_EU.md)** — documents, required sections, model structure for privacy policies, Impressum/AGB/EULA, consent, accounts, subscriptions and the October 2026 withdrawal-button change.

**[Full service and data coverage audit](SERVICE_COVERAGE.md)** — maps all 16 identified service/integration groups in your current app code to comparable Austrian/EU publisher disclosures and actual provider policies. Lists remaining gaps separately. These are research references, **not legal templates** and not evidence that the same terms suit your apps. Publisher documents remain on the original sites; their copyrighted text is **not copied here**.

## Austria first

| App / publisher | Official store listing | Privacy policy | Terms / EULA | Useful for |
| --- | --- | --- | --- | --- |
| **Auphonic Edit** · AT | [Android](https://play.google.com/store/apps/details?id=com.auphonic.auphonicrecorder) | [Auphonic privacy](https://eu1.auphonic.com/privacy) | [Terms](https://auphonic.com/terms_of_service) | Microphone, background recording, offline/audio processing vs cloud uploads, data retention, subscriptions |
| **ÖAMTC** · AT | [iOS](https://apps.apple.com/at/app/%C3%B6amtc/id329772634) · [Android](https://play.google.com/store/apps/details?id=at.oeamtc.android) | [ÖAMTC App privacy](https://www.oeamtc.at/mitgliedschaft/leistungen/datenschutzerklaerung-oeamtc-app-28493389) | [App terms](https://www.oeamtc.at/mitgliedschaft/leistungen/nutzungsbedingungen-oeamtc-app-28489530) | GPS/location, analytics, consumer rights, permissions |
| **bergfex: Wandern & Tracking** · AT | [iOS](https://apps.apple.com/at/app/bergfex-wandern-tracking/id912776148) · [Android](https://play.google.com/store/apps/details?id=com.bergfex.tour) | [bergfex privacy](https://www.bergfex.at/c/datenschutz/) | [bergfex AGB](https://www.bergfex.at/c/agb/) | Location tracking, advertising, subscriptions, fitness-related features |
| **willhaben** · AT | [iOS](https://apps.apple.com/at/app/willhaben/id660325616) · [Android](https://play.google.com/store/apps/details?id=at.willhaben) | [willhaben privacy](https://www.willhaben.at/iad/datenschutzerklaerung) | [willhaben AGB](https://www.willhaben.at/iad/agb) | Advertising, user-generated content, account deletion, payments |
| **Bitpanda** · AT | [iOS](https://apps.apple.com/at/app/bitpanda-krypto-aktien-etf/id1449018960) | [Group privacy notice](https://www.bitpanda.com/de/legal/bitpanda-group-privacy-notice) | [User-agreement versions](https://www.bitpanda.com/de/legal/user-agreement) | Complex processor/data-category notices, security, account and financial data |
| **wegfinder** · AT | [iOS](https://apps.apple.com/at/app/wegfinder/id680580267) | [wegfinder privacy](https://wegfinder.at/datenschutz/) | [wegfinder AGB](https://wegfinder.at/agb/) | Location, mobility data, external partners, payments, archived versions |

## Other EU publishers

| App / publisher | Official store listing | Privacy policy | Terms / EULA | Useful for |
| --- | --- | --- | --- | --- |
| **Cryptomator** · Germany | [Android](https://play.google.com/store/apps/details?id=org.cryptomator.freemium) | [Privacy](https://cryptomator.org/privacy/) | Not added (unverified) | Local encryption, file access, optional cloud sync, Google Drive, log sharing |
| **Nextcloud Files** · Germany | [Android](https://play.google.com/store/apps/details?id=com.nextcloud.client) | [Privacy](https://nextcloud.com/privacy/) | Not added (unverified) | File/cloud sync, account access, storage, self-hosted server controllers |
| **Inoreader** · Bulgaria | [iOS](https://apps.apple.com/at/app/inoreader-news-rss-reader/id892355414) · [Android](https://play.google.com/store/apps/details?id=com.innologica.inoreader) | [Privacy](https://www.inoreader.com/privacy_policy) | [Terms](https://www.inoreader.com/tos) | RSS/web content, external links, account data, subscriptions, diagnostics |
| **Windy.com** · Czechia | [Android](https://play.google.com/store/apps/details?id=com.windyty.android) | [Privacy](https://account.windy.com/agreements/privacy-policy) | [General terms](https://account.windy.com/agreements/windy-general-terms-of-use) | Weather APIs, map/position, account vs no-account data |
| **Yuka** · France | [Android](https://play.google.com/store/apps/details?id=io.yuka.android) | [Privacy](https://help.yuka.io/l/en/article/jcejovibd3) | [EU/UK terms](https://help.yuka.io/l/en/article/nui6tegnjw-terms-conditions-ue-uk) | Camera/scanning, remote product information, identifiers, subscriptions |
| **Photoroom** · France | [iOS](https://apps.apple.com/at/app/photoroom-ki-foto-editor/id1455009060) · [Android](https://play.google.com/store/apps/details?id=com.photoroom.app) | [Privacy](https://www.photoroom.com/legal/privacy) | [Terms and conditions](https://www.photoroom.com/legal/terms-and-conditions) | AI image processing, uploads, user content, subscriptions |
| **YAZIO** · Germany | [iOS](https://apps.apple.com/at/app/yazio-kalorien-z%C3%A4hler-di%C3%A4t/id946099227) · [Android](https://play.google.com/store/apps/details?id=com.yazio.android) | [Combined terms, withdrawal, privacy](https://help.yazio.com/hc/de/articles/203444951-Nutzungsbedingungen-Datenschutzerkl%C3%A4rung) | [Same document](https://help.yazio.com/hc/de/articles/203444951-Nutzungsbedingungen-Datenschutzerkl%C3%A4rung) | Health-related data, advertising, subscription/consumer rights |
| **Freeletics** · Germany | [iOS](https://apps.apple.com/at/app/freeletics-hiit-fitness-coach/id654810212) | [Freeletics privacy](https://www.freeletics.com/de/pages/privacy/) | Not added (unverified) | Workout data, analytics, behavioral tracking, health/fitness |

## Austrian legal notices / Impressum

| Publisher | Publisher's legal notice |
| --- | --- |
| Auphonic | [Impressum](https://auphonic.com/impressum) |
| bergfex | [Impressum](https://www.bergfex.at/c/impressum/) |
| willhaben | [Impressum](https://www.willhaben.at/iad/impressum) |
| Bitpanda | [Legal notice](https://www.bitpanda.com/de/legal/legal-notice) |
| wegfinder | [Impressum](https://wegfinder.at/impressum/) |

These links are especially useful when checking Austrian business-identification and publisher-contact disclosures; they do not automatically establish what must appear inside each app.

## Platform baseline (not an app publisher)

**[Apple standard Licensed Application EULA](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/)** — compare with the requirements for a custom EULA. Apple's [developer help](https://developer.apple.com/help/app-store-connect/manage-app-information/provide-a-custom-license-agreement) explains that the standard EULA applies if a custom one is not supplied.

## Versions visible when checked

| Document | Version printed by publisher |
| --- | --- |
| willhaben privacy | September 2026 |
| willhaben AGB | 30 September 2026 |
| Bitpanda group privacy notice | July 2026 |
| wegfinder privacy | 2025 |
| wegfinder AGB | Effective 1 July 2025 for new users |
| Photoroom privacy | March 2026 |
| Photoroom terms | Effective 29 July 2026 |
| Cryptomator privacy | April 2025 |
| Yuka privacy (German notice) | July 2026 |

No version is inferred when a document does not clearly print one. Source versions may change without the URL changing.

## Coverage of your own services

The **[SERVICE_COVERAGE.md](SERVICE_COVERAGE.md)** checklist covers all 16 named integration groups (self-hosted GlitchTip, Sentry.io, RevenueCat, Appodeal and mediation, Firebase, Apple/Google cloud, Oracle, AI, maps/weather, TU Wien/Microsoft, Lingva/SimplyTranslate, RSS and AnkiDroid) and separate microphone/media/health/permissions cases. It also identifies items requiring release-binary or runtime checks, especially mediation partners.

## Reference files

- [`sources.json`](sources.json) contains the publisher details, store listings, legal-document URLs, topics and published document versions where known.
- [`SERVICE_COVERAGE.md`](SERVICE_COVERAGE.md) is the service-by-service audit of peer examples versus first-party provider disclosures.
- The collection is a static list for legal research, not an automated monitoring service. Links and document versions may change; consult the publisher's latest pages directly.

## Questions to compare for each of your apps

Check the controller's identity/contact, legal bases and purposes per data category, processor/service recipients (including Appodeal mediation and RevenueCat), international transfers, storage/retention, rights and deletion instructions, advertising consent/ATT, sensitive location/health data, subscriptions/renewal/cancellation/refunds, consumer-law withdrawal clauses, accessibility and language requirements.

The audit of *your own* integrations is in [SERVICES_AND_DATA.md](../../SERVICES_AND_DATA.md); the released-app catalog is [README.md](../../README.md).
