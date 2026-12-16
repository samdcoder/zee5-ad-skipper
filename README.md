# Zee5 Ad Skipper

**A free Chrome extension that blocks ad-network requests and automatically skips video ad breaks on ZEE5.**

[Install from the Chrome Web Store](https://chromewebstore.google.com/detail/zee5-ad-skipper/fecfggfdafdemmkbiidlpnhfelmoehhm?utm_source=github&utm_medium=referral&utm_campaign=readme) · [Website](https://samdcoder.github.io/zee5-ad-skipper/) · [Guide: how to block and skip ads on ZEE5 in Chrome](https://samdcoder.github.io/zee5-ad-skipper/how-to-block-and-skip-ads-on-zee5-in-chrome/) · [Privacy policy](https://samdcoder.github.io/zee5-ad-skipper/privacy/) · [Report a problem](https://github.com/samdcoder/zee5-ad-skipper/issues)

<img src="docs/assets/popup-adbreak.webp" width="280" alt="The Zee5 Ad Skipper toolbar popup during an ad break, with the status 'Ad break — skipping', a count of blocked ad requests and the settings.">

Install it, open zee5.com and press play. There's nothing to configure, you don't need an account, and the extension collects no data.

> Zee5 Ad Skipper is an independent project. It is not affiliated with, endorsed by, or sponsored by ZEE5 or ZEE Entertainment Enterprises Ltd. "ZEE5" is a trademark of its owner and is used only to describe the website this extension works with.

---

## Features

- **Blocks many ads before they load.** Chrome blocks requests to a built-in list of common ad-serving networks, so those ads are never downloaded.
- **Detects ad breaks in the ZEE5 player.** The extension watches the player for several ad signals and acts only when they agree. Normal playback is left alone.
- **Skips or fast-forwards ad breaks.** It jumps to the end of the ad when the player allows it. Otherwise it mutes the ad and plays it at up to 16× speed.
- **Clicks "Skip Ad" for you** as soon as that button can be clicked.
- **Restores your playback.** Volume, mute state and playback speed come back when the programme resumes.
- **Shows what it's doing.** A red **AD** badge appears on the toolbar icon during an ad break, and the popup counts the ad requests blocked on the current tab in the last five minutes.

## How it works

ZEE5 ads arrive in two ways, and Zee5 Ad Skipper deals with each one separately.

| Layer | What it handles | How |
|---|---|---|
| Network | Ads loaded from separate ad servers | A short list of blocking rules is applied by Chrome's `declarativeNetRequest` API. The extension never sees your traffic. |
| Player | Ads stitched into the video stream, which no request filter can stop | On zee5.com, a script detects the ad break, then seeks past it, fast-forwards it, or clicks Skip Ad. |

## Install

1. Open the [Chrome Web Store listing](https://chromewebstore.google.com/detail/zee5-ad-skipper/fecfggfdafdemmkbiidlpnhfelmoehhm?utm_source=github&utm_medium=referral&utm_campaign=readme-install).
2. Click **Add to Chrome**, then **Add extension**.
3. Open zee5.com and play something. If a ZEE5 tab was already open, reload it once.
4. Optional: pin the icon from Chrome's puzzle-piece menu.

**Requirements:** desktop Google Chrome 108 or later, on Windows, macOS, Linux or ChromeOS. Other Chromium-based browsers that install from the Chrome Web Store may work, but they are not tested. The extension is not available for Firefox or Safari, and it does not work in the ZEE5 mobile or TV apps.

## Settings

Everything is on by default. Click the toolbar icon to:

- turn muting during ads on or off
- turn the automatic "Skip Ad" click on or off
- set the maximum fast-forward speed during an ad, from 2× to 16×
- pause ad skipping on all ZEE5 tabs with the main switch

The ad-network blocklist stays active while the extension is enabled. To turn everything off, disable the extension at `chrome://extensions`.

## Screenshots

| Active on a ZEE5 tab | During an ad break | Custom settings |
|---|---|---|
| <img src="docs/assets/store-screenshot-1.webp" alt="Popup showing 'Active on this tab'" width="260"> | <img src="docs/assets/store-screenshot-2.webp" alt="Popup showing 'Ad break — skipping'" width="260"> | <img src="docs/assets/store-screenshot-3.webp" alt="Popup with muting off and speed capped at 8x" width="260"> |

## Known limitations

- **Not every ad disappears.** If the player refuses to seek, an ad built into the stream is muted and sped up instead of removed.
- **It holds back when unsure.** If the extension isn't confident an ad is playing, it does nothing, so some ads may play normally.
- **ZEE5 can change its player at any time.** That can stop detection until the extension is updated. Please [report it](https://github.com/samdcoder/zee5-ad-skipper/issues) when it happens.
- **It is not a paywall or region bypass.** It doesn't unlock premium content or get around regional restrictions.

## Privacy and permissions

The extension has no analytics, no telemetry, no remote server and no account. It stores only your settings, in Chrome's `storage.sync`. Read the full [privacy policy](https://samdcoder.github.io/zee5-ad-skipper/privacy/).

| Permission | Why |
|---|---|
| `declarativeNetRequest` | Applies the bundled ad-network blocking rules. Chrome describes this as "Block content on any page" because the rules apply to ad requests from any website, not only ZEE5. |
| Access to `*.zee5.com` | Runs the ad-break detector on ZEE5 pages only. |
| `storage` | Remembers your settings. |
| `activeTab` | Shows the status and blocked-request count for the current tab when you open the popup. |

## FAQ

**Is it free?** Yes. There is no paid tier and no account.

**Is it affiliated with ZEE5?** No. It is an independent project.

**Does it work on all ZEE5 content?** It is designed for videos played on zee5.com in desktop Chrome, but it can't guarantee that every ad is removed. See [Known limitations](#known-limitations).

**Why does Chrome say it can "block content on any page"?** That is Chrome's standard wording for the `declarativeNetRequest` permission, which applies the ad-network blocklist. Chrome enforces those rules itself, and the extension can't read your traffic.

More answers are on the [website FAQ](https://samdcoder.github.io/zee5-ad-skipper/#faq).

## Support

See [SUPPORT.md](SUPPORT.md). In short, [open an issue](https://github.com/samdcoder/zee5-ad-skipper/issues/new/choose) or email pathan.sameer3@gmail.com, and include:

- the extension version, shown at the bottom of the popup
- your Chrome version
- the kind of ZEE5 page (film, episode or live channel)
- what happened

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## About this repository

This repository holds the public documentation and the [project website](https://samdcoder.github.io/zee5-ad-skipper/), which is served by GitHub Pages from the `docs/` folder. The extension itself is distributed through the [Chrome Web Store](https://chromewebstore.google.com/detail/zee5-ad-skipper/fecfggfdafdemmkbiidlpnhfelmoehhm).

Built and maintained by [Sameer Pathan](https://github.com/samdcoder).
