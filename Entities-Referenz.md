# Entities-Referenz

🇬🇧 [English](Entities-Reference)

> Die Entity-IDs unten sind beispielhaft, nicht garantiert — sie hängen von
> deiner Einrichtungs-Historie ab (das Umbenennen eines Geräts benennt
> bereits angelegte Entity-IDs nicht um). Die tatsächlichen unter
> *Entwicklerwerkzeuge → Zustände* nachschauen; die sender-spezifischen
> (`sensor.<sender>_jetzt` etc.) sind verlässlich, da `<sender>` immer die
> waipu-Sender-ID ist. Die Beispiele gehen von einem deutschsprachigen Home
> Assistant aus; auf Englisch heißen neu angelegte Entities z. B. `_now`
> statt `_jetzt`.

## Gerät: waipu Senderübersicht

Ein Satz pro Sender aus der *Senderauswahl* — deine live-Favoriten (Modus *Favoriten*) oder die unter *Sichtbare Sender* gewählten (Modus *Alle Sender*).

### `sensor.<sender>_jetzt`

Zustand: Titel des aktuell laufenden Programms. `entity_picture`: das Vorschaubild der Sendung, sonst das Sender-Logo. Wechselt exakt zur bekannten `stop_time`/`start_time` um, nicht erst beim nächsten Coordinator-Poll (alle 5 Minuten) — ein Timer wird bei jeder EPG-Aktualisierung neu auf diesen Zeitpunkt gesetzt, planmäßige Übergänge landen also pünktlich, auch mit zwischengespeicherten EPG-Daten.

Attribute:

| Attribut | Hinweise |
|---|---|
| `program_id`, `station_id` | |
| `start_time`, `stop_time` | ISO-Zeitstempel |
| `duration_minutes` | |
| `episode_title`, `genre`, `series_id` | `series_id` wird für `waipu.create_serial_recording`/`waipu.delete_serial_recording` benötigt — siehe [Services-Referenz](Services-Referenz) |
| `recording_forbidden` | Sender-seitige Einschränkung — diese Sendung kann nicht aufgenommen werden |
| `description` | Sendungstext. Wird separat pro Programm-ID geholt, kann direkt nach einem Programmwechsel kurz fehlen |
| `parental_guidance` | FSK-Einstufung, z. B. `fsk-0`, `fsk-16` |
| `rerun` | Ob es eine Wiederholung ist |

### `sensor.<sender>_danach`

Gleiche Form wie `_jetzt`, für das nächste Programm, plus:

| Attribut | Hinweise |
|---|---|
| `upcoming` | Liste aus `{program_id, title, episode_title, start_time, series_id}` für alles, was weiter draußen im bereits geholten EPG-Fenster liegt (bis zu 6h im Voraus), über dieses eine Programm hinaus (`episode_title`/`series_id` sind `None`, wenn nicht zutreffend). `program_id` hier kann direkt in `waipu.create_recording` genutzt werden, `series_id` in `waipu.create_serial_recording` — siehe [Automatisierungen und Skripte](Automatisierungen-und-Skripte). |

### Der sender-spezifische Aufnahme-Button

Plant eine Cloud-Aufnahme für das, was gerade auf diesem Sender läuft. Standardmäßig deaktiviert (unter *Entities* einschalten). Nur bei DVR-fähigem Abo angelegt; nicht verfügbar, wenn gerade nichts läuft oder das Programm `recording_forbidden` ist.

## Gerät: waipu Wiedergabe

TV-Wiedergabesteuerung — ein Satz pro Konfigurationseintrag, unabhängig davon, wie viele Sender ausgewählt sind.

### Die media_player-Entity

Kein echter Player — waipu-Streams sind Widevine-DRM-geschützt, HA kann sie nicht abspielen. Das ist eine *Steueroberfläche*, die Aktionen an den konfigurierten Fernseher weiterreicht.

- **Medien-Browser** („Medien durchsuchen“): Ordner *Aufnahmen* (alle abspielbaren Aufnahmen, Serien mit mehreren Folgen als Unterordner; nur Android TV mit DVR-Abo) *Sender* und *Programm* (laufende und kommende Sendungen pro Sender; laufende spielt live, kommende bietet Details am TV, Folge/Serie aufnehmen bzw. Aufnahme abbrechen / Serien-Aufnahme beenden). Antippen spielt ab bzw. schaltet um, siehe [Android-TV-Senderwechsel](Android-TV-Senderwechsel).
- **`source_list`** — die Bereiche der waipu-App: **Live-TV**, **Aufnahmen**, **EPG** (beim gerade eingestellten Sender), **Mediathek** (Android TV; auf Apple TV nur *Live-TV*, das die App öffnet). **`select_source`** springt direkt in den Bereich; Sender wählt man über den Medien-Browser oder `play_media`. Ein Sendername als Quelle funktioniert weiterhin (für Automatisierungen aus Versionen vor 1.8).
- **`turn_on`** stellt den Sender wieder her, der vor dem letzten `turn_off` gewählt war. **`turn_off`** schaltet den echten Fernseher aus.
- **Lautstärke rauf/runter/stumm**: an den echten Fernseher weitergereicht. Auf Apple TV werden Lautstärke-Pegel und Stumm-Status auch von dort zurückgelesen. Auf Android TV gibt es keinen absoluten Pegel, nur diskrete Tasten.
- **Weiter-/Zurück-Taste (Skip-Symbole)**, nur Android TV: nächster/vorheriger Sender aus deiner Senderliste, am Ende geht es wieder von vorn los. Siehe [Android-TV-Senderwechsel](Android-TV-Senderwechsel).
- **Pause/Play** (Android TV): über die Pause-Taste der Fernbedienung. Bei einer Live-Sendung, die waipu nicht pausieren lässt, wird das nicht angeboten. **Springen** in Aufnahmen und live innerhalb der laufenden Sendung (`media_seek` mit einer Unix-Zeit; ab „jetzt“ wieder live) — beides per Deep-Link, waipu lädt dabei kurz neu. In der waiputhek geht Springen nicht. `state` ist `paused`, solange waipu pausiert (braucht die ADB-Entität).
- **`state`** wird live von der echten TV-Entity gelesen — wird der Fernseher anders ausgeschaltet (eigene Fernbedienung, andere Automatisierung, HDMI-CEC, ...), spiegelt sich das auch hier wider. Auf Android TV folgen `state`/Quelle/Medieninfo außerdem dem `current_activity`-Attribut der `androidtv_remote`-Entity: waipu anders zu öffnen setzt `state` auf `playing`, zu einer anderen App zu wechseln (Netflix, ...) setzt ihn zurück auf `idle` — das erkennt nur, *dass* waipu offen ist, nie *welcher* Sender.

Attribute: `station_id`, `program_id`, `start_time`, `stop_time`, `episode_title` (von dem, was vermutlich gerade läuft), `target_apple_tv`/`target_android_tv` (je nachdem, was konfiguriert ist), `recordable` (live: ob sich die laufende Sendung aufnehmen lässt — Abo, Sender und Sendung erlauben es), `channels` (deine Senderliste als `{id, name, logo}` in der Reihenfolge von Weiter/Zurück — für eigene Dashboard-Karten mit Senderauswahl; wird nicht im Verlauf gespeichert). Auf Android TV außerdem `restart_available` (live: ob [`waipu.restart_program`](Services-Referenz#waipurestart_program) bei der laufenden Sendung erlaubt ist). `timeshift_minutes` / `timeshift_seconds` (live nach Pause, Restart oder Sprung: wie weit hinter Live; Pausen nur mit ADB-Entität). Bei einer Aufnahme außerdem `recording_id` und `recording_station_id`; mit ADB-Entität `media_position`/`media_duration` bei Aufnahmen.

#### Was gerade läuft (ADB)

`androidtv_remote` meldet nur, *dass* waipu vorn ist, nie was es abspielt. Der Fernseher selbst weiß es und lässt sich über die Integration [Android Debug Bridge](https://www.home-assistant.io/integrations/androidtv/) fragen — er verrät allerdings nur den Titel und wie weit es ist, keinen Sender. Den Rest ermittelt die Integration: Ein Live-Titel wird im Programm gesucht (zu dem Zeitpunkt, den du gerade siehst, damit klappt auch Restart), alles andere mit deinen Aufnahmen abgeglichen, und was keine Aufnahme ist, ist ein Film aus der waiputhek. Ist der `media_player` des Fernsehers aus dieser Integration unter *Konfigurieren → Android TV* als *ADB-Entität* ausgewählt, zeigt die Karte:

| Am Fernseher läuft | Quelle | Die Karte zeigt |
|---|---|---|
| Live-TV | *Live-TV* | Sender und Sendung — auch nach einem Senderwechsel am Fernseher selbst |
| Live mit Pause oder Restart | *Live-TV* | die Sendung auf dem Bildschirm und `timeshift_minutes` (wie weit hinter Live) |
| eine Aufnahme | *Aufnahmen* | Titel, Sender, von dem sie stammt, Fortschrittsbalken |
| ein Film aus der waiputhek | *Mediathek* | Titel |

Der Fernseher wird alle paar Sekunden gefragt, solange waipu vorn ist: Ein Senderwechsel am Fernseher erscheint deshalb nach wenigen Sekunden, alles aus HA Gestartete sofort. Werbung ist nicht erkennbar — während eines Werbeblocks meldet der Fernseher die Sendung, und die Position zählt weiter. Läuft eine Sendung gleichzeitig auf mehreren Sendern, gewinnt der davon zuletzt gesehene; hast du keinen davon vorher gesehen, steht nur der Titel da.

### Android-TV-Shortcut-Buttons

Nur angelegt, sobald eine **Android-TV remote-Entity** konfiguriert ist — vier Buttons, die zur Live-TV-Ansicht, zum EPG (beim gerade eingestellten Sender), zu den Aufnahmen und zur Mediathek springen — dieselben Bereiche wie die Quellen des media_players.

Praktisch für ein Dashboard, das per Tap zwischen Bereichen wechselt, ohne dass dazwischen etwas erst laden muss — für einen bestimmten Sender oder eine Aufnahme gibt es die Services, siehe [Android-TV-Senderwechsel](Android-TV-Senderwechsel).

### Erinnerungen

Zustand: wann die nächste Erinnerung startet (Zeitstempel). Attribute: `reminders` — alle Erinnerungen mit `id`, `kind` (`program`/`series`/`schedule`), Sender, Titel bzw. Uhrzeit und Wochentagen, `switch`, `enabled` und `next`; `upcoming` — die nächsten Termine mit `skipped`, wenn das nächste Mal ausgelassen wird. Siehe [`waipu.add_reminder`](Services-Referenz#waipuadd_reminder).

## Gerät: waipu Aufnahmen

Aufnahme-Verwaltung — abgetrennt von "waipu Wiedergabe" (das ist reine TV-Wiedergabesteuerung), da es ein eigenständiges Thema ist. Alle Entities hier brauchen ein DVR-fähiges Abo.

### Der Aufnahmen-Kalender

Jede geplante / laufende / fertige Cloud-Aufnahme als HA-Kalender.

Die Event-Beschreibung beginnt mit dem Episodentitel und dem echten Sendungstext (separat geholt, kann direkt nach einer neu geplanten Aufnahme kurz fehlen), dann Status/Sender/Fortschritt, dann Angesehen-Status (`Angesehen` / `Teilweise angesehen` / `Neu`).

Die eigenen Attribute der Entity (spiegeln dieselbe nächste/aktuelle Aufnahme wie `event`, da HA-Kalender-Entities nur die Zustands-Attribute eines Events liefern) enthalten dieselben Fakten als saubere Einzelfelder statt nur der Freitext-Beschreibung:

`recording_id`, `program_id`, `series_id`, `station_id`, `station_display`, `status`, `episode_title`, `season`, `episode`, `genre`, `position_percentage`, `fully_watched`, `partially_watched`, `is_new`, `description`, `parental_guidance`, `rerun`.

`series_id` ist `None`, solange die nächste/aktuelle Aufnahme nicht Teil einer Serie ist — genau das braucht `waipu.delete_serial_recording`, siehe unten.

### Aufnahme-Sensoren

- **Ungesehene Aufnahmen** — Zustand: Anzahl. Attribut `recordings`: `[{title, episode_title, date, status, is_new, fully_watched, partially_watched, position_percentage, image, station_id, recording_id, series_id, recording_group, season, episode, description}]`, neueste zuerst, jede Folge einer Serie einzeln (gleiche `recording_group`); `description` ist der Anfang des Sendungstexts (höchstens 120 Zeichen, den ganzen Text hat der Kalender) — nur Aufnahmen, die waipu als neu markiert und die man schon ansehen kann (fertig oder gerade laufend) — geplante zählen nicht. `status` ist eins von `SCHEDULED`/`RECORDING`/`FINISHED`/`FAILED` — danach (oder nach den Angesehen-Booleans) filtern, um eigene Listen zu bauen, siehe [Automatisierungen und Skripte](Automatisierungen-und-Skripte). `recording_id` funktioniert mit `waipu.delete_recording`/`waipu.stop_recording`/`waipu.play_recording_on_android_tv`, `position_percentage` ist der Schaufortschritt in Prozent, `series_id` (kann `None` sein) mit `waipu.delete_serial_recording`.
- **Aufnahmen gesamt** — Zustand: Anzahl. Attribute: `by_status` (Anzahl pro `SCHEDULED`/`RECORDING`/`FINISHED`/`FAILED`), plus dieselbe `recordings`-Feldform wie oben — aber ungefiltert (jede Aufnahme, egal welcher Status oder Angesehen-Zustand). Sein `is_new` folgt derselben Regel wie der Zähler: geplante oder fehlgeschlagene Aufnahmen sind nie neu.

- **Aufnahme-Speicher frei** — Zustand: Stunden, die noch aufgenommen werden können (wie in der App). Attribute: `used_hours`, `finished_recordings`, `lost_recordings`. Nicht verfügbar, wenn waipu die Übersicht gerade nicht liefert.

### Serien-Aufnahmen

Keine eigene Entity — komplett über `waipu.create_serial_recording`/`waipu.delete_serial_recording` gesteuert (beide live bestätigt funktionsfähig), siehe [Services-Referenz](Services-Referenz). `waipu.create_serial_recording` braucht eine `program_id`, auslesbar aus dem `program_id`-Attribut von `sensor.<sender>_jetzt`/`_danach` (oder weglassen, um das gerade laufende Programm zu nutzen). `waipu.delete_serial_recording` braucht die `series_id` der laufenden Serie — entweder aus demselben `sensor.<sender>_jetzt`/`_danach`-Attribut auslesen, oder sobald eine Aufnahme läuft aus dem `series_id`-Attribut des Aufnahme-Kalenders oder eines Aufnahme-Zähler-Sensors.
