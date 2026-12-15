<!-- README.md -->
<p align="center">
  <img src="logo.png" alt="Snapchat Chat Bulk Delete logo" width="150">
</p>

<h1 align="center">👻 Snapchat Chat Bulk Delete</h1>

<p align="center">
  <strong>Bulk-delete your own Snapchat Web messages in minutes — hover, click, gone.<br>
  A lightweight TypeScript userscript that automates the clicks Snapchat forgot to.</strong>
</p>

<p align="center">
  <a href="https://greasyfork.org/scripts/536981-snapchat-chat-bulk-delete"><img alt="Greasy Fork version" src="https://img.shields.io/greasyfork/v/536981?style=flat-square"></a>
  <a href="https://greasyfork.org/scripts/536981-snapchat-chat-bulk-delete"><img alt="Greasy Fork installs" src="https://img.shields.io/greasyfork/dt/536981?style=flat-square"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/github/license/mathe00/snapchat-chat-bulk-delete-ts?style=flat-square"></a>
</p>

<p align="center">
  <strong>🚀 <a href="https://update.greasyfork.org/scripts/536981/Snapchat%20Chat%20Bulk%20Delete.user.js">Install on Greasy Fork</a></strong>
  ·
  <a href="https://raw.githubusercontent.com/mathe00/snapchat-chat-bulk-delete-ts/main/dist/snapchat-chat-bulk-delete.user.js">Install from GitHub</a>
  ·
  <a href="#quick-start">Quick Start</a>
</p>

> [!IMPORTANT]
> **Status (August 2026):** This project is **no longer actively maintained** (not archived, though).
> I don't use Snapchat anymore, so I can't test changes — the script **worked as of my last use**,
> but newer Snapchat UI updates may break it without me noticing.
> **Pull requests are open:** fixes and selector updates are very welcome! 🙏

> Delete **your own** messages on Snapchat Web, in bulk, without touching a single network request.
> A TypeScript userscript that simulates the hovers and clicks you'd do by hand —
> configurable order, speed and themes, auto-scroll, unsave mode, and a counter that
> tells you how much digital baggage you just dropped.

<p align="center">
  <video controls width="720" src="https://github.com/user-attachments/assets/f14d8935-bd72-48d3-a28b-52d5b0d3302a">
    Your browser doesn't support embedded videos, but you can <a href="example_video_v3.1.5.mp4">download the demo</a>
    and watch it with your favorite video player!
  </video>
</p>

---

<a id="tldr"></a>

## TL;DR

- **What:** a userscript that bulk-deletes **your own** messages on [Snapchat Web](https://www.snapchat.com/web/).
- **How:** it simulates hovers and clicks in the page — no API hacking, no network requests, client-side only.
- **Why:** hundreds of old messages, deleted one by one by hand, is a soul-crushing nightmare. This turns it into one button.
- **Install:** [Greasy Fork](https://update.greasyfork.org/scripts/536981/Snapchat%20Chat%20Bulk%20Delete.user.js) or the [GitHub build](https://raw.githubusercontent.com/mathe00/snapchat-chat-bulk-delete-ts/main/dist/snapchat-chat-bulk-delete.user.js) — [Quick Start](#quick-start), 3 steps.
- **Extra:** unsave mode, newest→oldest or oldest→newest, auto-scroll, 5 speed levels, light/dark themes, persistent settings.

**On this page:** [Description](#description) · [Key Features](#key-features) · [Why This Script](#why-this-script) · [How It Works](#how-it-works) · [Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Known Limitations](#known-limitations) · [Roadmap](#roadmap) · [For Developers](#for-developers) · [Contributing](#contributing) · [License](#license)

---

<a id="description"></a>

## 📜 Description

Automate the deletion of your own chat messages on Snapchat Web ([www.snapchat.com/web](https://www.snapchat.com/web/)) with a friendly control panel, instead of hunting the tiny delete icon hundreds of times. The script programmatically performs the exact actions you could do manually — hovering a message to reveal its options, clicking **Delete**, confirming — and never interferes with network requests or private APIs. Think of it as a patient macro for a job Snapchat's native interface doesn't offer in bulk.

This is the TypeScript rewrite of the original JavaScript userscript: same mission, better maintainability, type safety, and a modular `src/` layout (see [For Developers](#for-developers)).

<a id="key-features"></a>

## ✨ Key Features

| Feature                    | What you get                                                                                                                                                                                           |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 🗑️ **Bulk deletion**       | Deletes **your own** messages in the currently open chat — hover, click, confirm, repeat, automatically.                                                                                               |
| ↩️ **Unsave mode**         | Toggle it to unsave your messages instead of deleting them: clean a saved chat while keeping its content visible. (From PR #3 by [@alexpapdi](https://github.com/alexpapdi), with a fallback scanner.) |
| 🔀 **Deletion order**      | Newest → Oldest (default) or Oldest → Newest, your call.                                                                                                                                               |
| 📜 **Auto-scroll**         | Scrolls up to load older messages when the current view runs dry. Max 5 attempts per round, fully toggleable.                                                                                          |
| 🚦 **Speed control**       | Five levels from `slow` (1.5 s interaction delay) to `insane_max` (0 ms), plus optional human-like delays to stay gentle with Snapchat.                                                                |
| 🎯 **Automatic detection** | Identifies your own messages by their unique DOM fingerprint, with a fallback scanner when the usual markers aren't there.                                                                             |
| 🎨 **Themes**              | Auto (matches Snapchat's light/dark page), forced Light, or forced Dark — cycle with the 🎨 button.                                                                                                    |
| 💾 **Persistent settings** | Order, speed, delays, auto-scroll, unsave mode, theme, panel position and minimized state survive across sessions.                                                                                     |
| 🖥️ **Control panel**       | Sleek, draggable, minimizable panel with START/PAUSE, a ⚙️ settings section, ℹ️ info, and live status indicators.                                                                                      |
| 📊 **Deletion counter**    | Messages deleted in this chat and in the session, updated as you go.                                                                                                                                   |

<a id="why-this-script"></a>

## 💡 Why This Script?

Privacy is a big deal, right? Ever think about the messages you sent… ten years ago? Some people insist on disabling auto-delete after 24 hours and hoarding chat history forever. 😒 With hundreds — or thousands — of messages to remove, doing it manually is a nightmare, and Snapchat offers no native bulk action. People have been asking for exactly this since at least [2020 on Reddit](https://www.reddit.com/r/jailbreak/comments/fx0z4e/help_snapchat_ways_to_mass_delete/), back when it meant considering modified APKs.

Inspired by the wonderful [undiscord](https://github.com/victornpb/undiscord), this does the same job for Snapchat Web in the least invasive way possible: it drives the real interface, like a very fast, very patient friend who clicks for you. You still hover your mouse over the messages; the script handles the hunting for icons and confirm dialogs.

<a id="how-it-works"></a>

## ⚙️ How It Works

- **Simulates user actions** — hovers to reveal options, clicks **Delete** (or **Unsave**), confirms. Nothing more exotic than that.
- **No network manipulation** — it never intercepts, modifies, or sends custom requests to Snapchat's servers.
- **Client-side only** — everything runs in your browser, on the page you're already logged into.
- **Only your messages** — your own messages are detected by their specific DOM fingerprint; other people's messages are left alone (unsave mode excepted, by design).
- **Your data, your clicks** — it automates legitimate actions you're entitled to perform, faster.

<details>
<summary><strong>Selector strategy (why it can break)</strong></summary>

Message containers, hover targets, the context menu and the delete/unsave buttons are located via CSS selectors and SVG-path fingerprints defined in `src/config.ts` (e.g. the delete button candidate `button.NcaQH`, identified by its SVG path `M9.75 4.624`; unsave by `18.742 4.576`). Snapchat ships obfuscated class names and reshuffles them often — when the UI updates, selectors are the first thing to go stale. That's the known maintenance cost of every DOM-driving userscript, this one included.

</details>

---

<a id="installation"></a>

## 📥 Installation

**Prerequisites:** a userscript manager in your browser — [Tampermonkey](https://www.tampermonkey.net/) (Chrome, Edge, Safari, Opera) or [Violentmonkey](https://violentmonkey.github.io/) (Firefox, also Chrome/Edge).

1. Install one of the managers above.
2. Click to install the script:
   - **Greasy Fork (easiest):** [Install Snapchat Chat Bulk Delete](https://update.greasyfork.org/scripts/536981/Snapchat%20Chat%20Bulk%20Delete.user.js) — the manager will prompt you.
   - **GitHub (1-click):** [snapchat-chat-bulk-delete.user.js](https://raw.githubusercontent.com/mathe00/snapchat-chat-bulk-delete-ts/main/dist/snapchat-chat-bulk-delete.user.js), or grab the latest build from [Releases](https://github.com/mathe00/snapchat-chat-bulk-delete-ts/releases).
   - **OpenUserJS:** ⏳ publication pending (icon-handling issues; next attempt with a `data:` URL icon).

The script runs on `https://web.snapchat.com/*` and `https://www.snapchat.com/web/*` only.

<a id="quick-start"></a>

## 🚀 Quick Start

1. Install [Tampermonkey](https://www.tampermonkey.net/) or [Violentmonkey](https://violentmonkey.github.io/), then click **Install on Greasy Fork** above.
2. Open [Snapchat Web](https://www.snapchat.com/web/), log in, and open the chat you want to clean.
3. The control panel appears (top-left by default, or wherever you left it) — press **START**. 🎉

<a id="usage"></a>

## 🎛️ Usage

- **Configure (⚙️ gear icon):** deletion order (Newest → Oldest / Oldest → Newest), speed level, human-like delays, auto-scroll on/off, unsave mode on/off.
- **Theme (🎨 palette icon):** cycles Auto → Light → Dark for the panel.
- **Start / Pause:** **START** begins the hover-and-delete loop (button becomes **PAUSE**); **PAUSE** stops it.
- **Panel:** drag it by its title bar, minimize it, or open ℹ️ for script details. Position, theme and minimized state are remembered.
- **Watch the counter:** it tracks deletions in the current chat and for the session.

### Compatibility

|              |                                                                 |
| ------------ | --------------------------------------------------------------- |
| **Browsers** | Firefox, Chrome, Edge (per the userscript `@compatible` header) |
| **Managers** | Violentmonkey, Tampermonkey                                     |
| **Sites**    | `web.snapchat.com`, `www.snapchat.com/web`                      |
| **Needs**    | Node.js + esbuild only if you build from source (below)         |

<a id="known-limitations"></a>

## ⚠️ Known Limitations

- **Snapchat UI changes break it.** Selectors for messages, menus and buttons go stale when Snapchat redesigns. If it stops working, it almost certainly needs selector updates — PRs very welcome (see [Contributing](#contributing)).
- **No longer actively maintained.** Since August 2026 the author no longer uses Snapchat and can't test changes; it worked at last use and may silently break on newer UIs (see the status banner at the top).
- **Rate limiting & fair use.** Deleting an extreme number of messages extremely fast could trip Snapchat's anti-abuse systems. The built-in delays (keep human-like delays on) exist for a reason — use responsibly.
- **Only your own messages** are deleted (unsave mode targets saved messages as designed). It relies on DOM cues that distinguish your messages from others'.
- **No guarantees.** Provided as-is, at your own risk, with no warranty.

<details>
<summary><strong>FAQ</strong></summary>

**The panel never appears.**
Make sure the script is enabled in your manager and you're on Snapchat Web (`web.snapchat.com` or `www.snapchat.com/web`). Reload the page after installing.

**It stopped working after a Snapchat update.**
The usual suspect is a selector change (see [Selector strategy](#how-it-works)). Check for a newer build on Greasy Fork/GitHub, or open an issue with your browser/manager versions and console errors.

**Can it delete the other person's messages?**
No. By design it deletes only messages **you** sent. Unsave mode is the exception: it unsaves saved messages in the chat, whoever sent them.

</details>

---

<a id="roadmap"></a>

## 🗺️ Roadmap

- [x] Publish on [Greasy Fork](https://greasyfork.org/scripts/536981-snapchat-chat-bulk-delete) for 1-click installs.
- [ ] Publish on [OpenUserJS.org](https://openuserjs.org/) — ⏳ pending; next attempt with a `data:` URL icon if the 64×64 icon keeps failing.
- [ ] **Undiscord-style mode:** investigate a more automated mode requiring less manual mouse hovering, while respecting Snapchat's interface.
- [ ] **Refinements:** continuously improve message detection, safe deletion speed, and UI responsiveness.
- [ ] **Localization:** more UI languages, if there's demand.

<a id="for-developers"></a>

## 👨‍💻 For Developers

TypeScript source in `src/`, bundled to a single `.user.js` with [esbuild](https://esbuild.github.io/) (`build.mjs` injects the `==UserScript==` header — `@match`, `@grant GM_addStyle/GM_setValue/GM_getValue`, `@run-at document-idle` — plus the base64 logo). Sane local checks are wired in `package.json`: `npm run typecheck`, `npm run lint`, `npm run format:check`.

```bash
git clone https://github.com/mathe00/snapchat-chat-bulk-delete-ts.git
cd snapchat-chat-bulk-delete-ts
npm install
npm run build        # one-off build -> dist/snapchat-chat-bulk-delete.user.js
npm run watch        # rebuild on change
```

### Repository overview

```text
snapchat-chat-bulk-delete-ts/
├── dist/                     # Built userscript (what managers install)
│   └── snapchat-chat-bulk-delete.user.js
├── src/                      # TypeScript sources
│   ├── main.ts               # Entry point: init + orchestration
│   ├── config.ts             # Constants, delays, DOM selectors, storage keys
│   ├── ui.ts                 # Control panel creation and management
│   ├── domUtils.ts           # DOM exploration / interaction helpers
│   ├── deleteCounter.ts      # Deletion counting logic
│   ├── themeManager.ts       # Panel theme (auto/light/dark)
│   ├── gmApi.ts              # GM_* wrappers (styles, values, logo)
│   ├── state.ts              # Global state + error handling
│   └── types.ts              # TypeScript definitions (Config, …)
├── build.mjs                 # esbuild bundle + userscript header injection
├── example_video_v3.1.5.mp4  # Demo video
├── logo.png / logo_64.png    # Panel logo / userscript icon
├── package.json              # v3.4.0 · scripts · devDependencies
├── README.md                 # You are here
└── LICENSE                   # MIT
```

<a id="contributing"></a>

## 🤝 Contributing

Bug reports, feature requests and especially **selector fixes** are welcome — with the project unmaintained since August 2026, PRs are how it stays alive. 🙏

When reporting an issue, please include:

- Browser + version, and your userscript manager (Tampermonkey/Violentmonkey) + version.
- Steps to reproduce, and any browser console errors (F12 → Console).

<a id="acknowledgments"></a>

## 🙏 Acknowledgments

- [@alexpapdi](https://github.com/alexpapdi) — Unsave Mode and the fallback scanner, via PR #3.
- [undiscord](https://github.com/victornpb/undiscord) by Victor Nogueira — the inspiration that this kind of cleanup should exist on every platform.

> 💡 **Built with this script — shout-out!** Pheonix ([@ezPheonix](https://github.com/ezPheonix)) wrote in [#4](https://github.com/mathe00/snapchat-chat-bulk-delete-ts/issues/4) that this project helped him build **[Untracit — Digital Control and Privacy](https://chromewebstore.google.com/detail/untracit-%E2%80%94-digital-contro/omnhfhjbfpgmpnnafmcmolahgcaenapi)**, a multi-platform Chrome extension to review and bulk-remove your own messages, chats and activity — free tier included ([untracit.com](https://untracit.com)). Thanks for the kind words, Pheonix — go give it a look! 👻

## ⭐ Show Your Support

If this saved your sanity (or a few hundred clicks), a ⭐ star helps others find it. Donations are optional cushions, never an obligation:

<details>
<summary><strong>💖 Donate (crypto)</strong></summary>

- **Bitcoin (BTC)** — `zpub6nL6JpeLNPiK44KpPbBxQc8emSar7ZsbvLf1vbQsYmUAaHNj289i9q2XtE4H5cYLiFCxWSpWP88HBf7F75n34998LDutyHkdzKBJYxyMDO`
- **Ethereum (ETH) & ERC20 Tokens** — `0xe0b8007dca71940ab09a2e025f111216f0eb1c4e`

</details>

<a id="license"></a>

## ⚖️ License

MIT — see the [LICENSE](LICENSE) file. Do whatever you want with it, attribution appreciated.

## 👨‍💻 A Note from the Author

Quick heads-up: I'm not exactly a pro developer. I navigate by feel and intuition quite a bit, and a lot of my projects on GitHub (including this one) are what you might call "vibe coded." 😅 This means they often come together through experimentation and following the flow, rather than strict plans.

But hey, as long as it works, doesn't introduce security risks, and gets the job done, that's what counts for me — and hopefully for you too! I think the code isn't _too_ messy, so if any actual developers want to jump in and contribute, you're more than welcome!

## ⚠️ Disclaimer

This is an independent project, not affiliated with, endorsed by, or sponsored by Snap Inc. Snapchat and the ghost are trademarks of their respective owners. Use at your own risk; the developers assume no liability for any consequences of use.

---

<p align="center"><strong>👻 Hover. Click. Repeat. Gone.</strong><br>
Delete responsibly. ❤️</p>
