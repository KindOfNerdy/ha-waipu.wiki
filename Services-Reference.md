# Services Reference

🇩🇪 [Deutsch](Services-Referenz)

All eight services live under the `waipu` domain.

## `waipu.create_recording`

Schedules a cloud recording. Requires a DVR-enabled subscription (Perfect / Perfect Plus / O2 TV L/XL).

```yaml
service: waipu.create_recording
data:
  station_id: ard          # optional — defaults to the channel this integration
                            # currently has tuned (media_player/select); requires
                            # a channel to have actually been selected that way
  program_id: "67ad0d26-…" # optional UUID — defaults to whatever's currently airing on that station
```

Not limited to the currently airing program — any known `program_id` works, e.g. one taken from a `sensor.<station>_danach`'s `upcoming` attribute. See [Automations and Scripts](Automations-and-Scripts).

## `waipu.stop_recording`

Stops an actively-recording (status `RECORDING`) recording early — what's been captured so far is kept as a shorter `FINISHED` recording, unlike `delete_recording` which discards it entirely.

```yaml
service: waipu.stop_recording
data:
  recording_id: "1206434822"   # optional — defaults to the running recording
                                # on the channel this integration currently has tuned
```

Combined with `create_recording` (both calls with no data at all), this is the whole "spontaneously record just a few minutes of whatever's on right now" workflow — no id lookups needed for either step, as long as the channel was tuned to via this integration (media_player/select). See [Automations and Scripts](Automations-and-Scripts) for a worked example.

## `waipu.delete_recording`

```yaml
service: waipu.delete_recording
data:
  recording_id: "1206434822"   # single id, or a list of ids
```

## `waipu.create_serial_recording`

Records every future episode of a series, not just the given airing — uses a separate waipu API (`recording-scheduler.waipu.tv`) discovered in the web client, distinct from the regular recordings endpoint above. Requires a DVR-enabled subscription, and that the program actually has a `series_id` (a one-off broadcast doesn't). Confirmed working live.

```yaml
service: waipu.create_serial_recording
data:
  station_id: ard          # required
  program_id: "67ad0d26-…" # optional UUID of one episode — defaults to whatever's currently airing on that station; title and series_id are read from it
```

## `waipu.delete_serial_recording`

Stops a series recording rule — future episodes are always cancelled; already-finished or currently-recording episodes are only deleted if you ask for it. Confirmed working live.

```yaml
service: waipu.delete_serial_recording
data:
  series_id: "104121"                    # required — from a sensor's series_id attribute, e.g. sensor.<station>_jetzt
  delete_finished_recordings: false      # optional, default false
  delete_running_recordings: false       # optional, default false
```

Looks up the currently active rule for that `series_id` internally (there's no need to know the rule's own id — created by `create_serial_recording`, never exposed elsewhere).

## `waipu.launch_on_apple_tv`

Opens the waipu app on the Apple TV configured in the integration options. App launch only — no channel links are known for the tvOS app, see [Troubleshooting and Limitations](Troubleshooting-and-Limitations).

```yaml
service: waipu.launch_on_apple_tv
```

## `waipu.launch_on_android_tv`

Opens the waipu app on the configured Android TV (via `androidtv_remote`). With `station_id` straight onto that channel, without it via the *waipu app link* from the options.

```yaml
service: waipu.launch_on_android_tv
data:
  station_id: zdf   # optional
```

## `waipu.switch_channel_on_android_tv`

Switches straight to a channel — whether the TV is off, another app is running, or waipu is already open. Works for every channel in your package, even without an HA entity for it. media_player and channel picker show the new channel afterwards.

```yaml
service: waipu.switch_channel_on_android_tv
data:
  station_id: swr_bw   # required
```

Details: [Android TV Channel Switching](Android-TV-Channel-Switching).

## `waipu.open_program_on_android_tv`

Opens an EPG program's detail page on the Android TV — with live TV, restart (for running programs), record and reminder. With `autoplay: true` the program plays directly (live, for a running program).

```yaml
service: waipu.open_program_on_android_tv
data:
  station_id: zdf            # optional — default: the tuned channel
  program_id: "ad8375c7-…"   # optional — default: the running program; from the now/next sensors (also upcoming) or the recordings calendar
  autoplay: false            # optional — true: play instead of the detail page
```

## `waipu.play_recording_on_android_tv`

Opens a cloud recording right on the Android TV. The recording must be finished or currently recording (`FINISHED`/`RECORDING`, not `SCHEDULED`/`FAILED`).

```yaml
service: waipu.play_recording_on_android_tv
data:
  recording_id: "2115976245"   # required — from the recordings attribute of the recording sensors
  mode: resume                 # optional: resume (default) | beginning | details
  position: 600                # optional: play from second 600 (wins over mode)
```

- `resume` — continue where you left off
- `beginning` — play from the start
- `details` — just open the detail page, without playing

## `waipu.restart_program`

Starts the live program currently on the Android TV over from its beginning — waipu's "restart". Needs the TV's Google Cast entity (*Configure → Android TV*). Some programs don't allow it (waipu forbids seeking there, e.g. on ProSieben/SAT.1) — the call then fails with a message; the waipu player's `restart_available` attribute tells beforehand.

```yaml
service: waipu.restart_program
```

Recordings and waiputhek movies don't need a service for this: drag the waipu player's progress bar all the way to the left (in automations: `media_player.media_seek` with `seek_position: 0`).

