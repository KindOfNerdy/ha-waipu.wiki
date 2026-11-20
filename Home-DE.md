# waipu.tv für Home Assistant

🇬🇧 [English](Home)

Inoffizielle Home-Assistant-Integration für [waipu.tv](https://www.waipu.tv/). Das [README](https://github.com/KindOfNerdy/ha-waipu#readme) deckt Installation und einen Schnelleinstieg ab; dieses Wiki geht bei einzelnen Themen tiefer.

## Seiten

- **[Installation und Einrichtung](Installation-und-Einrichtung)** — Marketplace-/HACS-Installation, der Login-Ablauf, und jede Option in *Konfigurieren* erklärt (Apple TV, Android TV, Google Cast, sichtbare Sender, ...).
- **[Entities-Referenz](Entities-Referenz)** — jede Entity, die diese Integration anlegt, nach Gerät gruppiert, mit allen Attributen.
- **[Services-Referenz](Services-Referenz)** — alle elf `waipu.*`-Services mit Beispiel-Aufrufen, auch die Erinnerungen, die den Fernseher umschalten.
- **[Android-TV-Senderwechsel](Android-TV-Senderwechsel)** — Sender wechseln und Aufnahmen direkt auf dem Fernseher abspielen.
- **[Automatisierungen und Skripte](Automatisierungen-und-Skripte)** — durchgespielte Beispiele: eine Aufnahme für später planen, und andere nützliche Dinge zum Nachbauen.
- **[Dashboard-Karten](Dashboard-Karten)** — die fünf Karten, die die Integration mitbringt (Player, Jetzt im TV, Aufnahmen, Programm, Erinnerungen), dazu direkt anpassbare Karten nur mit eingebauten Kartentypen.
- **[Fehlerbehebung und Einschränkungen](Fehlerbehebung-und-Einschraenkungen)** — bekannte Einschränkungen, häufige Fehler, und was zuerst zu prüfen ist.

## Die drei Geräte

Jede Entity landet auf einem von drei Geräten:

- **waipu Senderübersicht** — ein Entity-Satz pro ausgewähltem Sender (Jetzt-/Danach-Programm-Sensoren, ein "aktuelles Programm aufnehmen"-Button, standardmäßig deaktiviert).
- **waipu Wiedergabe** — TV-Wiedergabesteuerung: der media_player, die Android-TV-exklusiven Shortcut-Buttons und der Erinnerungen-Sensor.
- **waipu Aufnahmen** — Aufnahme-Verwaltung: der Aufnahmen-Kalender, die zwei Aufnahme-Zähler-Sensoren und der freie Aufnahme-Speicher. Nur bei DVR-fähigem Abo.

## Nicht mit waipu.tv / Exaring AG verbunden

Reverse-engineerte API, kann bei serverseitigen Änderungen von waipu brechen. Siehe [Fehlerbehebung und Einschränkungen](Fehlerbehebung-und-Einschraenkungen).
