# Installation und Einrichtung

🇬🇧 [English](Installation-and-Setup)

## Installation

Benötigt Home Assistant 2025.8.0 oder neuer.

**Marketplace / HACS (empfohlen)**

Über den Ein-Klick-Badge im [README](https://github.com/KindOfNerdy/ha-waipu#readme). Er öffnet das Repository im Marketplace (ab Home Assistant 2026.11) bzw. in HACS (ältere Versionen) und bietet an, es hinzuzufügen.

Oder manuell mit der URL `https://github.com/KindOfNerdy/ha-waipu`, Kategorie *Integration*:
- Ab Home Assistant 2026.11: *Einstellungen* → *Marketplace* → *Add from link*
- Ältere Versionen: HACS → Drei-Punkte-Menü → *Benutzerdefinierte Repositories*

**Manuell**

`custom_components/waipu/` nach `<HA-config>/custom_components/waipu/` kopieren und Home Assistant neu starten.

## Integration hinzufügen

*Einstellungen* → *Geräte & Dienste* → *Integration hinzufügen* → **waipu.tv** (oder der zweite Badge im README), dann waipu-E-Mail + Passwort. Wird nur zum Login genutzt — erscheint nirgends in der UI; der Konfigurationseintrag wird nach dem Abo-Namen benannt, sobald der bekannt ist (z. B. "Perfect Plus"), nicht nach deiner E-Mail.

2FA wird nicht unterstützt — siehe [Fehlerbehebung und Einschränkungen](Fehlerbehebung-und-Einschraenkungen).

Direkt nach dem Login zeigt der Einrichtungsassistent einen weiteren Schritt zum Koppeln von **Apple TV** und/oder **Android TV** — siehe die ersten drei Zeilen der Tabelle unten. Alle drei Felder sind optional und unabhängig voneinander, der Schritt kann auch einfach übersprungen werden (leeres Formular absenden); alles darin lässt sich später über *Konfigurieren* genauso nachtragen oder ändern wie die restlichen Optionen.

## Optionen (*Konfigurieren* an der Integration)

Jedes Feld unten ist optional außer *Sichtbare Sender*, und jedes Feld kann später auf demselben Weg geändert werden — die Apple-TV-/Android-TV-Felder erscheinen auch schon während der Ersteinrichtung (siehe oben). Apple TV und Android TV sind **komplett unabhängig** — eins, beide oder keins einrichten.

| Feld | Was es macht |
|---|---|
| **Apple-TV media_player** | Deine vorhandene Apple-TV-`media_player`-Entity (aus der Core-Integration `apple_tv`), z. B. `media_player.wohnzimmer_apple_tv`. |
| **Apple-TV remote** | Die passende `remote`-Entity, zum Senden eigener Tastenfolgen. Wird intern von dieser Integration nicht genutzt. |
| **Android-TV remote-Entity** | Deine `remote`-Entity aus der offiziellen [`androidtv_remote`](https://www.home-assistant.io/integrations/androidtv_remote/)-Integration — **nicht** die alte ADB-basierte `androidtv`-Integration, die hier nicht unterstützt wird. |
| **Sichtbare Sender** | Welche Sender HA-Entities bekommen. Ein volles waipu-Paket kann 300+ Sender bedeuten — begrenzt das auf die, für die du tatsächlich Sensoren/Buttons willst. Standardmäßig deine waipu-Favoriten (oder die ersten 25 nutzbaren Sender, falls du keine hast) statt alles vorauszuwählen. Wird komplett ignoriert, wenn *Kanalnummer-Basis* auf *Nur Favoriten* steht — siehe unten. |
| **waipu-App Bundle-ID** | Standard `de.exaring.waipu.tvos`. Falls der Start nicht klappt, die echte Bundle-ID vom Apple TV mit pyatv auslesen: `atvremote --id <AppleTV-MAC> apps`. |
| **waipu-App-Link** | Standard `waipu://tv` (öffnet die Live-TV-Ansicht der App). Eine reine Package-ID hat früher funktioniert, wurde aber nach einer Play-Store-Änderung unzuverlässig — siehe die [androidtv_remote-Dokumentation](https://www.home-assistant.io/integrations/androidtv_remote/). Überschreiben, um stattdessen auf einem anderen Bereich zu landen (`waipu://epg`, `waipu://recordings`) oder falls dein Gerät einen anderen Wert braucht (z. B. `o2 TV powered by waipu.tv`). |
| **Kanalnummer-Basis** | `Nur Favoriten` (Standard) oder `Alle Sender`. Nur relevant für die beiden Android-TV-Senderwechsel-Mechanismen — siehe [Android-TV-Senderwechsel](Android-TV-Senderwechsel), das ist die eine Einstellung, die zu dem passen muss, was die waipu-App gerade zeigt. `Nur Favoriten` lässt außerdem jede HA-Entity (Sensoren, Aufnahme-Buttons, die Sender-Liste des media_players) live deinen waipu-Favoriten folgen, *Sichtbare Sender* wird ignoriert. |
| **Wartezeit vor Senderwahl auf Android TV** | Sekunden Wartezeit nach dem App-Start, bevor Senderwechsel-Tasten gesendet werden (Standard 4). `remote.turn_on` bestätigt nur den Einschaltzustand des Fernsehers, nicht dass die App tatsächlich fertig gestartet ist — bei zu kurzer Wartezeit werden die Tasteneingaben stillschweigend ignoriert. Erhöhen, falls das Umschalten direkt nach einem Kaltstart (TV/App war komplett aus) nicht auf dem richtigen Sender landet. |
| **EPG-Cache-Gültigkeit** | Minuten, die ein abgerufener EPG-Grid-Slot (ein 4h-Block) wiederverwendet wird, bevor er neu abgerufen wird (Standard 60; 0 deaktiviert das Caching). Reduziert die Request-Zahl deutlich, ohne einen einzelnen Poll größer zu machen, und beeinflusst nicht, welches Programm als "jetzt"/"danach" angezeigt wird — siehe [Fehlerbehebung und Einschränkungen](Fehlerbehebung-und-Einschraenkungen) für den einen echten Trade-off. |

## Cloud-DVR-Funktionen

Aufnahme-Buttons/Sensoren/Kalender erscheinen nur, wenn dein Abo Cloud-DVR enthält (Perfect, Perfect Plus, oder O2 TV L/XL) — anhand des Abo-Namens erkannt, nicht konfigurierbar.
