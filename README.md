<p align="center">
  <a href="https://ag.tavardt.com/">
    <img src="https://ag.tavardt.com/assets/img/tavardt-banner.png" alt="TAVARDT" width="1024" />
  </a>
</p>

# Consent Mode v2 & GPC & CCPA/CPRA Framework (`@tavardt-usa/consent-mode-v2-framework`)

[![CI](https://github.com/TAVARDT-USA/consent-mode-v2-gpc-framework/actions/workflows/ci.yml/badge.svg)](https://github.com/TAVARDT-USA/consent-mode-v2-gpc-framework/actions/workflows/ci.yml)
[![TAVARDT Web Validator](https://img.shields.io/badge/TAVARDT-Web%20Validator-1e00ff.svg)](https://tools.tavardt.com/consent-mode-v2-checker/)
[![Zero Dependencies](https://img.shields.io/badge/dependencies-0-brightgreen.svg)](package.json)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Global Privacy Control (GPC / navigator.globalPrivacyControl), California CCPA/CPRA, Colorado CPA, Connecticut CTDPA, and FTC Act Section 5 alignment: zero-dependency JavaScript runtime + **`npx` CLI Auditor** + **GitHub Action**.

## Local Regulatory Requirements

" + "
".join(f"* {it}" for it in r['checklist_items']) + "

* **Automatic Global Privacy Control (GPC):** Detects `navigator.globalPrivacyControl === true` on initialization and enforces `denied` for `ad_storage`, `ad_user_data`, `ad_personalization`, and `personalization_storage` (`tavardt_gpc_enforced`), unless explicitly overridden with `{ forceExplicitOverride: true }`.

***

## 1. Audit your site in 5 seconds (CLI)

Zero cloning, zero dependencies:

```bash
npx @tavardt-usa/consent-mode-v2-framework https://ag.tavardt.com/
```

### Sample terminal output

```text
==============================================================
  TAVARDT: Consent Mode v2 & GPC & CCPA/CPRA Auditor
==============================================================
  Target:  https://ag.tavardt.com/
  Score:   [####################] 100/100 (Grade A+)
  Status:  COMPLIANT (>= 80)
--------------------------------------------------------------
  [OK]    consent default declaration present (+25 pts)
  [OK]    Execution order before GTM / gtag.js (+20 pts)
  [OK]    All 4 mandatory v2 signals set to "denied" (+25 pts)
  [OK]    ads_data_redaction & url_passthrough enabled (+10 pts)
  [OK]    No third-party pixels firing before consent (+15 pts)
  [OK]    GPC & CCPA/CPRA / Privacy notice reference detected (+5 pts)
--------------------------------------------------------------
  Web validator: https://tools.tavardt.com/consent-mode-v2-checker/
==============================================================
```

### CLI Options (CI/CD & reporting ready)

* `--markdown`: outputs a clean table ready for Pull Requests, Notion, or client reports.
* `--json`: structured output for automation and monitoring.
* `--strict`: exits with code `1` if score < `80` (fails non-compliant deploys).

***

## 2. GitHub Actions Automation (PR Gate)

Add to `.github/workflows/consent-audit.yml`:

```yaml
name: Consent Mode v2 Audit
on: [push, pull_request]

jobs:
  consent-audit:
    runs-on: ubuntu-latest
    steps:
      - uses: TAVARDT-USA/consent-mode-v2-gpc-framework@v1
        with:
          target: https://ag.tavardt.com/
          strict: 'true'
          format: 'markdown'
```

***

## 3. Runtime Setup in `<head>`

Load `consent-mode-v2.js` strictly **before** Google Tag Manager or `gtag.js`:

```html
<script src="consent-mode-v2.js"></script>
```

### Declarative blocking for third-party pixels (`Meta`, `TikTok`, `Hotjar`, etc.)

Third-party pixels without native Consent Mode support must use `type="text/plain"` and `data-tavardt-consent`:

```html
<script type="text/plain" data-tavardt-consent="marketing">
  fbq('init', 'YOUR_PIXEL_ID');
  fbq('track', 'PageView');
</script>
```

### Browser / npm API (auto-persistence & TypeScript)

```javascript
window.tavardtUpdateConsent({
  marketing: true,
  analytics: true,
  preferences: false
});

const current = window.tavardtGetConsent();
window.tavardtResetConsent();
```

Or via npm / bundler (includes `index.d.ts`):

```bash
npm install @tavardt-usa/consent-mode-v2-framework
```

```ts
import TAVARDTConsent from '@tavardt-usa/consent-mode-v2-framework';

TAVARDTConsent.updateConsent({ marketing: true, analytics: true, preferences: false });
```

***

## 4. Automated Tests

```bash
npm test
```

***

## 5. Frequently Asked Questions (US Legal & Technical FAQ)

### 1. How does the runtime handle Global Privacy Control (GPC) under CCPA/CPRA, CPA, and CTDPA?

On `init()`, it checks `navigator.globalPrivacyControl === true`. When active, it overrides any stored marketing preference, sets `ad_storage`, `ad_user_data`, `ad_personalization`, and `personalization_storage` to `denied`, and logs `tavardt_gpc_enforced` to the `dataLayer`.

### 2. What happens if `tavardtUpdateConsent({ marketing: true })` is called while GPC is enabled?

By default, `updateConsent()` still honors the browser GPC signal and keeps marketing signals `denied`. Only an explicit user opt-in flow passing `{ forceExplicitOverride: true }` can override GPC.

### 3. Does this replace the "Your Privacy Choices" / "Do Not Sell or Share" link?

No. State laws like CCPA/CPRA still require an accessible opt-out link in your footer/banner; wiring that link to `window.tavardtResetConsent()` immediately stops ad-sharing signals.

### 4. How are third-party ad pixels prevented from firing when GPC or opt-out is active?

Wrap Meta, TikTok, or LinkedIn scripts with `type="text/plain" data-tavardt-consent="marketing"` so they never execute unless marketing consent is explicitly granted and not blocked by GPC.

### 5. How can US teams audit production pages in CI/CD?

Run `npx @tavardt-usa/consent-mode-v2-framework https://your-site.com --strict` or use the GitHub Action to detect misordered GTM tags, missing v2 signals, or unblocked pixels.

***

## Useful Links

* **Free Web Validator (Browser):** https://tools.tavardt.com/consent-mode-v2-checker/
* **Corporate Portal:** https://ag.tavardt.com/
* **Technical Checklist:** [checklist.md](checklist.md)
* **Technical Contact:** https://ag.tavardt.com/contact/

***

## License

Distributed under the MIT License. See [LICENSE](LICENSE).

© 2027 TAVARDT. All rights reserved.
