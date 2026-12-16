# Changelog

Notable changes to Zee5 Ad Skipper. The latest version is always on the [Chrome Web Store](https://chromewebstore.google.com/detail/zee5-ad-skipper/fecfggfdafdemmkbiidlpnhfelmoehhm), and Chrome updates installed extensions automatically.

<!-- Add new releases at the top in this format:
## x.y.z — YYYY-MM-DD
- Fixed: …
- Changed: …
- Added: …
Then update the version/date on docs/index.html (facts row and JSON-LD) and the "Last updated" footer date.
-->

## 1.1.1 — 2026-11-21

Current Chrome Web Store release (Manifest V3, Chrome 108 or later). What this version does:

- Blocks requests to common ad-serving networks with 23 bundled `declarativeNetRequest` rules.
- Detects ZEE5 ad breaks from several signals (Google IMA ad events, known ad containers in the player, ad-status text) and acts only when they agree.
- During an ad break, it:
  - mutes the ad
  - seeks to the end when the player allows it, otherwise plays at the maximum speed (default 16×)
  - clicks "Skip Ad" when available
  - hides ad overlays
- Restores mute state, volume and playback speed afterwards.
- Toolbar popup with:
  - on/off switch and status
  - a count of ad requests blocked on the tab in the last five minutes
  - settings for mute during ads, auto-click Skip Ad and maximum speed (2×–16×)
  - a "Reload tab" link
- A red "AD" badge on the toolbar icon during ad breaks.

Earlier versions were not documented publicly.
