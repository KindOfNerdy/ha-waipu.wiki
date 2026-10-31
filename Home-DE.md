# waipu.tv für Home Assistant

🇬🇧 [English](Home)

Inoffizielle Home-Assistant-Integration für [waipu.tv](https://www.waipu.tv/). Das [README](https://github.com/KindOfNerdy/ha-waipu#readme) deckt Installation und einen Schnelleinstieg ab; dieses Wiki geht bei einzelnen Themen tiefer.

## Seiten

- **[Installation und Einrichtung](Installation-und-Einrichtung)** — Marketplace-/HACS-Installation, der Login-Ablauf, und jede Option in *Konfigurieren* erklärt (Apple TV, Android TV, sichtbare Sender, ...).
- **[Entities-Referenz](Entities-Referenz)** — jede Entity, die diese Integration anlegt, nach Gerät gruppiert, mit allen Attributen.
- **[Services-Referenz](Services-Referenz)** — alle acht `waipu.*`-Services mit Beispiel-Aufrufen.
- **[Android-TV-Senderwechsel](Android-TV-Senderwechsel)** — wie die beiden Umschalt-Mechanismen tatsächlich funktionieren, und welche eine Einstellung zur App passen muss, sonst wird der falsche Sender gewählt.
- **[Automatisierungen und Skripte](Automatisierungen-und-Skripte)** — durchgespielte Beispiele: eine Aufnahme für später planen, und andere nützliche Dinge zum Nachbauen.
- **[Dashboard-Karten](Dashboard-Karten)** — direkt anpassbare Karten nur mit eingebauten Kartentypen: Kanalübersicht, Wiedergabe-Steuerung, Programmdetails, Aufnahmen.
- **[Fehlerbehebung und Einschränkungen](Fehlerbehebung-und-Einschraenkungen)** — bekannte Einschränkungen, häufige Fehler, und was zuerst zu prüfen ist.

## Die drei Geräte

Jede Entity landet auf einem von drei Geräten:

- **waipu Senderübersicht** — ein Entity-Satz pro ausgewähltem Sender (Jetzt-/Danach-Programm-Sensoren, ein "aktuelles Programm aufnehmen"-Button).
- **waipu Wiedergabe** — TV-Wiedergabesteuerung: der media_player, das reine Sender-Select, und die Android-TV-exklusiven Shortcut-Buttons.
- **waipu Aufnahmen** — Aufnahme-Verwaltung: der Aufnahmen-Kalender und die zwei Aufnahme-Zähler-Sensoren. Nur bei DVR-fähigem Abo.

## Nicht mit waipu.tv / Exaring AG verbunden

Reverse-engineerte API, kann bei serverseitigen Änderungen von waipu brechen. Siehe [Fehlerbehebung und Einschränkungen](Fehlerbehebung-und-Einschraenkungen).
