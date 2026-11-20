# waipu.tv for Home Assistant

🇩🇪 [Deutsch](Home-DE)

Unofficial Home Assistant integration for [waipu.tv](https://www.waipu.tv/). The [README](https://github.com/KindOfNerdy/ha-waipu/blob/main/README.en.md) covers installation and a quick start; this wiki goes deeper on individual topics.

## Pages

- **[Installation and Setup](Installation-and-Setup)** — Marketplace/HACS install, the login flow, and every option in *Configure* explained (Apple TV, Android TV, Google Cast, visible channels, ...).
- **[Entities Reference](Entities-Reference)** — every entity this integration creates, grouped by device, with all attributes.
- **[Services Reference](Services-Reference)** — all eleven `waipu.*` services with example calls, including reminders that switch the TV.
- **[Android TV Channel Switching](Android-TV-Channel-Switching)** — switching channels and playing recordings directly on the TV.
- **[Automations and Scripts](Automations-and-Scripts)** — worked examples: scheduling a recording for later today, and other things worth wiring up.
- **[Dashboard Cards](Dashboard-Cards)** — the five cards that come with the integration (player, Now on TV, Recordings, TV guide, Reminders), plus ready-to-adjust cards using only built-in card types.
- **[Troubleshooting and Limitations](Troubleshooting-and-Limitations)** — known limitations, common errors, and what to check first.

## The three devices

Every entity lands on one of three devices:

- **waipu Senderübersicht** — one entity set per selected channel (now/next program sensors, a "record current program" button, disabled by default).
- **waipu Wiedergabe** — TV playback control: the media_player, the Android-TV-only shortcut buttons and the reminders sensor.
- **waipu Aufnahmen** — recording management: the recordings calendar, the two recording-count sensors and the free recording space. DVR-enabled subscriptions only.

## Not affiliated with waipu.tv / Exaring AG

Reverse-engineered API, may break if waipu changes something server-side. See [Troubleshooting and Limitations](Troubleshooting-and-Limitations).
