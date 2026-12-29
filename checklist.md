# US Multi-State Privacy & Global Privacy Control (GPC) Checklist

**Regulatory Framework:** Global Privacy Control (GPC / navigator.globalPrivacyControl), California CCPA/CPRA, Colorado CPA, Connecticut CTDPA, and FTC Act Section 5 alignment  
**Maintained by:** [TAVARDT United States](https://ag.tavardt.com/)

---

## Mandatory Technical & Legal Controls

* **Legally Binding GPC Recognition:** Automatically detect `navigator.globalPrivacyControl === true` on initialization and enforce `denied` for `ad_storage`, `ad_user_data`, `ad_personalization`, and `personalization_storage`.
* **CCPA/CPRA Opt-Out Link:** Provide a clear "Your Privacy Choices" / "Do Not Sell or Share My Personal Information" control.
* **Immediate Revocation:** Calling `tavardtResetConsent()` must immediately stop ad-sharing signals and clear persisted opt-in state.
* **Tag Sequencing & Redaction:** Enforce `ads_data_redaction` and `url_passthrough` before GTM/gtag.js loads.

---

## Online Diagnostic Tools

Validate your tag governance using TAVARDT diagnostics:

* [Consent Mode v2 & GPC & CCPA/CPRA Validator](https://tools.tavardt.com/consent-mode-v2-checker/)
* [TAVARDT United States Diagnostic Portal](https://tools.tavardt.com/)

---

## Specialized Advisory

For CCPA/CPRA, state privacy, and GPC compliance engineering in the United States, contact **[TAVARDT United States](https://ag.tavardt.com/contact/)**.
