# Services-Referenz

🇬🇧 [English](Services-Reference)

Alle acht Services leben unter der `waipu`-Domain.

## `waipu.create_recording`

Plant eine Cloud-Aufnahme. Braucht ein DVR-fähiges Abo (Perfect / Perfect Plus / O2 TV L/XL).

```yaml
service: waipu.create_recording
data:
  station_id: ard          # optional — Standard: der Sender, den diese Integration
                            # gerade eingestellt hat (media_player); dafür muss
                            # vorher tatsächlich ein Sender darüber gewählt worden sein
  program_id: "67ad0d26-…" # optional, UUID — Standard: aktuell laufendes Programm auf diesem Sender
```

Nicht auf das aktuell laufende Programm beschränkt — jede bekannte `program_id` funktioniert, z. B. eine aus dem `upcoming`-Attribut von `sensor.<sender>_danach`. Siehe [Automatisierungen und Skripte](Automatisierungen-und-Skripte).

## `waipu.stop_recording`

Stoppt eine gerade laufende (Status `RECORDING`) Aufnahme vorzeitig — was bis dahin aufgenommen wurde, bleibt als kürzere abgeschlossene Aufnahme erhalten, anders als `delete_recording`, das komplett löscht.

```yaml
service: waipu.stop_recording
data:
  recording_id: "1206434822"   # optional — Standard: laufende Aufnahme auf dem Sender,
                                # den diese Integration gerade eingestellt hat
```

Kombiniert mit `create_recording` (beide Aufrufe ganz ohne Daten) ist das der komplette "spontan nur ein paar Minuten von dem, was gerade läuft, mitschneiden"-Workflow — keine ID-Suche für beide Schritte nötig, solange der Sender über diese Integration eingestellt wurde (media_player). Siehe [Automatisierungen und Skripte](Automatisierungen-und-Skripte) für ein durchgespieltes Beispiel.

## `waipu.delete_recording`

```yaml
service: waipu.delete_recording
data:
  recording_id: "1206434822"   # einzelne ID, oder eine Liste von IDs
```

## `waipu.create_serial_recording`

Nimmt künftig jede Folge der Serie auf, nicht nur die angegebene Ausstrahlung — nutzt eine separate waipu-API (`recording-scheduler.waipu.tv`), im Web-Client gefunden, getrennt vom regulären Recordings-Endpunkt oben. Braucht ein DVR-fähiges Abo, und dass das Programm tatsächlich eine `series_id` hat (eine Einzelausstrahlung hat keine). Live bestätigt funktionsfähig.

```yaml
service: waipu.create_serial_recording
data:
  station_id: ard          # erforderlich
  program_id: "67ad0d26-…" # optional, UUID einer Folge — Standard: aktuell laufendes Programm auf diesem Sender; Titel und series_id werden daraus gelesen
```

## `waipu.delete_serial_recording`

Beendet eine Serien-Aufnahme-Regel — künftige Folgen werden immer gestoppt; bereits fertige oder gerade laufende Folgen werden nur gelöscht, wenn explizit angefordert. Live bestätigt funktionsfähig.

```yaml
service: waipu.delete_serial_recording
data:
  series_id: "104121"                    # erforderlich — aus dem series_id-Attribut eines Sensors, z. B. sensor.<sender>_jetzt
  delete_finished_recordings: false      # optional, Standard false
  delete_running_recordings: false       # optional, Standard false
```

Sucht intern die aktuell aktive Regel für diese `series_id` (die eigene ID der Regel muss man nicht kennen — wird von `create_serial_recording` erzeugt, aber nirgends sonst offengelegt).

## `waipu.open_program_on_android_tv`

Öffnet die Detailseite einer Sendung aus dem EPG auf dem Android TV — dort gibt es Live sehen, Restart (bei laufenden Sendungen), Aufnehmen und Erinnern. Mit `autoplay: true` startet die Sendung direkt (bei einer laufenden Sendung heißt das live).

```yaml
service: waipu.open_program_on_android_tv
data:
  station_id: zdf            # optional — Standard: der eingestellte Sender
  program_id: "ad8375c7-…"   # optional — Standard: die laufende Sendung; aus den Sensoren jetzt/danach (auch upcoming) oder dem Aufnahmen-Kalender
  autoplay: false            # optional — true: abspielen statt Detailseite
```

## `waipu.play_recording_on_android_tv`

Öffnet eine Cloud-Aufnahme direkt auf dem Android TV. Die Aufnahme muss fertig sein oder gerade aufnehmen (`FINISHED`/`RECORDING`, nicht `SCHEDULED`/`FAILED`).

```yaml
service: waipu.play_recording_on_android_tv
data:
  recording_id: "2115976245"   # erforderlich — aus dem recordings-Attribut der Aufnahmen-Sensoren
  mode: resume                 # optional: resume (Standard) | beginning | details
  position: 600                # optional: ab Sekunde 600 abspielen (hat Vorrang vor mode)
```

- `resume` — weiterschauen, wo du aufgehört hast
- `beginning` — von vorn abspielen
- `details` — nur die Detailseite öffnen, ohne abzuspielen

## `waipu.restart_program`

Startet die gerade am Android TV laufende Live-Sendung von vorn — das „Restart“ von waipu. Nur Android TV; die Google-Cast-Entität ist dafür nicht nötig. Manche Sendungen erlauben das nicht (waipu verbietet dort das Spulen, z. B. bei ProSieben/SAT.1) — dann bricht der Aufruf mit einer Meldung ab; das Attribut `restart_available` der waipu-Wiedergabe sagt es vorher.

```yaml
service: waipu.restart_program
```

Aufnahmen und waiputhek-Filme brauchen dafür keinen Service: im Fortschrittsbalken der waipu-Wiedergabe ganz nach links ziehen (in Automatisierungen: `media_player.media_seek` mit `seek_position: 0`).

## `waipu.add_reminder`

Erinnern und umschalten: ein paar Minuten vorher ein Push an die Ziele aus den Optionen, zu Beginn schaltet der Fernseher auf den Sender. Drei Arten:

- **eine Sendung** — `station_id` + `program_id`; danach ist die Erinnerung weg
- **jede Folge einer Serie** — dazu `series: true`; gilt für die Folgen auf diesem Sender, soweit das Programm reicht
- **Zeitplan** — `station_id` + `time` (+ `days`, leer = jeden Tag); mit `once: true` nur beim nächsten Mal, danach aus

`switch: false` erinnert nur und lässt den Fernseher, wo er ist. Gibt die angelegte Erinnerung zurück (`response_variable`). Dieselbe Erinnerung zweimal anzulegen ergibt keine zweite.

```yaml
service: waipu.add_reminder
data:
  station_id: zdf
  time: "19:00"
  days: [mon, tue, wed, thu, fri]
```

Im Push stehen *Nicht umschalten* (nur dieses Mal) und *Nicht mehr erinnern* (bei Serie und Zeitplan). Für eigene Automationen feuert das Ereignis `waipu_reminder` mit `phase` (`upcoming` beim Vorlauf, `start` zu Beginn), `reminder_id`, `kind` (`program`/`series`/`schedule`), `station_id`, `station`, `title`, `program_id`, `start` und `switch`.

## `waipu.update_reminder`

Schaltet eine Erinnerung an oder aus (`enabled`), ändert *Zu Beginn umschalten* (`switch`) oder lässt das nächste Mal aus (`skip_next: true`, zurück mit `false`). Die `reminder_id` steht im Attribut `reminders` des Sensors *Erinnerungen*.

## `waipu.remove_reminder`

Löscht eine Erinnerung (`reminder_id`).
