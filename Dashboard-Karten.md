# Dashboard-Karten

🇬🇧 [English](Dashboard-Cards)

**Am einfachsten: die eingebauten Karten.** Seit 2.3.0 bringt die Integration fünf eigene Karten mit, ohne zusätzliche Installation: *waipu.tv Player* (`custom:waipu-card`, mit `mode: full`, `compact` oder `row`), *Jetzt im TV* (`custom:waipu-channels-card`), *Aufnahmen* (`custom:waipu-recordings-card`) *Programm* als Zeitleiste (`custom:waipu-guide-card`) und *Erinnerungen* (`custom:waipu-reminders-card`). Optionen im [README](https://github.com/KindOfNerdy/ha-waipu#dashboard-karten). Die Karten unten kommen ohne sie aus.

Ein paar direkt anpassbare Karten, nur mit eingebauten Home-Assistant-Kartentypen — keine HACS-Frontend-Cards nötig. Entity-IDs auf deine eigenen anpassen, siehe der Hinweis in [Entities-Referenz](Entities-Referenz). Weitere aufgabenspezifische Beispiele (ein Skript für "die n-te Sendung aus der Vorschau aufnehmen", eine "bereits aufgenommen"-Liste, ein Vorlagen-Dropdown zur Sendungsauswahl per Name) stehen in [Automatisierungen und Skripte](Automatisierungen-und-Skripte).

## Kompakte Kanalübersicht

```yaml
type: glance
title: waipu – Was läuft?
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

## Ein Sender komplett (jetzt / danach / Aufnahme-Button)

```yaml
type: grid
columns: 1
cards:
  - type: tile
    entity: sensor.ard_jetzt
    name: ARD – jetzt
    icon: mdi:television-classic
  - type: tile
    entity: sensor.ard_danach
    name: ARD – danach
    icon: mdi:skip-next
  - type: tile
    entity: button.ard_aktuelles_programm_aufnehmen
    name: Jetzt aufnehmen
    icon: mdi:record-rec
```

Der Aufnahme-Button ist zunächst deaktiviert: unter *Einstellungen → Geräte & Dienste → waipu.tv → Entities* einschalten.

## Wiedergabe-Steuerung

```yaml
type: media-control
entity: media_player.waipu_wiedergabe
```

Sender wechselst du über „Medien durchsuchen“ → **Sender** oder mit Weiter/Zurück; die Liste der Quellen steht im Detail-Dialog des media_players.

## „Von vorn“-Knopf, nur wenn erlaubt

Die Bedingungskarte kann keine Attribute prüfen, deshalb zuerst einen Template-Helfer anlegen: *Einstellungen → Geräte & Dienste → Helfer → Helfer erstellen → Template → Template-Binärsensor*, Name `waipu Restart möglich`, Zustandsvorlage:

```jinja
{{ state_attr('media_player.waipu_wiedergabe', 'restart_available') }}
```

Dann:

```yaml
type: conditional
conditions:
  - condition: state
    entity: binary_sensor.waipu_restart_moglich
    state: "on"
card:
  type: button
  name: Von vorn
  icon: mdi:restart
  tap_action:
    action: perform-action
    perform_action: waipu.restart_program
```

Nur Android TV, siehe [Installation und Einrichtung](Installation-und-Einrichtung).

## Programmdetails mit FSK/Wiederholungs-Kennzeichnung

Nutzt die `description`/`parental_guidance`/`rerun`-Attribute, dokumentiert in [Entities-Referenz](Entities-Referenz).

```yaml
type: markdown
content: >-
  ### {{ states('sensor.ard_jetzt') }}
  {{ state_attr('sensor.ard_jetzt', 'description') or 'Keine Beschreibung verfügbar.' }}

  **FSK:** {{ state_attr('sensor.ard_jetzt', 'parental_guidance') or 'unbekannt' }}
  {% if state_attr('sensor.ard_jetzt', 'rerun') %}· *Wiederholung*{% endif %}
```

## Aufnahmen-Kalender + Zähler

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

Für eine flache "bereits aufgenommen"-Liste statt einer monatsweisen Kalenderansicht: siehe das Markdown-Karten-Beispiel in [Automatisierungen und Skripte](Automatisierungen-und-Skripte#dashboard-liste-der-bereits-aufgenommenen-sendungen).

## Android-TV-Shortcuts als Button-Reihe

Nur verfügbar, sobald eine Android-TV-remote-Entity konfiguriert ist, siehe [Installation und Einrichtung](Installation-und-Einrichtung).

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
    name: Aufnahmen
  - type: button
    entity: button.waipu_wiedergabe_mediathek_offnen_android_tv
    name: Mediathek
```
