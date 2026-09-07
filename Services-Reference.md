# Services Reference

All five services live under the `waipu` domain.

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
