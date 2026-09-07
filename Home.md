# waipu.tv for Home Assistant

Unofficial Home Assistant integration for [waipu.tv](https://www.waipu.tv/). The [README](https://github.com/KindOfNerdy/ha-waipu#readme) covers installation and a quick start; this wiki goes deeper on individual topics.

## Pages

- **[Installation and Setup](Installation-and-Setup)** — HACS install, the login flow, and every option in *Configure* explained (Apple TV, Android TV, visible channels, ...).
- **[Entities Reference](Entities-Reference)** — every entity this integration creates, grouped by device, with all attributes.
- **[Services Reference](Services-Reference)** — all five `waipu.*` services with example calls.
- **[Android TV Channel Switching](Android-TV-Channel-Switching)** — how the two experimental channel-changing mechanisms actually work, and the one setting that has to match the app or they switch to the wrong channel.
- **[Automations and Scripts](Automations-and-Scripts)** — worked examples: scheduling a recording for later today, and other things worth wiring up.
- **[Troubleshooting and Limitations](Troubleshooting-and-Limitations)** — known limitations, common errors, and what to check first.

## The two devices

Every entity lands on one of two devices:

- **waipu Senderübersicht** — one entity set per selected channel (now/next program sensors, a "record current program" button).
- **waipu Steuerung** — the shared control surface: the media_player, the plain channel select, the recordings calendar, the two recording-count sensors, and the Android-TV-only shortcut buttons.

## Not affiliated with waipu.tv / Exaring AG

Reverse-engineered API, may break if waipu changes something server-side. See [Troubleshooting and Limitations](Troubleshooting-and-Limitations).
