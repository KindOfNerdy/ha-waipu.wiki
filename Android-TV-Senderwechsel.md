# Android-TV-Senderwechsel

🇬🇧 [English](Android-TV-Channel-Switching)

Die waipu-App für Android TV versteht eigene Links, mit denen man sie direkt auf einen bestimmten Sender oder eine bestimmte Aufnahme schicken kann — dieselben Links, die sie selbst für ihre Kacheln „Ihre Lieblingssender“ im Android-TV-Startbildschirm nutzt. Diese Integration nutzt genau diese Links. Live getestet: Das Umschalten klappt, egal ob der Fernseher aus ist, gerade eine andere App läuft oder waipu schon offen ist.

## Sender wählen

Alle Wege landen direkt auf dem gewünschten Sender:

- **Medien-Browser** am media_player („Medien durchsuchen“), Ordner **Sender**: antippen schaltet um.
- **Weiter-/Zurück-Taste** (Skip-Symbole) der [media_player-Karte](Entities-Referenz): nächster bzw. vorheriger Sender aus deiner Senderliste (also aus der *Senderauswahl* in den Optionen). Am Ende der Liste geht es wieder von vorn los.
- In Automationen und Skripten **`media_player.play_media`** am waipu-media_player mit `media_content_type: channel` und der waipu-Sender-ID, z. B. `swr_bw` (Beispiel unter [Automatisierungen und Skripte](Automatisierungen-und-Skripte#zu-einem-sender-springen-per-skript)). Funktioniert auch für Sender, die in HA gar nicht als Entity angelegt sind.

Das Umschalten dauert einen kleinen Moment, weil die App den Sender neu lädt. Die Reihenfolge der Sender oder die gerade aktive Ansicht (alle Sender / Favoriten) in der waipu-App spielt keine Rolle.

## Sendungen aus dem Programm

Im Medien-Browser gibt es den Ordner **Programm**: pro Sender die laufende und die kommenden Sendungen der nächsten Stunden. Die laufende Sendung antippen spielt sie live ab. Eine kommende Sendung bietet **Details am TV**, **Folge aufnehmen** und **Serie aufnehmen** an; Aufnehmen läuft direkt über waipu, ohne Fernseher. Geplante Sendungen sind mit „⏺ geplant“ markiert und bieten **Aufnahme abbrechen**; läuft für die Serie schon eine Serien-Aufnahme, steht statt „Serie aufnehmen“ **Serien-Aufnahme beenden** da (bereits Aufgenommenes bleibt). Ohne Aufnahme-Recht (Abo, Sender oder Sendung) öffnet eine kommende Sendung direkt ihre Detailseite.

Für Karten und Automationen öffnet [`waipu.open_program_on_android_tv`](Services-Referenz) die Detailseite einer beliebigen Sendung — ohne Angaben die laufende Sendung des eingestellten Senders. Dort gibt es bei laufenden Sendungen auch **Restart** (von vorn); einen direkten Link dafür bietet die waipu-App nicht.

## Aufnahmen abspielen

Am bequemsten über den **Medien-Browser** am media_player („Medien durchsuchen“ an der Karte oder *Medien* in der Seitenleiste), Ordner **Aufnahmen**: Dort liegen alle fertigen und gerade laufenden Aufnahmen, egal ob gesehen oder nicht, neueste zuerst; mehrere Folgen derselben Serie sind in einem eigenen Ordner gesammelt, die Serien-Ordner stehen oben und sind nach Titel sortiert. Antippen spielt die Aufnahme ab und setzt fort, wo du aufgehört hast. Eine normale Media-Control-Karte reicht dafür.

Für mehr Kontrolle gibt es [`waipu.play_recording_on_android_tv`](Services-Referenz) — wahlweise:

| `mode` | Wirkung |
|---|---|
| `resume` (Standard) | weiterschauen, wo du aufgehört hast — waipu merkt sich die Stelle selbst |
| `beginning` | von vorn abspielen, auch wenn du schon angefangen hattest |
| `details` | nur die Detailseite der Aufnahme öffnen, ohne abzuspielen |

Zusätzlich kann man mit `position` (Sekunden) an eine bestimmte Stelle springen. Ein Beispiel für eine Dashboard-Karte steht unter [Automatisierungen und Skripte](Automatisierungen-und-Skripte#aufnahme-auf-dem-fernseher-abspielen).

## Apple TV

Für die waipu-App auf Apple TV sind solche Links nicht bekannt. Dort öffnet die Integration nur die App; der Sender muss danach manuell gewählt werden.
