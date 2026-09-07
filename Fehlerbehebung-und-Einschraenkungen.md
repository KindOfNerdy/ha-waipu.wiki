# Fehlerbehebung und Einschränkungen

🇬🇧 [English](Troubleshooting-and-Limitations)

## Bekannte Einschränkungen

- **Kein sender-spezifischer Deep-Link.** Weder die waipu-tvOS- noch die waipu-Android-TV-App bieten einen öffentlichen Deep-Link zum Senderwechsel. Der App-Start (über `select_source`, `play_media`, oder die Launch-Services) öffnet immer das, was die App selbst zuletzt gezeigt hat. Android TV hat zwei funktionierende (aber Best-Effort-)Workarounds — siehe [Android-TV-Senderwechsel](Android-TV-Senderwechsel) — Apple TV keinen; der Sender muss nach dem Start manuell gewählt werden.
- **Keine 2FA.** waipu unterstützt aktuell nur reinen Passwort-Login. Sollte 2FA für dein Konto irgendwann aktiviert werden, funktioniert der Login-Ablauf nicht mehr, bis diese Integration entsprechend überarbeitet wird.
- **API-Änderungen.** waipu hat serverseitig schon mehrfach ältere App-Versionen blockiert. Liefert die Integration plötzlich nichts mehr (Sender, EPG oder Aufnahmen alle leer), zuerst nach einem Update dieser Integration schauen, bevor man etwas anderes vermutet.
- **Cloud-DVR-Funktionen brauchen das passende Abo.** Aufnahme-Buttons/Sensoren/der Kalender erscheinen nur bei Perfect, Perfect Plus oder O2 TV L/XL — serverseitig am Abo-Namen erkannt, nicht lokal überschreibbar.
- **Die Android-TV-App-Zustandserkennung kann nur eine Richtung erkennen.** `current_activity` (genutzt, um den Zustand des media_players/die Verfügbarkeit der Select-Entity abzuleiten, siehe [Entities-Referenz](Entities-Referenz)) zeigt nur, ob waipu die Vordergrund-App ist — nie welcher Sender.
- **EPG-Daten (und damit "jetzt"/"danach"/`upcoming`) können bei einer Programm-*Korrektur* bis zu der EPG-Cache-Gültigkeit veraltet sein.** Die Integration cached jeden abgerufenen EPG-Grid-Slot (ein 4h-Block) für die unter *Konfigurieren → EPG-Cache-Gültigkeit* eingestellte Dauer (Standard 60 Minuten, 0 deaktiviert das), um die Anzahl der Requests niedrig zu halten. Das betrifft **nicht**, welches Programm normalerweise als "jetzt"/"danach" angezeigt wird — das wird immer gegen die echte aktuelle Uhrzeit berechnet, nicht gegen den Zeitpunkt des letzten Abrufs. Es bedeutet nur: Eine *kurzfristige* Programmänderung (z. B. eine Sportübertragung, die länger läuft) kann bis zu dieser Gültigkeitsdauer brauchen, bis sie hier ankommt, statt der bisherigen ca. 5 Minuten.

## Häufige Probleme

**Android-TV-Senderwechsel landet auf dem falschen Sender.** Fast immer eine Abweichung bei *Kanalnummer-Basis* — siehe [Android-TV-Senderwechsel](Android-TV-Senderwechsel) für die vollständige Erklärung. Nachschauen, welche Ansicht die waipu-App gerade zeigt, und die Option entsprechend setzen.

**Senderwechsel macht nichts bei einem Kaltstart.** `remote.turn_on` bestätigt nur, dass der Fernseher eingeschaltet ist, nicht dass die App fertig gestartet ist — **Wartezeit vor Senderwahl auf Android TV** in den Optionen erhöhen (siehe [Installation und Einrichtung](Installation-und-Einrichtung)).

**Die media_player-Entity bleibt `idle`, obwohl waipu eindeutig läuft.** Wurde die App anders geöffnet (eigene Fernbedienung, andere Automatisierung) statt über diese Integration, sollte `state` trotzdem über `current_activity` auf `playing` springen — aber erst, sobald der Coordinator das mitbekommen hat. Falls nicht, nachschauen, ob das `current_activity`-Attribut der konfigurierten Android-TV-remote-Entity tatsächlich das waipu-Package zeigt (`de.exaring.waipu`) — den Zustand unter *Entwicklerwerkzeuge → Zustände* prüfen.

**Aufnahme-Entities/-Services tauchen gar nicht auf.** Dein Abo enthält kein Cloud-DVR — siehe *Cloud-DVR-Funktionen* oben. Das ist nicht konfigurierbar, es wird aus deinem Konto gelesen.

**Fehler "Kein Apple TV/Android TV in den Waipu-Optionen konfiguriert".** Genau das, was da steht — der jeweilige Fernseher ist nicht in *Konfigurieren* eingerichtet, oder (bei Services) die konfigurierte remote-/media_player-Entity existiert nicht mehr. In *Installation und Einrichtung* nachschauen.

**Eine Reparatur-Meldung sagt, eine Apple-TV-/Android-TV-Entity wurde nicht gefunden.** Dieselbe Situation wie oben ("konfigurierte Entity existiert nicht mehr"), nur proaktiv erkannt — wird bei jedem Poll geprüft, taucht also schon unter *Einstellungen → Reparaturen* auf, bevor ein Service-Aufruf tatsächlich fehlschlägt. Unter *Konfigurieren* die richtige Entity neu auswählen (oder die Kopplung entfernen, falls nicht mehr genutzt); die Meldung verschwindet automatisch beim nächsten erfolgreichen Poll nach der Behebung.

## Einen echten Bug melden

Erst den Abschnitt [Häufige Probleme](#h%C3%A4ufige-probleme) oben prüfen, dann ein Issue in dem Repository öffnen, aus dem installiert wurde (dieser Fork, oder das [Original](https://github.com/GB-1972/ha-waipu), falls dort installiert). Das Home-Assistant-Log rund um den Fehler mitschicken (`Einstellungen → System → Protokolle`, gefiltert auf `custom_components.waipu`), und idealerweise auch die Diagnose-Datei der Integration: *Einstellungen → Geräte & Dienste → waipu.tv → ⋮ → Diagnose herunterladen*. Das ist eine JSON-Datei mit geschwärzten Zugangsdaten/Tokens — unbedenklich anzuhängen, und liefert ein deutlich klareres Bild als nur das Log (Konfigurationsstand, letzter Update-Erfolg/-Fehler, Sender-/Aufnahme-Anzahl).
