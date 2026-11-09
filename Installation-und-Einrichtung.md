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

Direkt nach dem Login fragt der Einrichtungsassistent, welcher **Fernseher** gesteuert werden soll — **Android TV**, **Apple TV** (nur App-Start) oder **keiner** — und zeigt auf der nächsten Seite nur die Felder für diesen Fernseher. Alles lässt sich später über *Konfigurieren* ändern.

## Optionen (*Konfigurieren* an der Integration)

Der Dialog hat bis zu drei Seiten: zuerst Fernseher, Senderauswahl und EPG-Cache, dann die Felder des gewählten Fernsehers, bei *Alle Sender* zuletzt die Senderliste. Es gibt immer genau einen Fernseher — wählst du einen anderen, fallen die Einstellungen des bisherigen weg. Bundle-ID und App-Link sind vorausgefüllt und müssen nur für andere waipu-Varianten (z. B. o2 TV) geändert werden.

| Feld | Was es macht |
|---|---|
| **Apple-TV media_player** | Deine vorhandene Apple-TV-`media_player`-Entity (aus der Core-Integration `apple_tv`), z. B. `media_player.wohnzimmer_apple_tv`. |
| **Apple-TV remote** | Die passende `remote`-Entity, zum Senden eigener Tastenfolgen. Wird intern von dieser Integration nicht genutzt. |
| **Android-TV remote-Entity** | Deine `remote`-Entity aus der offiziellen [`androidtv_remote`](https://www.home-assistant.io/integrations/androidtv_remote/)-Integration — **nicht** die alte ADB-basierte `androidtv`-Integration, die hier nicht unterstützt wird. |
| **Google-Cast-Entität** (Android TV, optional) | Der `media_player` des Fernsehers aus der [Google-Cast-Integration](https://www.home-assistant.io/integrations/cast/), die für viele Android-Fernseher automatisch einen anlegt. Damit zeigt die waipu-Wiedergabe, was wirklich läuft — auch nach einem Senderwechsel am Fernseher selbst und bei Aufnahmen oder Filmen aus der waiputhek — und kann springen und „von vorn“ starten. Siehe [Entities-Referenz](Entities-Referenz#was-gerade-läuft-google-cast). |
| **waipu-App Bundle-ID** | Standard `de.exaring.waipu.tvos`. Falls der Start nicht klappt, die echte Bundle-ID vom Apple TV mit pyatv auslesen: `atvremote --id <AppleTV-MAC> apps`. |
| **waipu-App-Link** | Standard `waipu://tv` (öffnet die Live-TV-Ansicht der App). Wird nur genutzt, wenn die App ohne bestimmten Sender geöffnet wird — Senderwechsel nutzen immer den passenden Sender-Link, siehe [Android-TV-Senderwechsel](Android-TV-Senderwechsel). Eine reine Package-ID hat früher funktioniert, wurde aber nach einer Play-Store-Änderung unzuverlässig — siehe die [androidtv_remote-Dokumentation](https://www.home-assistant.io/integrations/androidtv_remote/). Überschreiben, um stattdessen auf einem anderen Bereich zu landen (`waipu://epg`, `waipu://recordings`) oder falls dein Gerät einen anderen Wert braucht (z. B. `o2 TV powered by waipu.tv`). |
| **Senderauswahl** | Welche Sender HA-Entities bekommen (Sensoren, Aufnahme-Buttons, die Senderliste von media_player und Auswahl-Menü). `Favoriten` (Standard): folgt live deinen waipu-Favoriten — was du in der waipu-App als Favorit markierst, taucht automatisch auf. `Alle Sender`: im nächsten Schritt unter **Sichtbare Sender** selbst auswählen (ein volles waipu-Paket kann 300+ Sender bedeuten). Vorausgewählt sind deine Favoriten (oder die ersten 25 nutzbaren Sender, falls du keine hast); die Auswahl bleibt gespeichert, auch wenn du zwischendurch auf `Favoriten` wechselst. |
| **EPG-Cache-Gültigkeit** | Minuten, die ein abgerufener EPG-Grid-Slot (ein 4h-Block) wiederverwendet wird, bevor er neu abgerufen wird (Standard 60; 0 deaktiviert das Caching). Reduziert die Request-Zahl deutlich, ohne einen einzelnen Poll größer zu machen, und beeinflusst nicht, welches Programm als "jetzt"/"danach" angezeigt wird — siehe [Fehlerbehebung und Einschränkungen](Fehlerbehebung-und-Einschraenkungen) für den einen echten Trade-off. |

## Cloud-DVR-Funktionen

Aufnahme-Buttons/Sensoren/Kalender erscheinen nur, wenn dein Abo Cloud-DVR enthält (Perfect, Perfect Plus, oder O2 TV L/XL) — anhand des Abo-Namens erkannt, nicht konfigurierbar.
