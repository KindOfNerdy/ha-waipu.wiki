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

Right after login, the setup wizard asks which **TV** to control — **Android TV**, **Apple TV** (app launch only) or **none** — and the next page shows only that TV's fields. Everything can be changed later via *Configure*.

## Options (*Configure* on the integration)

The dialog has up to three pages: first TV and channel selection, then the chosen TV's fields, and with *All channels* finally the channel list. There's always exactly one TV — picking a different one drops the previous one's settings. Bundle id and app link are prefilled and only need changing for other waipu variants (e.g. o2 TV).

| Field | What it does |
|---|---|
| **Apple TV media_player** | Your existing Apple TV `media_player` entity (from the core `apple_tv` integration), e.g. `media_player.living_room_apple_tv`. |
| **Android TV remote entity** | Your `remote` entity from the official [`androidtv_remote`](https://www.home-assistant.io/integrations/androidtv_remote/) integration — **not** the ADB-based `androidtv` integration; that one is only needed for the ADB entity below. |
| **ADB entity** (Android TV, optional) | The TV's `media_player` from the [Android Debug Bridge](https://www.home-assistant.io/integrations/androidtv/) integration (switch on debugging in the TV's developer options and confirm Home Assistant's request there once). With it the waipu player shows what's really on — also after switching channels on the TV itself, and for recordings and waiputhek movies. See [Entities Reference](Entities-Reference#whats-playing-adb). |
| **waipu app bundle id** | Defaults to `de.exaring.waipu.tvos`. If launching doesn't work, read the real bundle id from the Apple TV with pyatv: `atvremote --id <AppleTV-MAC> apps`. |
| **waipu app link** | Defaults to `waipu://tv` (opens the app's live-TV view). Only used when the app is opened without a specific channel — channel switches always use the matching channel link, see [Android TV Channel Switching](Android-TV-Channel-Switching). A bare package id used to work but became unreliable after a Play Store change — see the [androidtv_remote docs](https://www.home-assistant.io/integrations/androidtv_remote/). Override this to land on a different section instead (`waipu://epg`, `waipu://recordings`) or if your device needs a different value (e.g. `o2 TV powered by waipu.tv`). |
| **Channel selection** | Which channels get HA entities (sensors, recording buttons, the media_player's channel list). `Favorites` (default): follows your waipu favorites live — whatever you mark as a favorite in the waipu app shows up automatically. `All channels`: pick them yourself in the next step under **Visible channels** (a full waipu package can mean 300+ channels). Your favorites (or the first 25 usable channels if you have none) are preselected; the selection is kept even if you switch to `Favorites` in between. |
| **Send reminders to** | One or more notify targets (e.g. `mobile_app_…`) for [remind and switch](Services-Reference#waipuadd_reminder). Empty = no push; switching still happens. |
| **Remind this many minutes before** | Default 5; 0 = push only at the start. |

## Cloud DVR features

Recording buttons/sensors/calendar only appear if your subscription includes cloud DVR (Perfect, Perfect Plus, or O2 TV L/XL) — detected from the subscription name, not configurable.
