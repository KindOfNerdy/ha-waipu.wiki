# Services-Referenz

🇬🇧 [English](Services-Reference)

Alle acht Services leben unter der `waipu`-Domain.

## `waipu.create_recording`

Plant eine Cloud-Aufnahme. Braucht ein DVR-fähiges Abo (Perfect / Perfect Plus / O2 TV L/XL).

```yaml
service: waipu.create_recording
data:
  station_id: ard          # optional — Standard: der Sender, den diese Integration
                            # gerade eingestellt hat (media_player/select); dafür muss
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

Kombiniert mit `create_recording` (beide Aufrufe ganz ohne Daten) ist das der komplette "spontan nur ein paar Minuten von dem, was gerade läuft, mitschneiden"-Workflow — keine ID-Suche für beide Schritte nötig, solange der Sender über diese Integration eingestellt wurde (media_player/select). Siehe [Automatisierungen und Skripte](Automatisierungen-und-Skripte) für ein durchgespieltes Beispiel.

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

## `waipu.launch_on_apple_tv`

Öffnet die waipu-App auf dem in den Integrations-Optionen konfigurierten Apple TV. Nur App-Start — kein sender-spezifischer Deep-Link, siehe [Fehlerbehebung und Einschränkungen](Fehlerbehebung-und-Einschraenkungen).

```yaml
service: waipu.launch_on_apple_tv
```

## `waipu.launch_on_android_tv`

Öffnet die waipu-App auf dem konfigurierten Android TV (über `androidtv_remote`). Gleiche Nur-App-Start-Einschränkung wie oben.

```yaml
service: waipu.launch_on_android_tv
```

## `waipu.switch_channel_on_android_tv`

Wechselt auf einen *exakten* Sender, indem dessen Position auf dem Bildschirm als Zifferntasten-Eingabe gesendet wird — wie über den Zifferblock einer physischen Fernbedienung. Live bestätigt funktionsfähig; als Best-Effort behandeln, nicht als Garantie, siehe der Vorbehalt unten.

```yaml
service: waipu.switch_channel_on_android_tv
data:
  station_id: swr_bw   # erforderlich
```

Funktioniert nur, wenn die Option *Kanalnummer-Basis* zu dem passt, was die waipu-App auf dem Fernseher gerade zeigt (alle Sender vs. nur Favoriten) — siehe [Android-TV-Senderwechsel](Android-TV-Senderwechsel) für die vollständige Erklärung und wie man den falschen Sender vermeidet.
