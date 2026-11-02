# Automations and Scripts

🇩🇪 [Deutsch](Automatisierungen-und-Skripte)

> Examples below use entity ids like `sensor.ard_jetzt` (reliable — always
> `<station>_jetzt`/`_danach`) and, where a device-grouped entity is
> needed (media_player, select, the recording sensors), a placeholder
> marked `# passe an deine Entity-ID an` — check *Developer Tools → States*
> for yours, see the note in [Entities Reference](Entities-Reference).

## Recording a quick, spontaneous clip

`waipu.create_recording` and `waipu.stop_recording` both work with **no data at all** — each defaults to whatever channel this integration currently has tuned (`media_player`/the select entity), so this is genuinely zero-lookup: tune to a channel, hit record, hit stop again a few minutes later, done.

```yaml
script:
  waipu_record_clip:
    alias: "waipu: kurzen Ausschnitt aufnehmen"
    sequence:
      - service: waipu.create_recording
      - delay:
          minutes: 5
      - service: waipu.stop_recording
```

Or split into two separate scripts/buttons if you'd rather trigger the stop manually instead of on a fixed timer:

```yaml
script:
  waipu_clip_start:
    alias: "waipu: Mitschnitt starten"
    sequence:
      - service: waipu.create_recording
  waipu_clip_stop:
    alias: "waipu: Mitschnitt stoppen"
    sequence:
      - service: waipu.stop_recording
```

Both services fall back to the ordinary explicit `station_id`/`recording_id` if you pass them — this is purely an optional shortcut for whatever's currently on. Requires the channel to actually have been selected *through* this integration (media_player `select_source` or the select entity) — switching channels some other way (the TV's own remote) isn't visible to us, see [Entities Reference](Entities-Reference).

## Recording something later today (not just "now")

`waipu.create_recording` accepts any `program_id`, not just whatever's currently airing — that's only the default when you omit it. The building block for anything further out is `sensor.<station>_danach`'s `upcoming` attribute, a list of `{program_id, title, episode_title, start_time, series_id}` for everything in the already-fetched EPG window (up to 6h ahead) beyond the immediate next program.

**Script: record the Nth upcoming program on a channel**

```yaml
script:
  waipu_record_upcoming:
    alias: "waipu: Sendung aus der Vorschau aufnehmen"
    fields:
      station_id:
        description: waipu station id, e.g. ard
        example: ard
      index:
        description: Position in der upcoming-Liste (0 = die nächste danach)
        example: 0
    sequence:
      - service: waipu.create_recording
        data:
          station_id: "{{ station_id }}"
          program_id: >-
            {{ state_attr('sensor.' ~ station_id ~ '_danach', 'upcoming')[index | int].program_id }}
```

Call it with `station_id: ard, index: 2` to record the 3rd program listed after "danach" on ARD. Since `upcoming` also carries `title`/`start_time`, the same template works in a notification to confirm what actually got scheduled:

```yaml
- service: notify.mobile_app_your_phone
  data:
    message: >-
      Aufnahme geplant: {{ state_attr('sensor.ard_danach', 'upcoming')[2].title }}
      um {{ state_attr('sensor.ard_danach', 'upcoming')[2].start_time }}
```

**Dashboard dropdown: pick a program by name instead of by index**

A [template `select`](https://www.home-assistant.io/integrations/select/#configuration-variables) entity can turn the same `upcoming` attribute into a dropdown — picking an entry immediately schedules the recording, no index-counting required:

```yaml
template:
  - select:
      - name: "ARD Sendung aufnehmen"
        unique_id: waipu_ard_pick_recording
        state: "Sendung wählen …"
        options: >-
          {{ state_attr('sensor.ard_danach', 'upcoming')
             | map(attribute='title') | list }}
        select_option:
          - service: waipu.create_recording
            data:
              station_id: ard
              program_id: >-
                {{ state_attr('sensor.ard_danach', 'upcoming')
                   | selectattr('title', 'eq', option)
                   | map(attribute='program_id') | first }}
```

Add `select.ard_sendung_aufnehmen` to a dashboard as an entities/dropdown card, and every upcoming title on ARD becomes a one-click recording. Duplicate one per channel you want this for (or build a more generic version driven by an `input_select` of channels, if you want one picker for all of them) — a title that appears twice in the window resolves to whichever `program_id` comes first, which is rare enough in practice not to matter for most schedules.

## Recording a whole series

`waipu.create_serial_recording` needs a `series_id`, which currently airing/upcoming programs already carry (see [Entities Reference](Entities-Reference)) — so the simplest version just points at whatever's on now:

```yaml
script:
  waipu_record_series:
    alias: "waipu: Serie aufnehmen"
    fields:
      station_id:
        description: waipu station id, e.g. ard
        example: ard
    sequence:
      - service: waipu.create_serial_recording
        data:
          station_id: "{{ station_id }}"
          # program_id omitted — defaults to whatever's airing right now
```

To stop it again later, you only need the `series_id`, not any id the create call may have returned — `waipu.delete_serial_recording` looks up the active rule itself:

```yaml
script:
  waipu_stop_series_recording:
    alias: "waipu: Serien-Aufnahme beenden"
    fields:
      series_id:
        description: series_id des Programms, z. B. aus sensor.<sender>_jetzt
        example: "104121"
      also_delete_finished:
        description: Bereits aufgenommene Folgen mit löschen?
        default: false
    sequence:
      - service: waipu.delete_serial_recording
        data:
          series_id: "{{ series_id }}"
          delete_finished_recordings: "{{ also_delete_finished }}"
```

Both services were originally reverse-engineered from waipu's web client without ever seeing a real response, but both have since been confirmed working live — see [Services Reference](Services-Reference).

## Notify when a new recording finishes

```yaml
automation:
  - alias: "waipu: neue Aufnahme fertig"
    trigger:
      - platform: state
        entity_id: sensor.waipu_aufnahmen_neue_aufnahmen   # passe an deine Entity-ID an
    condition:
      - condition: template
        value_template: "{{ trigger.to_state.state | int > trigger.from_state.state | int }}"
    action:
      - service: notify.mobile_app_your_phone
        data:
          message: >-
            Neue Aufnahme: {{ state_attr(trigger.entity_id, 'recordings')[0].title }}
```

## Dashboard: list of already-recorded shows

`sensor.waipu_aufnahmen_aufnahmen_gesamt`'s `recordings` attribute holds every recording regardless of status, newest first — `status` is one of `SCHEDULED`, `RECORDING`, `FINISHED`, or `FAILED`. Each entry also carries `is_new`/`fully_watched`/`partially_watched`. Filter `status` down to `FINISHED` for a flat "already recorded" list, e.g. with a Markdown card (swap the filter value for `RECORDING` to list what's currently taping, or `SCHEDULED` for what's queued up):

```yaml
type: markdown
title: Already recorded
content: >-
  {% for r in state_attr('sensor.waipu_aufnahmen_aufnahmen_gesamt', 'recordings')
     | selectattr('status', 'eq', 'FINISHED') | list %}
  - **{{ r.title }}**{% if r.episode_title %} – {{ r.episode_title }}{% endif %} ({{ r.date }})
    {%- if r.is_new %} 🆕{% elif r.fully_watched %} ✓{% elif r.partially_watched %} ◐{% endif %}
  {% else %}
  Nothing finished yet.
  {% endfor %}
```

That adds a watched-status marker (🆕 new / ✓ fully watched / ◐ partially watched) after each title — drop the `{%- if ... %}...{% endif %}` part again if you don't want it.

**A separate card for just the unwatched ones:** simplest is pointing the same kind of card at `sensor.waipu_aufnahmen_neue_aufnahmen` instead — its `recordings` list already holds only new recordings you can watch (no scheduled ones), no template filter needed:

```yaml
type: markdown
title: Unwatched recordings
content: >-
  {% for r in state_attr('sensor.waipu_aufnahmen_neue_aufnahmen', 'recordings') %}
  - **{{ r.title }}**{% if r.episode_title %} – {{ r.episode_title }}{% endif %} ({{ r.date }})
  {% else %}
  Nothing new.
  {% endfor %}
```

(To combine "unwatched" with another condition, e.g. only *finished* unwatched recordings, filter `sensor.waipu_aufnahmen_aufnahmen_gesamt`'s list instead: `| selectattr('status', 'eq', 'FINISHED') | selectattr('is_new')`.)

The recordings calendar (`calendar.waipu_aufnahmen`) lists every recording too, any status — a standard calendar card browsed to a past date shows the same thing without templating, just one month at a time instead of a flat list.

**Jumping straight to the recordings screen on the TV itself:** on Android TV, `button.waipu_wiedergabe_aufnahmen_offnen_android_tv` does exactly that (link `waipu://recordings`) — see [Entities Reference](Entities-Reference#android-tv-shortcut-buttons). Apple TV knows no such links (see [Troubleshooting and Limitations](Troubleshooting-and-Limitations)) — `waipu.launch_on_apple_tv` only opens the app to wherever it last was.

## Playing a recording on the TV

Android TV only. A script that starts a recording — called from a card with the `recording_id` from the `recordings` list:

```yaml
script:
  waipu_play_recording:
    alias: "waipu: play recording"
    fields:
      recording_id:
        description: recording_id from the recordings attribute
        example: "2115976245"
      mode:
        description: resume | beginning (from the start) | details (detail page only)
        example: resume
    sequence:
      - service: waipu.play_recording_on_android_tv
        data:
          recording_id: "{{ recording_id }}"
          mode: "{{ mode | default('resume') }}"
```

For a "Resume" vs. "Play" label, use `position_percentage` from the same list: `0` means not started yet, anything above is the progress in percent.

## Jump to a channel from a script

Using the select entity keeps this independent of whether Apple TV or Android TV is configured, and independent of whatever's already showing on the media_player:

```yaml
script:
  waipu_watch:
    alias: "waipu: Sender schauen"
    fields:
      channel:
        description: Anzeigename des Senders, genau wie im Dropdown
        example: "Das Erste"
    sequence:
      - service: select.select_option
        target:
          entity_id: select.waipu_wiedergabe_sender_wahlen   # passe an deine Entity-ID an
        data:
          option: "{{ channel }}"
```

`media_player.play_media` on the media_player entity with `media_content_type: channel` and the station id (e.g. `zdf`) works the same way.
