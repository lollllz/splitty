# Splitty for Android

Fast, offline-first bill & receipt splitter and personal spending tracker for Android — featuring on-device OCR receipt scanning, automatic bank alert tracking, minimum-transfer debt simplification, DuitNow/bank QR settle-up, 11 languages (including Arabic RTL), 16 currencies, and real-time multi-phone room sync.

---

<p align="center">
  <img src="assets/splitty-icon.svg" alt="Splitty App Icon" width="112" height="112" />
</p>

## Download

- **Latest Release:** [**Download `Splitty-v1.1.0.apk`**](https://github.com/lollllz/splitty/releases/latest) *(21 MB signed release • ARM64 & ARMv7)*
- **Requirements:** Android 8.0+ (API 26 or higher)

### Quick Install Steps
1. Open the [**Latest Release**](https://github.com/lollllz/splitty/releases/latest) page and tap **`Splitty-v1.1.0.apk`**.
2. Open the downloaded `.apk` file on your Android phone.
3. If prompted, tap **Allow from this source** (required once for APKs outside Google Play) and tap **Install**.

---

## Highlights
- **Built for Every Bill & Culture:** Split dining bills, house rent, group trips, events, office lunches, or everyday IOUs across 16 global currencies, 11 languages (including Arabic RTL), and adaptive layouts for phones, tablets, and foldables.
- **Monthly Spending Tracker (100% On-Device):** Set a monthly budget and auto-track spending via bank & Gmail notifications, bank SMS alerts, optional Google Gmail read-only sync (with explicit disclosure, RAM-only token, and one-tap revoke), or manual entry. OTP/TAC alerts and incoming credits are ignored automatically.
- **Snap & Tap Receipt OCR:** Scan printed receipts via camera or gallery on-device with automatic item extraction, proportional tax/service/discount allocation, and live printed-total reconciliation.
- **Zero-Friction Room Sharing:** Share rooms via magic link or room code with real-time multi-phone Cloud Firestore sync and optional 4-digit member PIN lock.
- **One-Tap Settle Up:** Minimum-transfer greedy debt simplification paired with DuitNow / bank QR cards and localized WhatsApp summaries.
- **Privacy & Low-RAM Optimization:** Salted PBKDF2 `v3:` PIN hashing, TLS system-CA enforcement, optional screenshot blocking (`FLAG_SECURE`), R8-minified footprint (~21 MB), and live Low-Memory Guard diagnostics.
- **Audit Transparency:** Append-only activity log with Before/After diffs plus CSV and printable PDF exports.

---

## Support & Community Goals

All core features in Splitty are free with no paywalls. Voluntary community support helps fund small infrastructure milestones to make Splitty easier to install and share:

| Milestone | Target | Purpose |
| :--- | :--- | :--- |
| **Google Play Rollout Fund** | **~RM 115 / \$25** | One-time Google Play Console developer registration to publish Splitty directly on Google Play without manual APK sideloading. |
| **Cloud Database & Domain Fund** | **~RM 150 / \$35** | Covers Cloud Firestore sync scaling, `splitty.app` domain registration, and verified Android App Links for one-tap room links. |

You can chip in directly from the in-app **Support Splitty** DuitNow QR modal.

---

## License

Copyright (c) 2026 Ahmad Kamil Aizat Bin Abdul Halim. **All Rights Reserved.** See [`LICENSE`](LICENSE) for full terms.
