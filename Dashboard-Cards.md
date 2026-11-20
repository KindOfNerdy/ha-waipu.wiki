# Dashboard Cards

🇩🇪 [Deutsch](Dashboard-Karten)

**Easiest: the built-in cards.** Since 2.3.0 the integration comes with five cards of its own, nothing extra to install: *waipu.tv Player* (`custom:waipu-card`, with `mode: full`, `compact` or `row`), *Now on TV* (`custom:waipu-channels-card`), *Recordings* (`custom:waipu-recordings-card`) the *TV guide* as a timeline (`custom:waipu-guide-card`) and *Reminders* (`custom:waipu-reminders-card`). Options in the [README](https://github.com/KindOfNerdy/ha-waipu/blob/main/README.en.md#dashboard-cards). The cards below work without them.

A handful of ready-to-adjust cards using only built-in Home Assistant card types — no HACS frontend cards required. Swap the entity ids for your own, see the note in [Entities Reference](Entities-Reference). More task-specific examples (a "record the Nth upcoming program" script, an "already recorded" list, a template dropdown to pick a program by name) live in [Automations and Scripts](Automations-and-Scripts).

## Compact channel overview

```yaml
type: glance
title: waipu – on now
entities:
  - entity: sensor.ard_jetzt
    name: ARD
  - entity: sensor.zdf_jetzt
    name: ZDF
  - entity: sensor.rtl_jetzt
    name: RTL
  - entity: sensor.sat_1_jetzt
    name: SAT.1
```

## One channel, in full (now / next / record button)

```yaml
type: grid
columns: 1
cards:
  - type: tile
    entity: sensor.ard_jetzt
    name: ARD – now
    icon: mdi:television-classic
  - type: tile
    entity: sensor.ard_danach
    name: ARD – next
    icon: mdi:skip-next
  - type: tile
    entity: button.ard_aktuelles_programm_aufnehmen
    name: Record now
    icon: mdi:record-rec
```

The record button starts disabled: turn it on under *Settings → Devices & services → waipu.tv → Entities*.

## Playback control

```yaml
type: media-control
entity: media_player.waipu_wiedergabe
```

Switch channels via "Browse media" → **Channels** or with next/previous; the source list is in the media_player's more-info dialog.

## "Restart" button, only when allowed

The conditional card can't check attributes, so first add a template helper: *Settings → Devices & services → Helpers → Create helper → Template → Template binary sensor*, name `waipu restart available`, state template:

```jinja
{{ state_attr('media_player.waipu_wiedergabe', 'restart_available') }}
```

Then:

```yaml
type: conditional
conditions:
  - condition: state
    entity: binary_sensor.waipu_restart_available
    state: "on"
card:
  type: button
  name: Restart
  icon: mdi:restart
  tap_action:
    action: perform-action
    perform_action: waipu.restart_program
```

Android TV only, see [Installation and Setup](Installation-and-Setup).

## Program details with FSK / rerun flag

Uses the `description`/`parental_guidance`/`rerun` attributes documented in [Entities Reference](Entities-Reference).

```yaml
type: markdown
content: >-
  ### {{ states('sensor.ard_jetzt') }}
  {{ state_attr('sensor.ard_jetzt', 'description') or 'No description available.' }}

  **Rating:** {{ state_attr('sensor.ard_jetzt', 'parental_guidance') or 'unknown' }}
  {% if state_attr('sensor.ard_jetzt', 'rerun') %}· *Rerun*{% endif %}
```

## Recordings calendar + counters

```yaml
type: vertical-stack
cards:
  - type: calendar
    entities:
      - calendar.waipu_aufnahmen
  - type: glance
    entities:
      - entity: sensor.waipu_aufnahmen_neue_aufnahmen
      - entity: sensor.waipu_aufnahmen_aufnahmen_gesamt
```

For a flat "already recorded" list instead of a month-at-a-time calendar view, see the Markdown-card example in [Automations and Scripts](Automations-and-Scripts#dashboard-list-of-already-recorded-shows).

## Android TV shortcuts as a button row

Only available once an Android TV remote entity is configured, see [Installation and Setup](Installation-and-Setup).

```yaml
type: horizontal-stack
cards:
  - type: button
    entity: button.waipu_wiedergabe_tv_offnen_android_tv
    name: TV
  - type: button
    entity: button.waipu_wiedergabe_epg_offnen_android_tv
    name: EPG
  - type: button
    entity: button.waipu_wiedergabe_aufnahmen_offnen_android_tv
    name: Recordings
  - type: button
    entity: button.waipu_wiedergabe_mediathek_offnen_android_tv
    name: Media library
```
