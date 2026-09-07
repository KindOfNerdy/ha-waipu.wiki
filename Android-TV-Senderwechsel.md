# Android-TV-Senderwechsel

🇬🇧 [English](Android-TV-Channel-Switching)

waipu bietet auf Android TV keinen öffentlichen sender-spezifischen Deep-Link — die App kann nur *geöffnet*, ihr aber nicht gesagt werden, welchen Sender sie zeigen soll. Beide Mechanismen unten umgehen das, indem sie die App wie eine physische Fernbedienung fernsteuern, und beide sind live bestätigt funktionsfähig — hängen aber davon ab, dass der Bildschirm-Zustand der App zu dem passt, was diese Integration annimmt, also als Best-Effort behandeln, nicht als garantierten Senderwechsler.

## Mechanismus 1: exakter Wechsel über Zifferntasten

`waipu.switch_channel_on_android_tv` sendet die *Position* des Zielsenders auf dem Bildschirm als Zifferntasten-Eingabe (`remote.send_command` mit den Keycodes `"0"`–`"9"`), genau wie beim Eintippen einer Kanalnummer auf einer physischen Fernbedienung.

**So wird die Position ermittelt:** waipus API liefert kein Kanalnummer-Feld. Die in der App angezeigte Nummer ist einfach die Position des Senders in deiner eigenen Senderliste — 1. Sender → `1`, 8. Sender → `8`, und so weiter. Das wurde durch Abgleich der API-Senderreihenfolge mit der On-Screen-Nummerierung der App bestätigt; sie stimmten exakt überein, weshalb diese Integration die Position live aus derselben Listenreihenfolge berechnet, die die API ohnehin liefert.

**Der Haken:** diese Liste kann entweder *alle Sender* oder *nur Favoriten* sein — eine client-seitige Anzeige-Einstellung in der waipu-App selbst, die Home Assistant weder auslesen noch ändern kann. Die Option **Kanalnummer-Basis** (siehe [Installation und Einrichtung](Installation-und-Einrichtung)) sagt dieser Integration, gegen welche Liste sie zählen soll. Passt das nicht zu dem, was die App gerade zeigt, wechselt der Service auf den *falschen* Sender — welche Nummer N auch immer gerade in der aktiven Ansicht der App ist — und zwar stillschweigend, da es keinen Rückmeldeweg von der App zurück zu HA gibt, um das zu erkennen.

**Falls Sender ständig falsch landen:** in der waipu-App selbst nachschauen, welche Ansicht (alle Sender / Favoriten) gerade aktiv ist, und *Kanalnummer-Basis* entsprechend setzen.

## Mechanismus 2: relativer Schritt über `media_player`

Die Weiter-/Zurück-Taste (Skip-Symbole) der [media_player-Entity](Entities-Referenz) wechselt den Sender um eins, per D-Pad-Navigation (`KEYCODE_DPAD_RIGHT`/`KEYCODE_DPAD_LEFT`).

Das war **nicht** der erste Versuch — die dedizierten Android-Keycodes `CHANNEL_UP`/`CHANNEL_DOWN` existieren, und genau die würde ein echter Fernseher über seinen eigenen Tuner-Eingang beantworten, aber die waipu-App ignoriert sie komplett. Nur D-Pad-Navigation bewegt tatsächlich die Bildschirm-Auswahl, bestätigt durch Live-Test beider Varianten über Entwicklerwerkzeuge → Aktionen → `remote.send_command`.

Da das ein *relativer* Schritt ist, kein Sprung zu einem bestimmten Sender, hält es außerdem den gemeinsamen "aktuell eingestellter Sender"-Zustand (genutzt von der Select-Entity und den eigenen Quell-/Medieninfos des media_players) synchron — indem es eine Position in derselben app-nummerierten Liste weiterrückt, gegen die `waipu.switch_channel_on_android_tv` zählt. Daraus folgen zwei Dinge:

- Es funktioniert nur, wenn schon ein Sender bekannt war, von dem aus gestartet wird (z. B. über die Select-Entity oder `media_player.select_source` gewählt) — der Schritt von einem unbekannten Sender aus sendet nur die Taste, ohne etwas zu aktualisieren.
- Es hat dieselbe **Kanalnummer-Basis**-Abhängigkeit wie Mechanismus 1, aus demselben Grund: die Positionsberechnung ergibt nur Sinn, wenn sie gegen dieselbe Liste zählt, die die App zeigt.

## Kurzübersicht

| | Exakter Wechsel (Service) | Relativer Schritt (media_player) |
|---|---|---|
| Wählt einen bestimmten Sender | Ja | Nein — bewegt sich ±1 von dort, wo es den Sender vermutet |
| Braucht einen bekannten Ausgangs-Sender | Nein | Ja |
| Genutzte Keycodes | `"0"`–`"9"` | `DPAD_RIGHT`/`DPAD_LEFT` |
| Hängt davon ab, dass Kanalnummer-Basis zur App passt | Ja | Ja |
