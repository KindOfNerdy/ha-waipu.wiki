# Entities Reference

## Device: waipu Senderübersicht

One set per channel in *Visible channels* (or your live favorites, in *Favorites only* mode).

### `sensor.<station>_jetzt`

State: title of the currently airing program. `entity_picture`: the program's preview image, or the station logo if none.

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
| `upcoming` | List of `{program_id, title, start_time}` for everything further out in the already-fetched EPG window (up to 6h ahead), beyond just this one program. `program_id` here can be passed straight into `waipu.create_recording` — see [Automations and Scripts](Automations-and-Scripts). |

### `button.<station>_aktuelles_programm_aufnehmen`

Schedules a cloud recording of whatever's airing right now on this channel. Only created for DVR-enabled subscriptions; unavailable if nothing's currently airing or the program is `recording_forbidden`.

## Device: waipu Steuerung

The shared control surface — one of these per config entry, regardless of how many channels you've selected.

### `media_player.waipu_tv_wiedergabe`

Not a real player — waipu streams are Widevine-DRM-protected, so HA can't play them. This is a *control surface* that proxies actions to whichever TV is configured.

- **`source_list`** — your visible channel names; **`select_source`** launches the waipu app on the configured TV (Apple TV takes precedence if both are configured — use the dedicated services to target either one explicitly regardless).
- **`turn_on`** restores whichever channel was selected before the last `turn_off`. **`turn_off`** turns off the real TV.
- **Volume up/down/mute**: forwarded to the real TV. On Apple TV, volume level and mute state are also read back from it. On Android TV there's no absolute level, only discrete keys.
- **Next-track / previous-track (skip icons)**, Android TV only: steps the channel via D-pad navigation. See [Android TV Channel Switching](Android-TV-Channel-Switching) for how this actually works and its caveat.
- **`state`** is read live from the real TV entity — turning it off some other way (its own remote, another automation, HDMI-CEC, ...) is reflected here too. On Android TV, `state`/source/media info also follow the `androidtv_remote` entity's own `current_activity` attribute: opening waipu some other way turns `state` to `playing`, and switching away to a different app (Netflix, ...) clears it back to `idle` — this only detects *that* waipu is open, never *which* channel.

Attributes: `station_id`, `program_id`, `start_time`, `stop_time`, `episode_title` (of whatever's presumed to be showing), `target_apple_tv`/`target_android_tv` (whichever is configured).

### `select.steuerung_sender_wahlen`

A plain channel dropdown, independent of "controls the whole TV" — useful if your dashboard already uses the TV's own native media_player for turn on/off, volume, and other apps like Netflix, and you just want a lightweight way to jump to a waipu channel alongside it. Shares the "currently tuned channel" state with `media_player.waipu_tv_wiedergabe` — either entity changing it updates both, including the Android TV "switched to a different app" clearing described above.

### Android TV shortcut buttons

Only created once an **Android TV remote entity** is configured:

- `button.steuerung_tv_offnen_android_tv` — jump to the app's live-TV view (`waipu://tv`)
- `button.steuerung_epg_offnen_android_tv` — jump to the EPG (`waipu://epg`)
- `button.steuerung_aufnahmen_offnen_android_tv` — jump to recordings (`waipu://recordings`)

Handy for a dashboard that flips between sections at a tap, without waiting for anything to finish loading in between — none of these are per-channel deep links.

## Device: waipu Aufnahmesteuerung

Recording management — split out from "waipu Steuerung" (which is TV playback control only) since it's a distinct concern. All entities here require a DVR-enabled subscription.

### `calendar.waipu_tv_aufnahmen`

Every scheduled / ongoing / finished cloud recording as a HA calendar.

Event description leads with the episode title and the program's actual text (fetched separately, may briefly be missing right after a new recording is scheduled), then status/station/progress, then watched status (`Angesehen` / `Teilweise angesehen` / `Neu`).

The entity's own attributes (reflecting the same next/current recording as `event`, since HA calendar entities only expose one event's worth of state attributes) carry the same facts as clean separate fields instead of only the freetext description:

`recording_id`, `program_id`, `station_id`, `station_display`, `status`, `episode_title`, `season`, `episode`, `genre`, `position_percentage`, `fully_watched`, `partially_watched`, `is_new`, `description`, `parental_guidance`, `rerun`.

### `sensor.steuerung_neue_aufnahmen`

State: count of unwatched recordings. Attribute `recordings`: `[{title, date}]`, newest first.

### `sensor.steuerung_aufnahmen_gesamt`

State: total recording count. Attributes: `by_status` (a count per `SCHEDULED`/`RECORDING`/`FINISHED`/`FAILED`), plus the same `recordings` list as above.

### Serial (series) recordings

No dedicated entity — managed entirely through `waipu.create_serial_recording`/`waipu.delete_serial_recording`, keyed by a program's `series_id` attribute (see `sensor.<station>_jetzt` above). **Experimental**, see [Services Reference](Services-Reference).
