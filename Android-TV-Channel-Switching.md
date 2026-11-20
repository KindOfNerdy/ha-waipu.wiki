# Android TV Channel Switching

🇩🇪 [Deutsch](Android-TV-Senderwechsel)

The waipu Android TV app understands its own links that send it straight to a specific channel or recording — the same links it uses itself for its "favorite channels" tiles on the Android TV home screen. This integration uses exactly those links. Tested live: switching works whether the TV is off, another app is running, or waipu is already open.

## Picking a channel

Every way lands directly on the channel you want:

- **Media browser** on the media_player ("Browse media"), **Channels** folder: tap to switch.
- **Next/previous button** (skip icons) on the [media_player card](Entities-Reference): next or previous channel in your channel list (the *Channel selection* from the options), wrapping around at the end.
- In automations and scripts, **`media_player.play_media`** on the waipu media_player with `media_content_type: channel` and the waipu station id, e.g. `swr_bw` (example in [Automations and Scripts](Automations-and-Scripts#jump-to-a-channel-from-a-script)). Also works for channels that don't have an HA entity.

Switching takes a brief moment while the app loads the channel. The channel order or the active view (all channels / favorites) in the waipu app doesn't matter.

## Programs from the TV guide

The media browser has a **TV guide** folder: per channel the running and upcoming programs of the next few hours. Tapping the running program plays it live. An upcoming one offers **Details on the TV**, **Record episode** and **Record series**; recording goes straight through waipu, no TV needed. Scheduled programs are marked "⏺ scheduled" and offer **Cancel recording**; if a series recording already runs for the series, **Stop series recording** replaces "Record series" (what's recorded stays). Without recording rights (plan, channel or program) an upcoming program opens its detail page directly.

For cards and automations, [`waipu.open_program_on_android_tv`](Services-Reference) opens any program's detail page — without arguments the running program of the tuned channel. For running programs that page also offers **Restart** (from the beginning); the waipu app has no direct link for that.

## Playing recordings

Easiest via the **media browser** on the media_player ("Browse media" on the card or *Media* in the sidebar), **Recordings** folder: it holds every finished or currently recording recording, watched or not, newest first; several episodes of the same series are grouped in their own folder, with series folders first, sorted by title. Tapping one plays it, resuming where you left off. A plain media control card is all you need.

For more control there's [`waipu.play_recording_on_android_tv`](Services-Reference) — your choice of:

| `mode` | Effect |
|---|---|
| `resume` (default) | continue where you left off — waipu remembers the spot itself |
| `beginning` | play from the start, even if you'd already started watching |
| `details` | just open the recording's detail page, without playing |

Additionally, `position` (seconds) jumps to a specific spot. A dashboard example is in [Automations and Scripts](Automations-and-Scripts#playing-a-recording-on-the-tv).

## Apple TV

No such links are known for the waipu Apple TV app. There the integration only opens the app; the channel has to be picked manually afterwards.
