# Automatisierungen und Skripte

🇬🇧 [English](Automations-and-Scripts)

> Die Beispiele unten nutzen Entity-IDs wie `sensor.ard_jetzt` (verlässlich —
> immer `<sender>_jetzt`/`_danach`) und, wo eine geräte-gruppierte Entity
> gebraucht wird (media_player, select, die Aufnahme-Sensoren), einen
> Platzhalter markiert mit `# passe an deine Entity-ID an` — die echte unter
> *Entwicklerwerkzeuge → Zustände* nachschauen, siehe den Hinweis in
> [Entities-Referenz](Entities-Referenz).

## Einen kurzen, spontanen Ausschnitt aufnehmen

`waipu.create_recording` und `waipu.stop_recording` funktionieren beide **ganz ohne Daten** — beide fallen automatisch auf den Sender zurück, den diese Integration gerade eingestellt hat (`media_player`/die Select-Entity). Wirklich ohne jede ID-Suche: Sender wählen, aufnehmen antippen, ein paar Minuten später stoppen antippen, fertig.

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

Oder in zwei getrennte Skripte/Buttons aufgeteilt, falls du den Stopp lieber manuell auslösen willst statt mit fixem Timer:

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

Beide Services akzeptieren weiterhin ganz normal explizites `station_id`/`recording_id`, falls übergeben — das hier ist nur eine optionale Abkürzung für "das, was gerade läuft". Setzt voraus, dass der Sender tatsächlich *über diese Integration* gewählt wurde (media_player `select_source` oder die Select-Entity) — ein Senderwechsel auf anderem Weg (die eigene Fernbedienung des Fernsehers) ist für uns nicht sichtbar, siehe [Entities-Referenz](Entities-Referenz).

## Eine Sendung für später am Tag aufnehmen (nicht nur "jetzt")

`waipu.create_recording` akzeptiert jede `program_id`, nicht nur die aktuell laufende — die ist nur der Standard, wenn man sie weglässt. Der Baustein für alles, was weiter draußen liegt, ist das `upcoming`-Attribut von `sensor.<sender>_danach`, eine Liste aus `{program_id, title, episode_title, start_time, series_id}` für alles im bereits geholten EPG-Fenster (bis zu 6h im Voraus) über das direkt nächste Programm hinaus.

**Skript: das N-te Vorschau-Programm eines Senders aufnehmen**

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

Mit `station_id: ard, index: 2` aufrufen, um das 3. nach "danach" gelistete Programm auf ARD aufzunehmen. Da `upcoming` auch `title`/`start_time` mitbringt, funktioniert dieselbe Vorlage auch in einer Benachrichtigung, um zu bestätigen, was tatsächlich geplant wurde:

```yaml
- service: notify.mobile_app_your_phone
  data:
    message: >-
      Aufnahme geplant: {{ state_attr('sensor.ard_danach', 'upcoming')[2].title }}
      um {{ state_attr('sensor.ard_danach', 'upcoming')[2].start_time }}
```

**Dashboard-Dropdown: eine Sendung per Name statt per Index wählen**

Eine [Vorlagen-`select`](https://www.home-assistant.io/integrations/select/#configuration-variables)-Entity kann dasselbe `upcoming`-Attribut in ein Dropdown verwandeln — ein Eintrag auswählen plant sofort die Aufnahme, kein Index-Zählen nötig:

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

`select.ard_sendung_aufnehmen` als Entities-/Dropdown-Karte zu einem Dashboard hinzufügen, und jeder Vorschau-Titel auf ARD wird zur Ein-Klick-Aufnahme. Für jeden gewünschten Sender eins duplizieren (oder eine allgemeinere Version bauen, gesteuert über ein `input_select` mit Sendern, falls du einen Picker für alle willst) — ein Titel, der zweimal im Fenster auftaucht, löst zur jeweils ersten `program_id` auf, was in der Praxis selten genug vorkommt, um bei den meisten Programmen egal zu sein.

## Eine ganze Serie aufnehmen

`waipu.create_serial_recording` braucht eine `series_id`, die aktuell laufende/kommende Programme schon mitbringen (siehe [Entities-Referenz](Entities-Referenz)) — die einfachste Version zeigt also einfach auf das, was gerade läuft:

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
          # program_id weggelassen — Standard: aktuell laufendes Programm
```

Um sie später wieder zu stoppen, braucht man nur die `series_id`, keine ID, die der Erstell-Aufruf zurückgegeben haben könnte — `waipu.delete_serial_recording` sucht die aktive Regel selbst:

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

Beide Services wurden ursprünglich per Reverse-Engineering aus dem Web-Client von waipu gebaut, ohne je eine echte Antwort gesehen zu haben — inzwischen sind aber beide live bestätigt funktionsfähig, siehe [Services-Referenz](Services-Referenz).

## Benachrichtigen, wenn eine neue Aufnahme fertig ist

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

## Dashboard: Liste der bereits aufgenommenen Sendungen

Das `recordings`-Attribut von `sensor.waipu_aufnahmen_aufnahmen_gesamt` enthält jede Aufnahme unabhängig vom Status, neueste zuerst — `status` ist eins von `SCHEDULED`, `RECORDING`, `FINISHED` oder `FAILED`. Jeder Eintrag hat außerdem `is_new`/`fully_watched`/`partially_watched`. `status` auf `FINISHED` filtern ergibt eine flache "bereits aufgenommen"-Liste, z. B. mit einer Markdown-Karte (den Filterwert gegen `RECORDING` tauschen für das, was gerade läuft, oder `SCHEDULED` für das, was geplant ist):

```yaml
type: markdown
title: Bereits aufgenommen
content: >-
  {% for r in state_attr('sensor.waipu_aufnahmen_aufnahmen_gesamt', 'recordings')
     | selectattr('status', 'eq', 'FINISHED') | list %}
  - **{{ r.title }}**{% if r.episode_title %} – {{ r.episode_title }}{% endif %} ({{ r.date }})
    {%- if r.is_new %} 🆕{% elif r.fully_watched %} ✓{% elif r.partially_watched %} ◐{% endif %}
  {% else %}
  Noch keine abgeschlossene Aufnahme.
  {% endfor %}
```

Das hängt eine Angesehen-Markierung (🆕 neu / ✓ komplett angesehen / ◐ teilweise angesehen) an jeden Titel — den `{%- if ... %}...{% endif %}`-Teil einfach weglassen, falls nicht gewünscht.

**Eine eigene Karte nur für Ungesehenes:** am einfachsten dieselbe Kartenart auf `sensor.waipu_aufnahmen_neue_aufnahmen` zeigen lassen statt auf `_aufnahmen_gesamt` — dessen `recordings`-Liste enthält schon nur neue, ansehbare Aufnahmen (keine geplanten), kein Vorlagen-Filter nötig:

```yaml
type: markdown
title: Ungesehene Aufnahmen
content: >-
  {% for r in state_attr('sensor.waipu_aufnahmen_neue_aufnahmen', 'recordings') %}
  - **{{ r.title }}**{% if r.episode_title %} – {{ r.episode_title }}{% endif %} ({{ r.date }})
  {% else %}
  Nichts Neues.
  {% endfor %}
```

(Um "ungesehen" mit einer weiteren Bedingung zu kombinieren, z. B. nur *fertige* ungesehene Aufnahmen, stattdessen die Liste von `sensor.waipu_aufnahmen_aufnahmen_gesamt` filtern: `| selectattr('status', 'eq', 'FINISHED') | selectattr('is_new')`.)

Der Aufnahme-Kalender (`calendar.waipu_aufnahmen`) listet ebenfalls jede Aufnahme, egal welchen Status — eine normale Kalenderkarte zeigt dasselbe ohne Vorlage, wenn man in ein vergangenes Datum blättert, nur eben einen Monat auf einmal statt als flache Liste.

**Direkt zur Aufnahmen-Ansicht auf dem Fernseher springen:** Auf Android TV macht genau das `button.waipu_wiedergabe_aufnahmen_offnen_android_tv` (Link `waipu://recordings`) — siehe [Entities-Referenz](Entities-Referenz#android-tv-shortcut-buttons). Apple TV kennt keine solchen Links (siehe [Fehlerbehebung und Einschränkungen](Fehlerbehebung-und-Einschraenkungen)) — `waipu.launch_on_apple_tv` öffnet die App nur auf dem letzten Stand.

## Aufnahme auf dem Fernseher abspielen

Nur Android TV. Ein Skript, das eine Aufnahme startet — von einer Karte aus mit der `recording_id` aus der `recordings`-Liste aufgerufen:

```yaml
script:
  waipu_aufnahme_abspielen:
    alias: "waipu: Aufnahme abspielen"
    fields:
      recording_id:
        description: recording_id aus dem recordings-Attribut
        example: "2115976245"
      mode:
        description: resume (fortsetzen) | beginning (von vorn) | details (nur Detailseite)
        example: resume
    sequence:
      - service: waipu.play_recording_on_android_tv
        data:
          recording_id: "{{ recording_id }}"
          mode: "{{ mode | default('resume') }}"
```

Für eine „Fortsetzen“/„Abspielen“-Beschriftung eignet sich `position_percentage` aus derselben Liste: `0` heißt noch nicht angefangen, alles darüber ist der Fortschritt in Prozent.

## Zu einem Sender springen, per Skript

Die Select-Entity zu nutzen macht das unabhängig davon, ob Apple TV oder Android TV konfiguriert ist, und unabhängig davon, was gerade schon auf dem media_player läuft:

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

`media_player.play_media` an der media_player-Entity mit `media_content_type: channel` und der Sender-ID (z. B. `zdf`) funktioniert genauso.
