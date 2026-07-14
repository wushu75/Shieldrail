# Shieldrail

**Scan it locally before it reaches the AI.**

A free, privacy-first Chrome extension that catches emails, API keys, passwords, and other sensitive data before you paste them into ChatGPT, Claude, Gemini, or Perplexity.

[Install from Chrome Web Store](#) · [Report a bug](../../issues) · [Privacy Policy](https://www.shieldrail.app/#privacy-policy)

</div>

---

## Why Shieldrail

It's easy to paste a support ticket, a config file, or a code snippet into an AI chat without noticing it contains a customer's phone number, a live API key, or a password. Shieldrail scans your text **entirely inside your browser** and flags that kind of content before you hit send — no server, no account, no data ever leaves your device.

## Features

- **Local-only detection** — every scan runs as in-browser pattern matching. There is no backend; there is nothing to breach.
- **Pre-submit warning** — on ChatGPT, Claude, Gemini, and Perplexity, Shieldrail intercepts Enter/Send when it spots something sensitive and lets you redact, copy, or send anyway.
- **One-click redaction preview** — see exactly what gets flagged and what the redacted version looks like before you act on it.
- **Custom watchlist** — add your own words or phrases (project codenames, client names, internal IDs) in Settings.
- **Share/export with attribution** — copy a redacted version with an optional "Protected by Shieldrail" note.
- **Right-click redact** — select any text on any page and redact + copy it via the context menu.
- **Free forever for individuals** — no trial, no paywalled features, no account.

## What it detects

| Category | Examples |
|---|---|
| Emails | `name@example.com` |
| Phone numbers | `(415) 555-2671` |
| Credit card numbers | Luhn-checksum validated to reduce false positives |
| Social Security numbers | US format `123-45-6789` |
| API keys & tokens | AWS, GitHub, Stripe, Slack, Google, JWTs, private key blocks |
| Passwords & secrets | `password: ...`, `api_key=...`, etc. |
| IP addresses | IPv4 |
| Custom watchlist | Anything you add in Settings |



## Installation

### From the Chrome Web Store (recommended)
1. [Install Shieldrail](#) from the Chrome Web Store.
2. Pin the icon to your toolbar for quick access.

### From source (for development or testing)
1. Clone this repo:
   ```bash
   git clone https://github.com/<your-org>/shieldrail.git
   ```
2. Open `chrome://extensions` in Chrome.
3. Enable **Developer mode** (top-right toggle).
4. Click **Load unpacked** and select the cloned `shieldrail` folder.
5. The Shieldrail icon should appear in your toolbar.

## How it works

```
Popup / AI site composer
        │
        ▼
  detect.js  ──  local regex + checksum rules
        │            (emails, phones, cards, SSNs,
        │             API keys, passwords, IPs,
        │             custom watchlist)
        ▼
  Findings + redacted preview
        │
        ├── Redact in place (composer text is replaced)
        ├── Copy protected version (+ optional attribution)
        └── Send anyway (user's explicit choice)
```

All of the above happens in `detect.js`, which is loaded by both the popup and the content script — there's a single shared detection engine, no duplicated logic, and no network calls anywhere in the codebase.


## Supported sites

The live pre-submit warning currently runs on:
- `chat.openai.com` / `chatgpt.com`
- `claude.ai`
- `gemini.google.com`
- `perplexity.ai` / `www.perplexity.ai`

The popup scanner and right-click redact work anywhere, since they don't depend on a specific site's DOM.

> Because AI chat UIs change their markup fairly often, the send-button detection is heuristic (Enter-key + "send"-like buttons) rather than site-specific selectors. If it stops catching a submit action on a given site, please [open an issue](../../issues) with the site and date — that's the fastest way to get it fixed.

## Privacy

Shieldrail has no backend. Full details are in the [Privacy Policy](https://www.shieldrail.app/#privacy-policy), but in short:
- Nothing you scan is ever transmitted, logged, or stored outside your device.
- Settings and your custom watchlist are stored only in `chrome.storage.local`.
- No account, no analytics, no tracking.

## Contributing

Issues and pull requests are welcome. A few areas that could use help:
- Additional detection patterns (more API key formats, more locales for phone/ID numbers)
- Site-specific submit-button selectors for more reliable interception
- Localization of the popup/options UI

Please open an issue before starting significant work so we can align on approach.

## License

[MIT](LICENSE)
