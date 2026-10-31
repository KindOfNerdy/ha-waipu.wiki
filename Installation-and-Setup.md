# Installation and Setup

🇩🇪 [Deutsch](Installation-und-Einrichtung)

## Install

Requires Home Assistant 2025.8.0 or newer.

**Marketplace / HACS (recommended)**

Use the one-click badge in the [README](https://github.com/KindOfNerdy/ha-waipu/blob/main/README.en.md). It opens the repository in the Marketplace (Home Assistant 2026.11 and newer) or in HACS (older versions) and offers to add it.

Or add it manually with the URL `https://github.com/KindOfNerdy/ha-waipu`, category *Integration*:
- Home Assistant 2026.11 and newer: *Settings* → *Marketplace* → *Add from link*
- Older versions: HACS → three-dot menu → *Custom repositories*

**Manual**

Copy `custom_components/waipu/` into `<HA-config>/custom_components/waipu/` and restart Home Assistant.

## Adding the integration

*Settings* → *Devices & services* → *Add integration* → **waipu.tv** (or the second badge in the README), then your waipu email + password. Only used to log in — never shown anywhere in the UI; the config entry is titled after your subscription plan once it's known (e.g. "Perfect Plus"), not your email.

2FA is not supported — see [Troubleshooting and Limitations](Troubleshooting-and-Limitations).

Right after login, the setup wizard shows one more step to pair an **Apple TV** and/or **Android TV** — see the first three rows of the table below. All three fields are optional and independent of each other, and the step can simply be skipped (submit the empty form); everything in it can be filled in or changed later via *Configure* too, same as the rest of the options.

## Options (*Configure* on the integration)

Every field below is optional except *Visible channels*, and every field can be changed later the same way — the Apple TV/Android TV fields also show up during initial setup (see above). Apple TV and Android TV setup are **entirely independent** — set up one, both, or neither; nothing requires the other.

| Field | What it does |
|---|---|
| **Apple TV media_player** | Your existing Apple TV `media_player` entity (from the core `apple_tv` integration), e.g. `media_player.living_room_apple_tv`. |
| **Apple TV remote** | The matching `remote` entity, for sending your own key macros. Not used internally by this integration. |
| **Android TV remote entity** | Your `remote` entity from the official [`androidtv_remote`](https://www.home-assistant.io/integrations/androidtv_remote/) integration — **not** the legacy ADB-based `androidtv` integration, which isn't supported here. |
| **Visible channels** | Which channels get HA entities. A full waipu package can mean 300+ channels — this limits it to the ones you actually want sensors/buttons for. Defaults to your waipu favorites (or the first 25 usable channels if you have none) rather than pre-selecting everything. Ignored entirely if *Channel number basis* is set to *Favorites only* — see below. |
| **waipu app bundle id** | Defaults to `de.exaring.waipu.tvos`. If launching doesn't work, read the real bundle id from the Apple TV with pyatv: `atvremote --id <AppleTV-MAC> apps`. |
| **waipu app link** | Defaults to `waipu://tv` (opens the app's live-TV view). A bare package id used to work but became unreliable after a Play Store change — see the [androidtv_remote docs](https://www.home-assistant.io/integrations/androidtv_remote/). Override this to land on a different section instead (`waipu://epg`, `waipu://recordings`) or if your device needs a different value (e.g. `o2 TV powered by waipu.tv`). |
| **Channel number basis** | `Favorites only` (default) or `All channels`. Only matters for the two Android TV channel-switching mechanisms — see [Android TV Channel Switching](Android-TV-Channel-Switching), this is the one setting that has to match what the waipu app is actually showing. `Favorites only` also makes every HA entity (sensors, recording buttons, the media_player's source list) follow your waipu favorites live, ignoring *Visible channels*. |
| **Wait before channel switch on Android TV** | Seconds to wait after opening the app before sending channel-switch key presses (default 4). `remote.turn_on` only confirms the TV's power state, not that the app has actually finished starting — too short a wait and the key presses get silently ignored. Raise this if switching right after a cold start (TV/app was fully off) doesn't land on the right channel. |
| **EPG cache TTL** | Minutes each fetched EPG grid slot (a 4h block) is reused before being refetched (default 60; 0 disables caching). Cuts request volume substantially without making any single poll bigger, and doesn't affect which program shows as "now"/"next" — see [Troubleshooting and Limitations](Troubleshooting-and-Limitations) for the one real tradeoff. |

## Cloud DVR features

Recording buttons/sensors/calendar only appear if your subscription includes cloud DVR (Perfect, Perfect Plus, or O2 TV L/XL) — detected from the subscription name, not configurable.
