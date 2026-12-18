# Entities Reference

🇩🇪 [Deutsch](Entities-Referenz)

> Exact entity ids below are illustrative, not guaranteed — they depend on
> your setup history (renaming a device doesn't rename entity ids already
> created against it). Check *Developer Tools → States* for yours; the
> per-channel ones (`sensor.<station>_jetzt` etc.) are reliable since
> `<station>` is always the waipu station id. The examples assume a
> German-language Home Assistant; in English, newly created entities use
> e.g. `_now` instead of `_jetzt`.

## Device: waipu Senderübersicht

One set per channel from the *Channel selection* — your live favorites (*Favorites* mode) or the ones picked under *Visible channels* (*All channels* mode).

### `sensor.<station>_jetzt`

State: title of the currently airing program. `entity_picture`: the program's preview image, or the station logo if none. Flips over exactly on the known `stop_time`/`start_time`, not just on the next coordinator poll (every 5 minutes) — a timer is (re-)armed for that moment whenever the EPG data updates, so scheduled transitions land on time even with cached EPG data.

Attributes:

| Attribute | Notes |
|---|---|
| `program_id`, `station_id` | |
| `start_time`, `stop_time` | ISO timestamps |
| `duration_minutes` | |
| `episode_title`, `genre`, `series_id` | `series_id` is needed for `waipu.create_serial_recording`/`waipu.delete_serial_recording` — see [Services Reference](Services-Reference) |
| `recording_forbidden` | Broadcaster restriction — this program can't be recorded |
| `description` | Program text. Fetched separately per program id, may be briefly missing right after the program changes |
| `parental_guidance` | FSK rating, e.g. `fsk-0`, `fsk-16` |
| `rerun` | Whether it's a repeat |

### `sensor.<station>_danach`

Same shape as `_jetzt`, for the next program, plus:

| Attribute | Notes |
|---|---|
| `upcoming` | List of `{program_id, title, episode_title, start_time, series_id}` for everything further out in the already-fetched EPG window (up to 6h ahead), beyond just this one program (`episode_title`/`series_id` are `None` when not applicable). `program_id` here can be passed straight into `waipu.create_recording`, and `series_id` into `waipu.create_serial_recording` — see [Automations and Scripts](Automations-and-Scripts). |

### The per-channel recording button

Schedules a cloud recording of whatever's airing right now on this channel. Disabled by default (turn it on under *Entities*). Only created for DVR-enabled subscriptions; unavailable if nothing's currently airing or the program is `recording_forbidden`.

## Device: waipu Wiedergabe

TV playback control — one set per config entry, regardless of how many channels you've selected.

### The media_player entity

Not a real player — waipu streams are Widevine-DRM-protected, so HA can't play them. This is a *control surface* that proxies actions to whichever TV is configured.

- **Media browser** ("Browse media"): *Recordings* folder (every playable recording, series with several episodes as subfolders; Android TV with a DVR subscription only) *Channels* and *TV guide* (running and upcoming programs per channel; running plays live, upcoming offers details on the TV, record episode/series, or cancel recording / stop series recording). Tapping plays or switches, see [Android TV Channel Switching](Android-TV-Channel-Switching).
- **`source_list`** — the waipu app's sections: **Live TV**, **Recordings**, **EPG** (on the tuned channel), **Media library** (Android TV; on Apple TV just *Live TV*, which opens the app). **`select_source`** jumps straight to that section; channels are picked via the media browser or `play_media`. A channel name as source still works (for automations from before 1.8).
- **`turn_on`** restores whichever channel was selected before the last `turn_off`. **`turn_off`** turns off the real TV.
- **Volume up/down/mute**: forwarded to the real TV. On Apple TV, volume level and mute state are also read back from it. On Android TV there's no absolute level, only discrete keys.
- **Next-track / previous-track (skip icons)**, Android TV only: next/previous channel in your channel list, wrapping around at the end. See [Android TV Channel Switching](Android-TV-Channel-Switching).
- **Pause/play** (Android TV): via the remote's play/pause key. Not offered for a live program waipu doesn't let you pause. **Seek** in recordings and live within the running program (`media_seek` with a Unix time; from "now" on it's live again) — both via a deep link, so waipu reloads briefly. No seeking in the waiputhek. `state` is `paused` while waipu is paused (needs the ADB entity).
- **`state`** is read live from the real TV entity — turning it off some other way (its own remote, another automation, HDMI-CEC, ...) is reflected here too. On Android TV, `state`/source/media info also follow the `androidtv_remote` entity's own `current_activity` attribute: opening waipu some other way turns `state` to `playing`, and switching away to a different app (Netflix, ...) clears it back to `idle` — this only detects *that* waipu is open, never *which* channel.

Attributes: `station_id`, `program_id`, `start_time`, `stop_time`, `episode_title` (of whatever's presumed to be showing), `target_apple_tv`/`target_android_tv` (whichever is configured), `recordable` (live: whether the running program can be recorded — plan, channel and program allow it), `channels` (your channel list as `{id, name, logo}` in next/previous order — for dashboard cards with a channel picker; not stored in history). On Android TV also `restart_available` (live: whether [`waipu.restart_program`](Services-Reference#waipurestart_program) is allowed for the running program). `timeshift_minutes` / `timeshift_seconds` (live after a pause, restart or jump: how far behind live; pauses only with the ADB entity). For a recording also `recording_id` and `recording_station_id`; with the ADB entity `media_position`/`media_duration` for recordings.

#### What's playing (ADB)

`androidtv_remote` only reports *that* waipu is in front, never what it plays. The TV itself knows, and can be asked through the [Android Debug Bridge](https://www.home-assistant.io/integrations/androidtv/) integration — though it only tells the title and how far in it is, no channel. The integration works out the rest: a live title is looked up in the TV guide (for the moment you're actually watching, so restart works too), anything else is checked against your recordings, and what isn't a recording is a waiputhek movie. With the TV's `media_player` from that integration selected as *ADB entity* under *Configure → Android TV*, the card shows:

| On the TV | Source | The card shows |
|---|---|---|
| live TV | *Live TV* | channel and program — also after switching on the TV itself |
| live, paused or restarted | *Live TV* | the program on screen and `timeshift_minutes` (how far behind live) |
| a recording | *Recordings* | title, the channel it was recorded from, progress bar |
| a waiputhek movie | *Media library* | title |

The TV is asked every few seconds while waipu is in front, so a switch made on the TV shows up after a few seconds; anything started from HA shows up immediately. Ads can't be told apart — during an ad break the TV reports the program and the position keeps counting. If a program airs on several channels at once, the one you watched last wins; if you watched none of them before, only the title is shown.

### Android TV shortcut buttons

Only created once an **Android TV remote entity** is configured — four buttons that jump to the app's live-TV view, the EPG (on the tuned channel), recordings and the media library — the same sections as the media_player's sources.

Handy for a dashboard that flips between sections at a tap, without waiting for anything to finish loading in between — for a specific channel or recording there are the services, see [Android TV Channel Switching](Android-TV-Channel-Switching).

### Reminders

State: when the next reminder starts (timestamp). Attributes: `reminders` — every reminder with `id`, `kind` (`program`/`series`/`schedule`), channel, title or time and weekdays, `switch`, `enabled` and `next`; `upcoming` — the coming starts, with `skipped` when the next time is skipped. See [`waipu.add_reminder`](Services-Reference#waipuadd_reminder).

## Device: waipu Aufnahmen

Recording management — split out from "waipu Wiedergabe" (which is TV playback control only) since it's a distinct concern. All entities here require a DVR-enabled subscription.

### The recordings calendar

Every scheduled / ongoing / finished cloud recording as a HA calendar.

Event description leads with the episode title and the program's actual text (fetched separately, may briefly be missing right after a new recording is scheduled), then status/station/progress, then watched status (`Angesehen` / `Teilweise angesehen` / `Neu`).

The entity's own attributes (reflecting the same next/current recording as `event`, since HA calendar entities only expose one event's worth of state attributes) carry the same facts as clean separate fields instead of only the freetext description:

`recording_id`, `program_id`, `series_id`, `station_id`, `station_display`, `status`, `episode_title`, `season`, `episode`, `genre`, `position_percentage`, `fully_watched`, `partially_watched`, `is_new`, `description`, `parental_guidance`, `rerun`.

`series_id` is `None` unless the next/current recording is part of a series — it's what `waipu.delete_serial_recording` needs, see below.

### Recording sensors

- **Unwatched recordings** — state: count. Attribute `recordings`: `[{title, episode_title, date, status, is_new, fully_watched, partially_watched, position_percentage, image, station_id, recording_id, series_id, recording_group, season, episode, description}]`, newest first, every episode of a series on its own (same `recording_group`); `description` is the start of the program text (at most 120 characters, the calendar has all of it) — only recordings waipu marks as new that you can already watch (finished or currently recording) — scheduled ones don't count. `status` is one of `SCHEDULED`/`RECORDING`/`FINISHED`/`FAILED` — filter on it (or on the watched-status booleans) to build custom lists, see [Automations and Scripts](Automations-and-Scripts). `recording_id` works with `waipu.delete_recording`/`waipu.stop_recording`/`waipu.play_recording_on_android_tv`, `position_percentage` is the watch progress in percent, `series_id` (may be `None`) with `waipu.delete_serial_recording`.
- **Total recordings** — state: count. Attributes: `by_status` (a count per `SCHEDULED`/`RECORDING`/`FINISHED`/`FAILED`), plus the same `recordings` field shape as above — but unfiltered (every recording, any status or watched state). Its `is_new` follows the same rule as the counter: scheduled or failed recordings are never new.

- **Free recording space** — state: hours that can still be recorded (as the app shows it). Attributes: `used_hours`, `finished_recordings`, `lost_recordings`. Unavailable while waipu doesn't return the summary.

### Serial (series) recordings

No dedicated entity — managed entirely through `waipu.create_serial_recording`/`waipu.delete_serial_recording` (both confirmed working live), see [Services Reference](Services-Reference). `waipu.create_serial_recording` takes a `program_id`, readable from `sensor.<station>_jetzt`/`_danach`'s `program_id` attribute (or omit it to use the currently airing program). `waipu.delete_serial_recording` needs the `series_id` of the running series — read it from either the same `sensor.<station>_jetzt`/`_danach` attribute, or from the recordings calendar's or a recordings-sensor's `series_id` attribute once a recording is actually running.
