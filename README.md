<p align="left">
  <img src="./icons/icon-128.png" alt="HIPAA Shield" width="96" height="96" />
</p>

# HIPAA Shield

A Chromium browser extension that warns when text matching a Protected Health Information (PHI) pattern is typed or pasted into a form field — especially **AI chat interfaces like ChatGPT, Claude, Gemini, Copilot, and Perplexity**.

**100% client-side. No network calls. Ever.**

**License:** [MIT](./LICENSE) — free to use, modify, redistribute, and inspect the source.

Built by [Patient Protect](https://patient-protect.com). Landing page + install guide: [patient-protect.com/hipaa-shield](https://patient-protect.com/hipaa-shield). Install from the [Chrome Web Store](https://chromewebstore.google.com/detail/hipaa-shield-%E2%80%94-phi-detect/fmfdfhinnfakogpjajhkmgkdgibobhee).

## Why this exists

Healthcare staff increasingly paste patient notes into consumer AI tools to summarize, rewrite, or draft from. Do not assume a tool or plan is covered by a Business Associate Agreement — verify the vendor, the product and the plan before entering patient information. Terms differ between a free tier, a paid seat and an enterprise agreement, and they change.

The browser is where that decision gets made, so that is where the prompt to think about it belongs.

**A detection is not a finding.** What the extension reports is that text matched a pattern. Whether the text is PHI, whether sending it would be an impermissible disclosure under [the Privacy Rule](https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164#subpart-E), and whether any resulting event is a reportable breach under [45 CFR 164.402](https://www.ecfr.gov/current/title-45/section-164.402) are separate questions, answered afterwards by the regulated entity — not by this extension. A pattern match is not a HIPAA violation and is not a reportable breach.

## What it detects

| Rule | Default | Severity | Pattern |
|---|---|---|---|
| Social Security Number | on | high | Standard SSN format with format validation |
| Date of birth | on | high | MM/DD/YYYY 1900–2099 |
| Credit card number | on | high | Visa/MC/Amex/Discover + Luhn check |
| Medical Record Number | on | high | MRN-prefixed identifiers |
| ICD-10 diagnosis code | on | low | Standard ICD-10 format |
| Phone number | off | medium | Standard US phone formats |
| Email address | off | medium | Standard email |
| Diagnosis terms | off | low | Clinical keyword patterns |

Each rule is toggleable in the extension popup. Some are off by default to keep noise low; turn them on if your workflow needs them.

## What it does *not* do

- No telemetry. The extension never makes a network request.
- No data leaves your browser, ever — including matched content, page URLs, or usage stats.
- No identification of individual practices, users, or workflows.
- No keystroke logging (only detection on existing text).
- No analytics, ads, or upsell.
- No detection history. There is no log, no counter, and no record of what was matched or where.
- The only thing stored is your rule toggles, under a single `enabledRules` key in `chrome.storage.local`. It stays on the device, is not synced, and persists until you uninstall.

Verify by reading [`src/content-script.js`](./src/content-script.js) — it's under 250 lines.

## Install

Published version: **0.1.0** ([manifest](./manifest.json)).

**From the Chrome Web Store** — [HIPAA Shield — PHI Detection for Browsers](https://chromewebstore.google.com/detail/hipaa-shield-%E2%80%94-phi-detect/fmfdfhinnfakogpjajhkmgkdgibobhee).

**From source (developer mode)**, to run a fork or audit a build yourself:

1. Clone or download this repo
2. Open Chrome → `chrome://extensions`
3. Enable **Developer mode** (top right)
4. Click **Load unpacked**
5. Select this repo's root folder
6. The extension is now active on all sites

Works on Chrome, Edge, Brave, Arc, and other Chromium-based browsers. (Firefox version planned — Manifest V3 conversion in progress.)

## How it works

The content script matches `<all_urls>`, so it runs on every page you visit and Chrome warns you accordingly at install. On each page it attaches input listeners to the fields it supports and inspects their contents locally:

- `<textarea>` elements
- `<input>` elements of type `text`, `search`, `url`, `tel`, `email` and **`password`**
- any `contenteditable` region

Password inputs are included deliberately: an identifier pasted into the wrong box is exactly the case worth catching. Everything read from any field is compared against the enabled rules in memory and then discarded. It is never transmitted, stored, or logged — see [What it does *not* do](#what-it-does-not-do).

When text matches one of the enabled regex rules (with Luhn validation on credit cards), a banner appears immediately above the input warning the user. The banner is dismissible per-input.

Architecture:

```
hipaa-shield/
├── manifest.json              # Manifest V3 spec
├── src/
│   ├── content-script.js      # Detection + UI injection
│   ├── content-script.css     # Banner styles (scoped)
│   ├── service-worker.js      # Background — initializes defaults
│   ├── popup.html             # Settings panel
│   ├── popup.js               # Settings logic
│   └── popup.css              # Settings styles
├── icons/                     # 16/48/128 PNG icons
└── README.md / LICENSE / PRIVACY.md
```

## Limitations (be honest)

- **False positives happen.** A real US phone number that's actually a customer service line for an unrelated service still trips the phone rule. That's why phone/email are off by default.
- **False negatives happen.** A patient name without identifiers is PHI under HIPAA but is essentially undetectable via regex without false-positive flood. Names are deliberately excluded.
- **No EHR / portal whitelisting yet.** A future version will recognize known healthcare-compliant input fields (Epic, Athena, etc.) and suppress warnings inside them.
- **Pure-regex detection, no ML.** Smart enough to be useful, not smart enough to replace policy and training.

The extension is a **net** for the casual leaks — it's not a substitute for workforce training, a written AI-use policy, or platform-level DLP.

## What problem this actually solves

A medical assistant pastes a chart note into ChatGPT to summarize. They didn't think of it as a disclosure. The banner appears: "HIPAA Shield: possible PHI detected — Date of birth, Social Security Number." The MA stops and checks whether that tool is one the practice has cleared.

That's the intervention: a prompt to think, at the moment of the choice rather than in retrospect during an audit. What happens next is the practice's call, and if an event does warrant review, that review happens outside the extension.

## License

MIT — see [LICENSE](./LICENSE).

The code is free to use, modify, redistribute, and fork. Forks improving detection accuracy or adding healthcare-platform whitelisting are welcome.

## Companion resources

- [HIPAA Shield landing page](https://patient-protect.com/hipaa-shield) — features, FAQ, hosted privacy policy
- [Patient Protect HIPAA Toolkit](https://github.com/patient-protect/hipaa-toolkit) — open reference data (glossary, acronyms, identifiers, state laws, templates)
- [Patient Protect](https://patient-protect.com) — the HIPAA compliance platform for independent practices
- [Patient Protect free tools](https://patient-protect.com/free-tools) — 20+ free HIPAA resources
- [Is ChatGPT HIPAA compliant?](https://patient-protect.com/post/is-chatgpt-hipaa-compliant-ai-patient-data-risk) — the context

## Contributing

PRs welcome. High-value contributions:
- Additional detection rules (especially specialty-specific identifiers)
- Healthcare-platform whitelists
- Firefox Manifest V3 port
- Internationalization (non-US patterns)

## Privacy policy

- In this repo: [PRIVACY.md](./PRIVACY.md)
- Hosted version: [patient-protect.com/hipaa-shield/privacy](https://patient-protect.com/hipaa-shield/privacy)

Summary: nothing leaves your browser, ever.
