# Services Reference

🇩🇪 [Deutsch](Services-Referenz)

All eight services live under the `waipu` domain.

## `waipu.create_recording`

Schedules a cloud recording. Requires a DVR-enabled subscription (Perfect / Perfect Plus / O2 TV L/XL).

```yaml
service: waipu.create_recording
data:
  station_id: ard          # optional — defaults to the channel this integration
                            # currently has tuned (media_player); requires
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

Combined with `create_recording` (both calls with no data at all), this is the whole "spontaneously record just a few minutes of whatever's on right now" workflow — no id lookups needed for either step, as long as the channel was tuned to via this integration (media_player). See [Automations and Scripts](Automations-and-Scripts) for a worked example.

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

Starts the live program currently on the Android TV over from its beginning — waipu's "restart". Android TV only; the Google Cast entity isn't needed for it. Some programs don't allow it (waipu forbids seeking there, e.g. on ProSieben/SAT.1) — the call then fails with a message; the waipu player's `restart_available` attribute tells beforehand.

```yaml
service: waipu.restart_program
```

Recordings and waiputhek movies don't need a service for this: drag the waipu player's progress bar all the way to the left (in automations: `media_player.media_seek` with `seek_position: 0`).

## `waipu.add_reminder`

Remind and switch: a push to the targets from the options a few minutes before, and at the start the TV switches to the channel. Three kinds:

- **one program** — `station_id` + `program_id`; the reminder is gone afterwards
- **every episode of a series** — add `series: true`; covers the episodes on that channel as far as the guide reaches
- **schedule** — `station_id` + `time` (+ `days`, empty = every day); with `once: true` only the next time, then off

`switch: false` only reminds and leaves the TV where it is. Returns the reminder (`response_variable`). Adding the same reminder twice doesn't make a second one.

```yaml
service: waipu.add_reminder
data:
  station_id: zdf
  time: "19:00"
  days: [mon, tue, wed, thu, fri]
```

The push offers *Don't switch* (this time only) and *Stop reminding* (series and schedules). For your own automations the `waipu_reminder` event fires with `phase` (`upcoming` at the lead time, `start` at the start), `reminder_id`, `kind` (`program`/`series`/`schedule`), `station_id`, `station`, `title`, `program_id`, `start` and `switch`.

## `waipu.update_reminder`

Turns a reminder on or off (`enabled`), changes *Switch at start* (`switch`) or skips the next time (`skip_next: true`, back with `false`). The `reminder_id` is in the `reminders` attribute of the *Reminders* sensor.

## `waipu.remove_reminder`

Deletes a reminder (`reminder_id`).
