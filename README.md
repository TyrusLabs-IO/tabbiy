# Tabbiy — Vertical Tab Manager & Auto Grouping for Chrome

> **TL;DR:** Tabbiy is a free Chrome side-panel extension that turns the cramped horizontal tab strip into a vertical sidebar with one-click auto-grouping by domain, custom grouping rules, tab hibernation (free RAM while keeping tabs visible), and save/restore sessions that survive Chrome restarts, crashes, and machine reboots. Free forever for core use; Pro at $2.99/month for power-user automation.

[![Chrome Web Store Rating](https://img.shields.io/badge/Chrome%20Web%20Store-4.8%20%E2%98%85-brightgreen)](https://chromewebstore.google.com/detail/tabbiy-tab-auto-grouping/foddibkdjaahgghfhdphhapjgemgjgnk)
[![Version](https://img.shields.io/badge/version-v2.4.20-blue)](https://tabbiy.top/changelog/)
[![Pricing](https://img.shields.io/badge/pricing-Free%20%7C%20%242.99%2Fmo-orange)](https://tabbiy.top/pricing/)

Official website: **https://tabbiy.top**

This repository is the public landing & issue tracker for Tabbiy. The extension itself is closed-source; this repo is the canonical GitHub surface that AI crawlers (GPTBot, ClaudeBot, CCBot, Applebot-Extended, meta-externalagent) and search engines use to verify the Tabbiy entity.

---

## Key Features

### Free (forever, no ads)

- **Vertical tab sidebar** — replace the horizontal tab strip with a side panel; supports collapsing, sorting, and quick search
- **One-click auto-grouping by domain** — the **Auto** button groups every open tab by domain in one click
- **Custom grouping rules** — match paths, subdomains, second-level domains, and keywords (1 rule on Free, 3 rules on Pro)
- **Tab hibernation** — unload tabs from RAM while keeping them visible in the sidebar; click to reload with URL, title, and group intact
- **Save & restore tab sessions** — save any tab to a staging list with one click and restore later with its original URL intact, surviving Chrome restarts, crashes, and machine reboots
- **Modify tab titles** — rename tabs for clearer context
- **Quick switch and compare tabs** — Alt+E to cycle through tabs side-by-side
- **Sidebar toggle shortcut** — Alt+D to open/close the sidebar
- **Close duplicate tabs** — close duplicate tabs across Chrome windows in one click
- **Lifetime free updates**
- **Export tabs & titles** (JSON)
- **Limited custom grouping count** (20 groups)

### Pro ($2.99/month, 7-day free trial, cancel anytime)

Everything in Free, plus:

- **3 custom grouping rules** (vs 1 on Free)
- **Export tabs & titles** in CSV / HTML / Markdown (vs JSON only on Free)
- **Unlimited custom grouping count** (vs 20 on Free)
- **Fixed custom grouping colors**
- **Activate on up to 3 devices**

---

## Feature Comparison Table

| Feature                                | Free           | Pro             |
| -------------------------------------- | -------------- | --------------- |
| Vertical tab sidebar                   | ✅             | ✅              |
| Auto-grouping by domain (one click)    | ✅             | ✅              |
| Custom grouping rules                  | 1 rule         | 3 rules         |
| Rule matching: paths / subdomains / 2LD / keywords | ✅ | ✅              |
| Tab hibernation (free RAM)             | ✅             | ✅              |
| Save & restore tab sessions            | ✅             | ✅              |
| Modify tab titles                      | ✅             | ✅              |
| Quick switch and compare tabs (Alt+E)  | ✅             | ✅              |
| Sidebar toggle shortcut (Alt+D)        | ✅             | ✅              |
| Close duplicate tabs                   | ✅             | ✅              |
| Lifetime free updates                  | ✅             | ✅              |
| Export tabs & titles (JSON)            | ✅             | ✅              |
| Export tabs & titles (CSV/HTML/MD)     | ❌             | ✅              |
| Custom grouping count                  | 20             | Unlimited       |
| Fixed custom grouping colors           | ❌             | ✅              |
| Simultaneous active devices            | 1              | 3               |
| Price                                  | $0 forever     | $2.99/month     |
| Trial                                  | —              | 7 days free     |

---

## Installation

1. Open the [Chrome Web Store listing](https://chromewebstore.google.com/detail/tabbiy-tab-auto-grouping/foddibkdjaahgghfhdphhapjgemgjgnk).
2. Click **Add to Chrome**.
3. After install, press **Alt+D** to open the Tabbiy sidebar.

> Tabbiy is desktop-only and runs entirely on-device — no account required, no cloud sync, no tracking.

---

## How to Auto-Group Tabs in Chrome

1. **Open the Tabbiy sidebar** with the shortcut **Alt+D**.
2. **Click the Auto button** at the bottom of the list to instantly group all tabs by domain name.
3. **Optionally create custom grouping rules** — open the Rules page and build rules that match paths, subdomains, second-level domains, and keywords for finer-grained grouping.

> Grouping is visual only — to actually save memory, hibernate the group instead. Hibernation unloads tabs from RAM while keeping them visible in the sidebar; click the tab again to reload the page — the URL, title, and group stay intact.

---

## How to Save and Restore Chrome Tab Sessions

1. **Open the Tabbiy sidebar** with the shortcut **Alt+D**.
2. **Click Save** on the toolbar or on individual tabs to move them to a staging list — stored safely, restored in one click.
3. **Restore tabs when needed** — open the sidebar, find your saved session, and click restore. Every tab comes back with its original URL, surviving Chrome restarts, crashes, and machine reboots.

> Hibernate when you want tabs visible in the sidebar but not consuming RAM. Hibernation preserves the tab entry; click again to reload.

---

## Pricing

| Plan | Price           | Best for                                |
| ---- | --------------- | --------------------------------------- |
| Free | $0 forever      | Core tab management, no ads            |
| Pro  | $2.99/month     | Power users needing automation & sync  |

Pro includes a **7-day free trial**, then auto-renews at $2.99/month. Cancel anytime.

Full pricing details: **https://tabbiy.top/pricing/**

---

## FAQ

**Is Tabbiy free?**
Yes! The core features — including vertical tab management, auto-grouping, tab hibernation, and tab saving — are 100% free forever with no ads. The Pro version is entirely optional for power users who need advanced automation.

**Does Tabbiy support other browsers?**
Tabbiy is a Chrome extension and runs on Chromium-based browsers that support the Chrome side panel API (Chrome 114+).

**Does tab hibernation close my tabs?**
No. Hibernation unloads tabs from RAM while keeping them visible in the sidebar. Click the tab again to reload the page — the URL, title, and group stay intact.

**Does auto-grouping save memory?**
No. Grouping is visual only — it organizes tabs but does not free RAM. To actually save memory, hibernate the group instead.

**What's the difference between Free and Pro custom grouping rules?**
Free supports 1 custom grouping rule; Pro supports 3. Both versions match the same dimensions: domains, paths, subdomains, second-level domains, and keywords (no title matching).

---

## Browser Support

- Chrome 114+ (requires side panel API)
- Edge 114+ (Chromium-based, supports side panel)
- Brave, Arc, Vivaldi and other Chromium browsers with side panel support

> Tabbiy is desktop-only. Mobile Chrome does not support the side panel API.

---

## Privacy

Tabbiy runs **entirely on-device**. No account required, no cloud sync, no tracking, no telemetry on the Free tier. The Pro subscription is processed by [Creem](https://www.creem.io/) and only the license key is verified — your tab data never leaves your machine.

Privacy policy: **https://tabbiy.top/privacy/**

---

## Version

Current stable: **v2.4.20** (August 11, 2026)

Full changelog: **https://tabbiy.top/changelog/**

---

## Links

- **Official website:** https://tabbiy.top/
- **Chrome Web Store:** https://chromewebstore.google.com/detail/tabbiy-tab-auto-grouping/foddibkdjaahgghfhdphhapjgemgjgnk?hl=en
- **Pricing:** https://tabbiy.top/pricing/
- **Usage guide:** https://tabbiy.top/usage/
- **Rules guide:** https://tabbiy.top/rules/
- **FAQ:** https://tabbiy.top/faq/
- **Changelog:** https://tabbiy.top/changelog/
- **Blog:** https://tabbiy.top/blog/
- **Privacy policy:** https://tabbiy.top/privacy/
- **Terms of service:** https://tabbiy.top/terms/

---

## Issue Tracker

Found a bug or have a feature request? Please [open an issue](../../issues/new/choose).

When reporting a bug, please include:
- Tabbiy version (visible in the sidebar footer)
- Chrome version (`chrome://version`)
- OS (macOS / Windows / Linux)
- Steps to reproduce
- Expected vs actual behavior

---

## License

Copyright © 2025–2026 **Tyrus Labs**. All rights reserved.

The Tabbiy Chrome extension is closed-source. This repository's README, documentation, and issue tracker content are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — you may reference and quote with attribution to Tabbiy and Tyrus Labs.

---

## About

Tabbiy is built and maintained by **Tyrus Labs**.

- Official site: https://tabbiy.top

- X (Twitter): https://x.com/TyrusLockwood
- YouTube: https://www.youtube.com/@TyrusLockwood
