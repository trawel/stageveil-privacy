# StageVeil — Privacy Policy

**Effective Date:** December 2026  
**Product:** StageVeil — Blur Screen & Demo Mode (Chrome, Microsoft Edge, Firefox)

## 1. Zero Data Collection Guarantee
StageVeil is engineered on a **100% Local Masking / Zero-Telemetry** architecture:
- **We do NOT collect, transmit, store, sell, or share** your browsing history, webpage contents, masked text, screenshots, NDA keywords, or personal information.
- All PII detection (emails, currency amounts, phone numbers, IBANs, Luhn credit cards, API keys, custom NDA keywords), Smart Demo Swap text replacement, element blurring/redaction, Tab Disguise, and PNG screenshot downloads run **entirely locally inside your browser**.
- We do **not** use Google Analytics, Mixpanel, Sentry, advertising SDKs, or any third-party telemetry scripts.

## 2. Permissions Explained
StageVeil uses minimal permissions so it never asks for blanket access to all websites upon installation:
- **`activeTab` & `scripting`:** Allows StageVeil to mask elements, swap demo data, disguise the tab title/favicon, or capture a local masked PNG *only* on the single tab you are actively viewing, and *only* after you click the StageVeil icon or press a shortcut (`Alt+Shift+B`, `Alt+Shift+D`, `Alt+Shift+P`).
- **`storage`:** Saves your local preferences (blur strength, demo scale, NDA keywords, per-site rules, and cached license status) strictly inside your browser's local storage (`chrome.storage.local`).
- **`alarms`:** Periodically checks cached Pro license validity once every 24 hours.
- **Optional Single-Site Host Permissions (Opt-in Only):** If you upgrade to Pro and explicitly toggle *"Auto-protect"* for a specific website (e.g., `dashboard.stripe.com`), your browser will ask for permission for **that single domain only**. You can revoke it at any time with one click from the Rules tab.

## 3. Pro License Verification (Polar.sh)
If you choose to purchase StageVeil Pro:
- Payments, billing, invoices, and global tax handling are processed securely by **Polar.sh** (our Merchant of Record). We never see or store your credit card details.
- When you paste a license key and click **Activate Pro**, StageVeil sends a request to our stateless Ed25519 license verification proxy (`https://stageveil-license-verifier.matra-extensions.workers.dev`) — which forwards to Polar's Customer Portal API (`https://api.polar.sh/v1/customer-portal/license-keys/activate`) — containing **only** your license key and a static `"StageVeil"` label (no browser fingerprint, OS details, or email address).
- While Pro is active, StageVeil periodically re-validates the key (`/validate`) on browser startup and every 24 hours (with a 72-hour offline grace window for Annual plans and 7-day offline grace window for Lifetime keys), and notifies Polar (`/deactivate`) if you deactivate your seat.
- Only minimal license metadata (key, activation ID, expiry, and signed Ed25519 validity token — never your email address) is stored strictly locally in `chrome.storage.local`. No webpage content or browsing data is ever transmitted.

## 4. Contact
For privacy questions or support, contact: `matra.extensions@proton.me`.
