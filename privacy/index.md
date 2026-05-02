---
title: Privacy Policy — Refill & Toilet
description: Privacy policy covering the Clone Engine apps (Refill, Toilet) for iOS.
---

# Privacy Policy

**Apps covered:** Refill — Free Water Map · Toilet — Free Restroom Map
**Publisher:** Christophe Loth, Yverdon-les-Bains, Switzerland
**Contact:** kriloth.incy@gmail.com
**Effective date:** 2 May 2026
**Last updated:** 2 May 2026

This policy explains what data the Refill and Toilet apps ("the Apps") collect, why we collect it, and what your rights are. The Apps are operated by an individual developer based in Switzerland and follow the Swiss Federal Act on Data Protection (FADP / nLPD), the EU General Data Protection Regulation (GDPR) where applicable, and Apple's App Store Review Guidelines.

We do not run our own servers. The Apps work directly between your device and a small set of third-party services described below. We never see, store, or sell your personal data.

---

## 1. Data we collect

### 1.1 Device location
The Apps request your location ("While Using the App") to:

- Show drinking water points or public toilets near you on the map.
- Compute walking routes between you and a chosen point.
- Identify the nearest point on demand.

Your precise location is processed **on your device** and sent only to the routing/tile providers listed in §3 to fulfil your request. We do not store your location, do not associate it with your identity, and do not build a movement history.

You can revoke location access at any time in **Settings → Privacy & Security → Location Services → Refill / Toilet**. The Apps will continue to function but features that depend on your location will be unavailable.

### 1.2 Advertising identifiers
The Apps display banner and interstitial ads via **Google AdMob**. AdMob may access your device's advertising identifier (IDFA) to help advertisers measure ad performance. We have configured AdMob to request **non-personalized ads only** (`requestNonPersonalizedAdsOnly: true`), which means the ads you see are not based on a profile of you.

If you have **App Tracking Transparency (ATT)** disabled for the Apps (the default unless you opt in), no IDFA is shared and AdMob falls back to fully anonymous ad delivery. You can review or change this at any time in **Settings → Privacy & Security → Tracking**.

### 1.3 In-app purchases
The Apps offer one optional purchase, **"Remove Ads"** (one-time, non-consumable). Purchase processing is handled by **Apple StoreKit** and **RevenueCat** (see §3). We never see your name, payment card, or Apple ID email — we only receive an anonymous, app-specific identifier and the fact that the purchase is active so we can hide ads on your device.

### 1.4 Crash reports and diagnostics
The Apps do **not** currently include a crash reporting or analytics SDK. Standard, opt-in iOS crash diagnostics shared with Apple may be sent to us if you have enabled **Settings → Privacy & Security → Analytics & Improvements → Share With App Developers**. These reports are aggregated and anonymized by Apple; they contain no personal data.

### 1.5 What we do **not** collect
- We do not ask for or collect your name, email, phone number, or photos.
- We do not require an account or login.
- We do not track your activity across other apps or websites.
- We do not collect health, financial, or contact data.

---

## 2. How we use the data

The data described in §1 is used solely to:

- Render the map, points of interest, and routes inside the Apps.
- Show advertising as part of the free experience.
- Recognize an active "Remove Ads" purchase and hide ads accordingly.
- Comply with applicable legal obligations (e.g. tax records for purchases, kept by Apple).

We do not use your data for profiling, targeted advertising, or any purpose other than the operation of the Apps.

---

## 3. Third-party services

The Apps rely on the following providers. Each operates under its own privacy policy.

| Provider | Purpose | Data shared | Privacy policy |
|---|---|---|---|
| **Apple** (App Store, StoreKit) | App distribution, purchase processing | Standard purchase metadata | https://www.apple.com/legal/privacy/ |
| **Google AdMob** | Ad delivery | Device identifiers (IDFA when ATT granted), coarse location, app/device info | https://policies.google.com/technologies/partner-sites |
| **RevenueCat** | Subscription/IAP entitlement management | Anonymous app-user ID, purchase status | https://www.revenuecat.com/privacy |
| **Stadia Maps** | Map vector tiles & walking routing | Approximate location for the requested tile/route, request metadata | https://stadiamaps.com/privacy/ |
| **OpenStreetMap** | Underlying map data (POIs) | None directly from the App; data is bundled or fetched via Stadia Maps | https://wiki.osmfoundation.org/wiki/Privacy_Policy |
| **MapLibre Native** (open source library) | Map rendering on device | None — runs locally | n/a (no service) |

We have no other partners. We do not embed social network SDKs, attribution SDKs, or third-party analytics.

---

## 4. App Tracking Transparency (ATT)

Under iOS 14.5+, you control whether apps may track you across other companies' apps and websites. The Apps may show an ATT prompt the first time you launch them. You can:

- **Allow** → AdMob may use your IDFA. You will still only receive non-personalized ads given our SDK configuration.
- **Ask App Not To Track** (recommended default) → no IDFA is shared, ads remain non-personalized.

You can change your choice at any time in **Settings → Privacy & Security → Tracking → Refill / Toilet**.

---

## 5. Data retention

- **Location** : not retained. Processed in memory and discarded once the request is fulfilled.
- **Advertising identifiers** : retained by AdMob according to its own policy. We have no copy.
- **Purchase entitlement** : retained by RevenueCat for as long as the purchase is active, so the "Remove Ads" status can be restored on a new device. You can request deletion (see §7).
- **Crash diagnostics** (if enabled) : retained per Apple's analytics policy.

---

## 6. International transfers

The third-party services listed in §3 may process data outside Switzerland and the European Economic Area (notably in the United States). These providers offer contractual safeguards (Standard Contractual Clauses, Data Privacy Framework certifications) consistent with Swiss FADP and GDPR requirements. Refer to each provider's policy for details.

---

## 7. Your rights

Depending on where you live, you may have the right to:

- Access the personal data held about you.
- Request correction or deletion ("right to be forgotten").
- Object to or restrict certain processing.
- Withdraw consent (e.g. revoke location, opt out of tracking).
- Lodge a complaint with the Swiss Federal Data Protection and Information Commissioner (FDPIC) or your local EU supervisory authority.

To exercise these rights, contact us at **kriloth.incy@gmail.com** and indicate which app you used. For data held by third parties (AdMob, RevenueCat, Stadia Maps), please contact those providers directly using the links in §3 — we cannot delete data we do not hold.

---

## 8. Children

The Apps are not directed at children under 13. We do not knowingly collect data from children. If you believe a child has provided personal data through the Apps, please contact us and we will work with the relevant third-party providers to remove it.

---

## 9. Security

The Apps communicate with third parties over HTTPS. API keys for third-party services are bundled with the App and are restricted on the provider side (referrer / bundle-ID restrictions). Because we do not operate our own servers, there is no central database to breach.

---

## 10. Changes to this policy

We may update this policy to reflect changes in features or legal requirements. The "Last updated" date at the top will change accordingly. Material changes will be reflected in a new app release; continued use of the Apps after such an update constitutes acceptance.

---

## 11. Contact

For any question, request, or complaint regarding this policy:

**Christophe Loth**
Av. Pierre De Savoie
1400 Yverdon-les-Bains, Switzerland
Email: **kriloth.incy@gmail.com**

---

*This document is provided in English. A French translation is available on request.*
