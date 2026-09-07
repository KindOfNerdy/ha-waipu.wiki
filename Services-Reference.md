# Services Reference

🇩🇪 [Deutsch](Services-Referenz)

All seven services live under the `waipu` domain.

## `waipu.create_recording`

Schedules a cloud recording. Requires a DVR-enabled subscription (Perfect / Perfect Plus / O2 TV L/XL).

```yaml
service: waipu.create_recording
data:
  station_id: ard          # required — lower-case waipu station id
  program_id: "67ad0d26-…" # optional UUID — defaults to whatever's currently airing on that station
```

Not limited to the currently airing program — any known `program_id` works, e.g. one taken from a `sensor.<station>_danach`'s `upcoming` attribute. See [Automations and Scripts](Automations-and-Scripts).

## `waipu.delete_recording`

```yaml
service: waipu.delete_recording
data:
  recording_id: "1206434822"   # single id, or a list of ids
```

## `waipu.create_serial_recording`

**Experimental.** Records every future episode of a series, not just the given airing — uses a separate waipu API (`recording-scheduler.waipu.tv`) discovered in the web client, distinct from the regular recordings endpoint above. Requires a DVR-enabled subscription, and that the program actually has a `series_id` (a one-off broadcast doesn't).

Only the *request* shapes were ever observed (in the waipu web client's own code) — no real response was seen, so this hasn't been confirmed against a live series yet. If it doesn't behave as described, that's why.

```yaml
service: waipu.create_serial_recording
data:
  station_id: ard          # required
  program_id: "67ad0d26-…" # optional UUID of one episode — defaults to whatever's currently airing on that station; title and series_id are read from it
```

## `waipu.delete_serial_recording`

**Experimental**, same caveat as above. Stops a series recording rule — future episodes are always cancelled; already-finished or currently-recording episodes are only deleted if you ask for it.

```yaml
service: waipu.delete_serial_recording
data:
  series_id: "104121"                    # required — from a sensor's series_id attribute, e.g. sensor.<station>_jetzt
  delete_finished_recordings: false      # optional, default false
  delete_running_recordings: false       # optional, default false
```

Looks up the currently active rule for that `series_id` internally (there's no need to know the rule's own id — created by `create_serial_recording`, never exposed elsewhere).

## `waipu.launch_on_apple_tv`

Opens the waipu app on the Apple TV configured in the integration options. App launch only — no per-channel deep link, see [Troubleshooting and Limitations](Troubleshooting-and-Limitations).

```yaml
service: waipu.launch_on_apple_tv
```

## `waipu.launch_on_android_tv`

Opens the waipu app on the configured Android TV (via `androidtv_remote`). Same app-launch-only limitation as above.

```yaml
service: waipu.launch_on_android_tv
```

## `waipu.switch_channel_on_android_tv`

**Experimental.** Switches to an *exact* channel by sending its on-screen position as number-key presses — like using a physical remote's number pad.

```yaml
service: waipu.switch_channel_on_android_tv
data:
  station_id: swr_bw   # required
```

This only works if the *Channel number basis* option matches what the waipu app on the TV is currently displaying (all channels vs. favorites-only) — see [Android TV Channel Switching](Android-TV-Channel-Switching) for the full explanation and how to avoid switching to the wrong channel.
