# Automations and Scripts

## Recording something later today (not just "now")

`waipu.create_recording` accepts any `program_id`, not just whatever's currently airing — that's only the default when you omit it. The building block for anything further out is `sensor.<station>_danach`'s `upcoming` attribute, a list of `{program_id, title, start_time}` for everything in the already-fetched EPG window (up to 6h ahead) beyond the immediate next program.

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

A dashboard could pair this with an `input_select` populated from the same attribute (via a template sensor or a dashboard card that reads it directly) to pick a program by name instead of by index — not built into the integration itself, since the useful shape of that picker depends a lot on the dashboard.

## Notify when a new recording finishes

```yaml
automation:
  - alias: "waipu: neue Aufnahme fertig"
    trigger:
      - platform: state
        entity_id: sensor.steuerung_neue_aufnahmen
    condition:
      - condition: template
        value_template: "{{ trigger.to_state.state | int > trigger.from_state.state | int }}"
    action:
      - service: notify.mobile_app_your_phone
        data:
          message: >-
            Neue Aufnahme: {{ state_attr('sensor.steuerung_neue_aufnahmen', 'recordings')[0].title }}
```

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
          entity_id: select.steuerung_sender_wahlen
        data:
          option: "{{ channel }}"
```

`media_player.select_source` on `media_player.waipu_tv_wiedergabe` works the same way and takes the same channel names — pick whichever entity your dashboard already uses.
