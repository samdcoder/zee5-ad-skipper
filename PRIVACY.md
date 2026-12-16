# Privacy Policy — Zee5 Ad Skipper

_Last updated: 15 November 2026_

> This is a copy of the policy published at <https://samdcoder.github.io/zee5-ad-skipper/privacy/> and <https://gist.github.com/samdcoder/ba1b3c1460e8e1c8e859b9e17efe8ce5>.

Zee5 Ad Skipper is a browser extension that blocks ad-network requests and
auto-skips video ad breaks on zee5.com.

## What the extension collects

**Nothing.** The extension does not collect, transmit, sell, or share any
personal or usage data. There is no analytics, no telemetry, no remote
server, and no third-party service of any kind. No data ever leaves your
browser.

## What the extension stores

Your own settings only — the on/off toggle, mute-during-ad, hide-overlays,
auto-click-skip, and the maximum playback rate. These are kept in
Chrome's `storage.sync` area, which means Chrome may sync them between your
own signed-in Chrome profiles. They contain no personal information and are
never sent to us.

You can erase them at any time by removing the extension.

## What the extension can access

- **zee5.com pages** — to detect ad breaks in the video player and skip them.
- **Ad-network requests** — blocked via Chrome's `declarativeNetRequest`
  rules. Chrome applies these rules itself; the extension never sees the
  contents of your network traffic.
- **The active tab, when you click the toolbar icon** — only to read how many
  ad requests Chrome blocked on that tab and to show the current status.

The extension does not read, record, or transmit your browsing history, your
Zee5 account, your credentials, or any page content.

## Permissions, and why each is needed

| Permission | Why |
|---|---|
| `declarativeNetRequest` | Apply the bundled ad-network blocking rules. |
| `storage` | Remember your settings. |
| `activeTab` | Show blocked-request count and status when you open the popup. |
| `*://*.zee5.com/*` | Run the ad detector on Zee5 pages only. |

## Changes

Any change to this policy will be published here and reflected in the
"last updated" date above.

## Contact

pathan.sameer3@gmail.com

## Disclaimer

This extension is an independent project. It is not affiliated with,
endorsed by, or sponsored by ZEE Entertainment Enterprises Ltd. or ZEE5.
"ZEE5" is a trademark of its respective owner and is used here only to
describe what the extension works with.
