# FajrClub — Public Showcase, Landing Page & App Store Compliance Hub

**Wake up for Fajr. Lock in for Ramadan.**  
*A privacy-first, native iOS 26/27 Fajr alarm, zero-tracking local prayer utility, Ramadan Live Activity companion, and 5 AM MSA accountability club — launching January 2027 ahead of Ramadan 2027 (Monday, February 8, 2027).*

[![Live Website](https://img.shields.io/badge/GitHub%20Pages-Live%20Site-E5A952?style=flat-square&logo=github)](https://fayadhkader-design.github.io/FajrClub-Web/)
[![Platform](https://img.shields.io/badge/iOS-26%20%2F%2027%20Native%20SwiftUI-090C12?style=flat-square&logo=apple)](https://fayadhkader-design.github.io/FajrClub-Web/)
[![Privacy](https://img.shields.io/badge/GPS%20Uploads-0%20Bytes%20(On--Device)-34D399?style=flat-square)](https://fayadhkader-design.github.io/FajrClub-Web/privacy.html)
[![Zero Dependencies](https://img.shields.io/badge/Web%20Stack-Pure%20HTML5%20%2B%20CSS3-151C2A?style=flat-square)](#repository-structure)

> **Source Code Visibility Note:** The commercial native SwiftUI iOS application codebase lives in a **private repository** (`fayadhkader-design/fajrclub`). This public repository serves as the engineering architecture showcase, official marketing landing page, and Apple App Store compliance hub (Privacy Policy, Terms of Use / EULA, and Support & FAQ) deployed via GitHub Pages.

---

## Live Pages (GitHub Pages)

| Surface | Live URL | Purpose |
| :--- | :--- | :--- |
| **Landing Page** | [`https://fayadhkader-design.github.io/FajrClub-Web/`](https://fayadhkader-design.github.io/FajrClub-Web/) | Product overview, Silent-Mode `AlarmKit` flow, Anti-Pay-to-Pray pledge, and Ramadan 2027 MSA Challenge |
| **Privacy Policy** | [`https://fayadhkader-design.github.io/FajrClub-Web/privacy.html`](https://fayadhkader-design.github.io/FajrClub-Web/privacy.html) | App Store Guideline 5.1.1 & 3.1.2(c) compliant local-first privacy disclosures & in-app deletion guide |
| **Terms of Use (EULA)** | [`https://fayadhkader-design.github.io/FajrClub-Web/terms.html`](https://fayadhkader-design.github.io/FajrClub-Web/terms.html) | Auto-renewable subscription rules (Weekly/Annual), 7-day free trial billing, Lifetime IAP, & Apple EULA terms |
| **Support & FAQ** | [`https://fayadhkader-design.github.io/FajrClub-Web/support.html`](https://fayadhkader-design.github.io/FajrClub-Web/support.html) | `AlarmKit` troubleshooting, calculation methods (ISNA/MWL/Umm al-Qura/Egyptian/Hanafi), billing, & MSA partnerships |

---

## Why We Built FajrClub

Most mainstream prayer apps suffer from two compounding trust and utility failures:

1. **Ad-bloated, location-harvesting monetization:** Popular prayer utilities routinely embed intrusive ad SDKs, sell user GPS telemetry to third-party data brokers, or gate basic worship features behind dark-pattern paywalls.
2. **Broken 5 AM reliability on modern iOS:** Standard notification alerts fail silently under iOS Sleep Focus or the hardware mute switch, while default alarms get swiped off half-asleep in two seconds—causing chronic Fajr oversleeping right as Ramadan 2027 approaches.

**FajrClub solves both with native iOS 26/27 engineering and an explicit Anti-Pay-to-Pray contract:** core local prayer times, Qibla compass, and basic Silent-Mode Fajr alarms remain free forever, with zero ad SDKs and zero GPS uploads.

---

## Native iOS 26 / 27 System Architecture

FajrClub enforces a strict boundary between **100% On-Device Privacy Surfaces** (location math, alarms, local history, and v1.1 Screen Time shielding) and **Minimal Opt-In Cloud & Billing Surfaces** (private 6-character MSA clubs and anonymous StoreKit entitlements).

```mermaid
flowchart TB
    subgraph Device["iPhone — 100% On-Device Privacy Boundary (Zero GPS Uploads)"]
        UI["SwiftUI App Shell (iOS 26 / 27)"]
        Loc["CoreLocation / Manual City"] --> Adhan["Adhan-Swift Astronomical Engine"]
        Adhan --> Store["SwiftData Local Persistence"]
        Adhan --> Alarm["AlarmKit Silent-Mode Fajr Engine"]
        Alarm --> Intent["Wake Mission App Intent + 30s Re-Ring Failsafe"]
        Adhan --> LiveAct["ActivityKit + WidgetKit (Dynamic Island Suhoor/Iftar)"]
        FC["FamilyControls + ManagedSettings (v1.1 Salah Focus Shield)"]
        UI --> Adhan
        UI --> Alarm
        UI --> LiveAct
        UI --> Store
        UI -. "Opaque ApplicationToken only" .-> FC
    end

    subgraph Cloud["Minimal Opt-In Cloud & Billing Boundary"]
        Supa["Supabase (Opt-In 6-Char MSA & Friend Streak Clubs)"]
        Pay["Apple StoreKit 2 + RevenueCat + Superwall"]
    end

    UI -. "Opt-in only: Anon ID, Display Name, Daily Check-In" .-> Supa
    UI -. "Anonymous Entitlement ID + Optional affiliate_code" .-> Pay
```

---

## Key Engineering & Product Decisions

- **True Silent-Mode Wake-Up (`AlarmKit`):** Uses Apple's iOS 26 `AlarmKit` API to break through Silent Mode and Sleep Focus natively without fragile background-audio workarounds. Respecting Apple's mandatory Lock Screen Stop button, FajrClub pairs a custom Lock Screen App Intent wake mission with an automated **30-second re-ring failsafe** if dismissed prematurely.
- **Zero-Tracking Astronomical Math (`Adhan-Swift`):** Every prayer window (ISNA, MWL, Umm al-Qura, Egyptian, Karachi, Moonsighting Committee, plus Shafi'i/Hanafi Asr and high-latitude rules) and Qibla heading computes strictly in local device memory—even in Airplane Mode.
- **Decoupled `FamilyControls` v1.1 Release Path:** Apple's `com.apple.developer.family-controls` Distribution entitlement is submitted across all extension bundle IDs on Day 1, while Salah Focus Shield ships cleanly in **v1.1** so entitlement review timelines never jeopardize the January 2027 pre-Ramadan launch window.
- **Lean `Supabase` Join Codes over `SwiftData` / `CKShare`:** Instead of fighting unsupported native `SwiftData` shared CloudKit zones, MSA campus challenges use lightweight 6-character join codes backed by Supabase Row-Level Security—storing zero GPS data and zero phonebook contacts.
- **Transparent Monetization & Campus Distribution:** Core prayer utility is free forever; optional Pro tiers (`$3.99/wk` Ramadan Pass, `$29.99/yr` w/ 7-day trial, `$59.99` Lifetime) run through `StoreKit 2`, `RevenueCat`, and `Superwall`, supporting typed `affiliate_code` attribution so campus MSAs receive a **20% partner revenue share** toward Ramadan Iftar funds.
- **Zero-Dependency Compliance Web Hub:** This public site is built in pure semantic HTML5 + modern CSS3 (`< 70 KB` total, zero `node_modules`, zero external analytics or third-party font beacons) for instant GitHub Pages deployment and frictionless App Store Review compliance (Guidelines 3.1.2(c) & 5.1.1).

---

## Repository Structure

```text
FajrClub-Web/
├── index.html      # Dark-dawn editorial landing page & interactive-grade iOS 26 preview
├── styles.css      # Shared responsive, WCAG AA+ mobile-first stylesheet (zero dependencies)
├── privacy.html    # App Store Guideline 5.1.1 & 3.1.2(c) Privacy Policy + data deletion guide
├── terms.html      # Apple-compliant Terms of Use / EULA (auto-renewals, trials, disclaimers)
├── support.html    # App Store Support & FAQ (AlarmKit, prayer methods, billing, MSA partners)
└── README.md       # Public architecture showcase & deployment documentation
```

---

## Pre-App-Store-Submission TODOs

Before submitting the FajrClub v1 binary in App Store Connect:

- [ ] **Verify Contact Email:** All pages currently reference the clean placeholder `support@fajrclub.app`. If routing support to a different inbox before domain DNS setup, update `support@fajrclub.app` across `index.html`, `privacy.html`, `terms.html`, and `support.html`.
- [ ] **Wire In-App Legal Links (Guideline 3.1.2(c)):** Link the live GitHub Pages URLs for `privacy.html` and `terms.html` directly inside the Superwall paywall footer and App Store Connect metadata.
- [ ] **Optional Custom Domain:** When ready to bind `fajrclub.app`, add a `CNAME` file to this repository and configure GitHub Pages HTTPS enforcement.
- [ ] **Post-Launch Media:** Swap in live TestFlight / App Store screenshots and an App Store download badge once the January 2027 build clears review.
