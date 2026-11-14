# Tabbiy — Vertical Tab Manager & Auto Grouping for Chrome

> **TL;DR:** Tabbiy is a free Chrome side-panel extension that turns the cramped horizontal tab strip into a vertical sidebar with one-click auto-grouping by domain, custom grouping rule sets, tab hibernation (free RAM while keeping tabs visible), and save/restore sessions that survive Chrome restarts, crashes, and machine reboots. Free forever for core use; Pro at $2.99/month for power-user automation and exports.

[![Chrome Web Store Rating](https://img.shields.io/badge/Chrome%20Web%20Store-4.7%20%E2%98%85-brightgreen)](https://chromewebstore.google.com/detail/tabbiy-auto-group-sidebar/foddibkdjaahgghfhdphhapjgemgjgnk)
[![Version](https://img.shields.io/badge/version-v2.5.0-blue)](https://tabbiy.top/changelog/)
[![Pricing](https://img.shields.io/badge/pricing-Free%20%7C%20%242.99%2Fmo-orange)](https://tabbiy.top/pricing/)

Official website: **https://tabbiy.top/**

This repository is the public landing page and issue tracker for Tabbiy. The extension itself is closed-source.

---

## Key Features

### Free (forever, no ads)

- **Vertical tab sidebar** — replace the horizontal tab strip with a side panel; supports group collapsing (enable “Sidebar groups follow browser collapse state” in Settings → Group), sorting, and quick search
- **One-click auto-grouping by domain** — the **Auto** button turns on auto-grouping for the current window and groups its tabs by domain in one click (switch the scope to all windows in Settings → Group if you want every window)
- **Custom grouping rule sets** — match domains, subdomains, paths, and query strings (1 set on Free, 3 sets on Pro; each Free set supports up to 20 groups)
- **Tab hibernation** — unload tabs from RAM while keeping them visible in the sidebar; click to reload with URL, title, and group intact
- **Save & restore tab sessions** — save any tab to your saved list with one click and restore later with its original URL intact, surviving Chrome restarts, crashes, and machine reboots
- **Modify tab titles** — rename tabs for clearer context
- **Quick switch** — Alt+E jumps back to your previously focused tab
- **Sidebar toggle shortcut** — Alt+D to open/close the sidebar
- **Close duplicate tabs** — remove duplicate tabs in the current window in one click
- **Lifetime free updates**
- **Export tabs & titles** (JSON)

### Pro ($2.99/month, 7-day free trial, cancel anytime)

Everything in Free, plus:

- **3 custom grouping rule sets** (vs 1 on Free)
- **Export tabs & titles** in CSV / HTML / Markdown (vs JSON only on Free)
- **Unlimited custom grouping count** (vs 20 per rule set on Free)
- **Fixed custom grouping colors**
- **Activate on up to 3 devices**

---

## Feature Comparison Table

| Feature                                | Free           | Pro             |
| -------------------------------------- | -------------- | --------------- |
| Vertical tab sidebar                   | ✅             | ✅              |
| Auto-grouping by domain (one click)    | ✅             | ✅              |
| Custom grouping rule sets              | 1 set          | 3 sets          |
| Rule matching: domains / subdomains / paths / query strings | ✅ | ✅              |
| Tab hibernation (free RAM)             | ✅             | ✅              |
| Save & restore tab sessions            | ✅             | ✅              |
| Modify tab titles                      | ✅             | ✅              |
| Quick switch to previous tab (Alt+E)   | ✅             | ✅              |
| Sidebar toggle shortcut (Alt+D)        | ✅             | ✅              |
| Close duplicate tabs                   | ✅             | ✅              |
| Lifetime free updates                  | ✅             | ✅              |
| Export tabs & titles (JSON)            | ✅             | ✅              |
| Export tabs & titles (CSV/HTML/MD)     | ❌             | ✅              |
| Custom grouping count                  | 20 per rule set | Unlimited       |
| Fixed custom grouping colors           | ❌             | ✅              |
| Pro license device activations         | —               | 3 devices       |
| Price                                  | $0 forever     | $2.99/month     |
| Trial                                  | —              | 7 days free     |

---

## Installation

1. Open the [Chrome Web Store listing](https://chromewebstore.google.com/detail/tabbiy-auto-group-sidebar/foddibkdjaahgghfhdphhapjgemgjgnk).
2. Click **Add to Chrome**.
3. After install, press **Alt+D** to open the Tabbiy sidebar.

> Tabbiy is desktop-only. Tab data stays local; you don't need a Tabbiy account, and Tabbiy does not operate its own cloud sync service. Since v2.5.0, a pseudonymous usage ping is on by default and can be turned off in **Settings → Privacy**.

---

## How to Auto-Group Tabs in Chrome

1. **Open the Tabbiy sidebar** with the shortcut **Alt+D**.
2. **Click Auto** at the bottom of the list to turn on auto-grouping for the current window's tabs by domain name.
3. **Optionally create custom grouping rules** — open the Rules page and build rule sets that match domains, subdomains, paths, and query strings for finer-grained grouping.

> Grouping is visual only — to actually save memory, hibernate the group instead. Hibernation unloads tabs from RAM while keeping them visible in the sidebar; click the tab again to reload the page — the URL, title, and group stay intact.

---

## How to Save and Restore Chrome Tab Sessions

1. **Open the Tabbiy sidebar** with the shortcut **Alt+D**.
2. **Click Save Win** at the top to save the current window, or use the save action on an individual tab; saved tabs go to your saved list and can be restored in one click.
3. **Restore tabs when needed** — open the sidebar, find your saved session, and click restore. Every tab comes back with its original URL, surviving Chrome restarts, crashes, and machine reboots.

> Hibernate when you want tabs visible in the sidebar but not consuming RAM. Hibernation preserves the tab entry; click again to reload.

---

## Pricing

| Plan | Price           | Best for                                    |
| ---- | --------------- | ------------------------------------------- |
| Free | $0 forever      | Core tab management, no ads                 |
| Pro  | $2.99/month     | Power users needing advanced automation & exports |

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
Free supports 1 custom grouping rule set (up to 20 groups); Pro supports 3 rule sets with unlimited groups. Both versions match the same dimensions: domains, subdomains, paths, and query strings (no title matching).

---

## Browser Support

- Chrome 114+ (requires side panel API)
- Microsoft Edge (Chromium-based) — side panel support depends on your Edge version

> Tabbiy is desktop-only. Mobile Chrome does not support the side panel API.

---

## Privacy

Tabbiy does not require an account and does not operate its own cloud sync service. Tab data — titles, URLs, page content, saved tabs, and search queries — is processed locally and is not uploaded to Tabbiy's servers.

**Usage analytics (v2.5.0+, on by default).** Tabbiy normally sends one ping per day per installation; turning the setting off and on resets the daily counter. Each record contains the UTC date, a pseudonymous installation ID, extension version, language, Pro status, whether auto-grouping is enabled, and a coarse feature category (for example `panel`, `auto_group`, `saved`, or `settings`). It is used only to understand which features are used. Raw records are retained for up to 90 days. The ping never includes tab titles, URLs, page content, search queries, saved tab content, email addresses, or license keys. You can turn it off in **Settings → Privacy**.

**Pro activation.** Subscriptions are processed by [Creem](https://www.creem.io/). Tabbiy's license service receives your email, license key, device ID, and device fingerprint to verify the license and bind it to your device.

**Chrome Sync.** If Chrome Sync is enabled in your browser, extension settings, grouping rules, and license data (including the license key and activation email) may sync across your devices through Google's Chrome Sync service, under Google's privacy policy. Tab data is not uploaded by Tabbiy.

Privacy policy: **https://tabbiy.top/terms/#privacy**

---

## Version

Current stable: **v2.5.0** (November 10, 2026)

Full changelog: **https://tabbiy.top/changelog/**

---

## Links

- **Official website:** https://tabbiy.top/
- **Chrome Web Store:** https://chromewebstore.google.com/detail/tabbiy-auto-group-sidebar/foddibkdjaahgghfhdphhapjgemgjgnk?hl=en
- **Pricing:** https://tabbiy.top/pricing/
- **Usage guide:** https://tabbiy.top/usage/
- **Rules guide:** https://tabbiy.top/rules/
- **FAQ:** https://tabbiy.top/faq/
- **Changelog:** https://tabbiy.top/changelog/
- **Blog:** https://tabbiy.top/blog/
- **Privacy policy:** https://tabbiy.top/terms/#privacy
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

Copyright © 2025–2026 **Tyrus Labs**.

The Tabbiy Chrome extension is closed-source and proprietary. This repository's README and documentation are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — you may reference and quote with attribution to Tabbiy and Tyrus Labs.

---

## About

Tabbiy is built and maintained by **Tyrus Labs**.

- Official site: https://tabbiy.top/

- X (Twitter): https://x.com/TyrusLockwood
- YouTube: https://www.youtube.com/@TyrusLockwood
