# Local DevTools — 100% Client-Side Privacy & Debugging Utilities

[![License: MIT](https://img.shields.io/badge/License-MIT-10b981.svg)](./LICENSE)
[![Zero Uploads](https://img.shields.io/badge/Network-0%20Bytes%20Uploaded-38bdf8.svg)](https://headermock.dev/tools/)
[![No Dependencies](https://img.shields.io/badge/Dependencies-Zero-64748b.svg)](https://headermock.dev/tools/)

A tiny collection of **single-file, zero-dependency, 100% browser-side developer utilities** built for engineers who refuse to upload production `.har` files, API tokens, or billing screenshots to random third-party web servers.

Open Chrome/Edge DevTools → **Network** tab while using any tool below to verify **0 bytes leave your browser**.

**Live Hub:** https://headermock.dev/tools/

---

## Included Tools

| Tool | Live URL | Source File | What It Does |
| :--- | :--- | :--- | :--- |
| **HAR File Sanitizer** | https://headermock.dev/tools/har-sanitizer/ | [`tools/har-sanitizer/index.html`](./tools/har-sanitizer/index.html) | Drop any Chrome/Edge `.har` capture to strip `Authorization`, `Cookie`, `Set-Cookie`, Bearer JWTs, Stripe/OpenAI/GitHub key prefixes (`sk_live_`, `ghp_`, `xoxb-`, `whsec_`), sensitive URL params, and emails before sharing with Jira, vendor support, or LLMs. |
| **Local Screenshot Redactor** | https://headermock.dev/tools/blur-screenshot/ | [`tools/blur-screenshot/index.html`](./tools/blur-screenshot/index.html) | Press **Ctrl+V** (or drag & drop) to paste a screenshot straight from your clipboard, drag **Gaussian Blur**, **Pixelate**, or **Blackout** boxes on HTML5 Canvas, and copy/download lossless full-res PNG with zero watermarks. |
| **cURL to Mock & Headers** | https://headermock.dev/tools/curl-to-mock/ | [`tools/curl-to-mock/index.html`](./tools/curl-to-mock/index.html) | Paste Chrome DevTools **"Copy as cURL"** commands to extract HTTP headers, optionally redact auth/cookie secrets, and export ready-to-import HeaderMock/ModHeader JSON profiles or clean `fetch()` code. |

![Local Screenshot Redactor Preview](./docs/blur-tool-preview.png)

---

## Run Completely Offline

Because every tool is a single self-contained HTML file with zero external CDN scripts or build steps, you can also run them directly from your local disk:

```bash
git clone https://github.com/weimingnwm123-ux/local-devtools.git
cd local-devtools
# Open any tool directly in your browser (or serve with any static server)
npx serve .
```

## Security & Privacy Guarantee

- **No backend server** — static HTML/JS only.
- **No analytics, no cookies, no login** — zero third-party SDKs.
- **Auditable in 60 seconds** — each tool lives in a single readable `index.html` file.

---

## Related Local-First Browser Extensions

If you want these workflows built directly into Chrome & Microsoft Edge without opening a separate tab:

- **[HeaderMock](https://headermock.dev/)** ([Chrome Web Store](https://chromewebstore.google.com/detail/fgjdcpipckidknaakbofndpenomhdkbb) · [Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/goeiomjheegnnlamhnedighdjgaldkbd)) — 100% local, zero-telemetry HTTP header modifier, URL redirector, 1-click ModHeader JSON importer, and REST/GraphQL API mocker.
- **[ReelDock](https://headermock.dev/reeldock/)** ([Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/kdomkejmmebgadboefggmkbhkofejgcf)) — 100% local screen recorder with no 5-minute limit, 1-click live DOM privacy blur (emails/API keys/revenue), smooth click Auto-Zoom, and automatic `repro.md` bug reports.

## Contributing

Found a new secret token prefix (e.g., AWS, Anthropic, Slack, Linear, Vercel) that the HAR Sanitizer should catch? PRs and Issues are welcome!
