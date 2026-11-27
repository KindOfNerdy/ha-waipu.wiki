# Fehlerbehebung und Einschränkungen

🇬🇧 [English](Troubleshooting-and-Limitations)

## Bekannte Einschränkungen

- **Apple TV: nur App-Start.** Für die waipu-tvOS-App sind keine Links bekannt, mit denen man einen Sender oder eine Aufnahme direkt öffnen könnte. Der App-Start (über Einschalten, `select_source` oder `play_media`) öffnet immer das, was die App zuletzt gezeigt hat; der Sender muss danach manuell gewählt werden. Auf Android TV geht beides direkt, siehe [Android-TV-Senderwechsel](Android-TV-Senderwechsel).
- **Keine 2FA.** waipu unterstützt aktuell nur reinen Passwort-Login. Sollte 2FA für dein Konto irgendwann aktiviert werden, funktioniert der Login-Ablauf nicht mehr, bis diese Integration entsprechend überarbeitet wird.
- **API-Änderungen.** waipu hat serverseitig schon mehrfach ältere App-Versionen blockiert. Liefert die Integration plötzlich nichts mehr (Sender, EPG oder Aufnahmen alle leer), zuerst nach einem Update dieser Integration schauen, bevor man etwas anderes vermutet.
- **Cloud-DVR-Funktionen brauchen das passende Abo.** Aufnahme-Buttons/Sensoren/der Kalender erscheinen nur bei Perfect, Perfect Plus oder O2 TV L/XL — serverseitig am Abo-Namen erkannt, nicht lokal überschreibbar.
- **Die Android-TV-App-Zustandserkennung kann nur eine Richtung erkennen.** `current_activity` (genutzt, um den Zustand des media_players abzuleiten, siehe [Entities-Referenz](Entities-Referenz)) zeigt nur, ob waipu die Vordergrund-App ist — nie welcher Sender. Was wirklich läuft, erfährt die Integration über die ADB-Entität des Fernsehers, wenn du sie einrichtest.
- **Was der Fernseher nicht verrät.** Werbung ist nicht erkennbar (Sendung und Position laufen einfach weiter). Läuft derselbe Titel gleichzeitig auf mehreren Sendern, gewinnt der davon zuletzt gesehene; hast du keinen davon vorher gesehen, zeigt die Karte nur den Titel ohne Sender. Für die waiputhek gibt es nur den Titel — kein Bild, keinen Fortschrittsbalken, kein Springen; sie lässt sich als Quelle öffnen, einen bestimmten Film kann HA aber nicht starten.
- **Spulen und „von vorn“ entscheidet waipu pro Sendung.** Verbietet eine Sendung das Spulen (live oft bei Privatsendern), ignoriert waipu den Sprung, und am Fernseher erscheint „Spulen nicht verfügbar“; `restart_available` ist dann `false`. Aufnahmen ließen sich im Test immer spulen.

## Häufige Probleme

**Ein Gerät ist plötzlich bei waipu abgemeldet.** waipu hält höchstens fünf Anmeldungen pro Konto; jede neue verdrängt die älteste (Liste im Konto unter *Geräte*). Home Assistant meldet sich nach dem Verdrängen mit dem gespeicherten Passwort selbst wieder an und verdrängt dabei seinerseits das älteste Gerät. Nicht mehr genutzte Einträge (alte Browser, frühere Einrichtungen der Integration) dort entfernen.

**Android-TV-Senderwechsel macht nichts.** Prüfen, ob die waipu-App auf dem Fernseher aktuell ist und die konfigurierte Android-TV-remote-Entity erreichbar ist (Zustand nicht `unavailable`). Zum Testen unter *Entwicklerwerkzeuge → Aktionen* `remote.turn_on` mit `activity: waipu://tv?id=zdf` an die remote-Entity schicken — schaltet das nicht auf ZDF, liegt es am Fernseher/der App, nicht an dieser Integration.

**Die media_player-Entity bleibt `idle`, obwohl waipu eindeutig läuft.** Wurde die App anders geöffnet (eigene Fernbedienung, andere Automatisierung) statt über diese Integration, sollte `state` trotzdem über `current_activity` auf `playing` springen — aber erst, sobald der Coordinator das mitbekommen hat. Falls nicht, nachschauen, ob das `current_activity`-Attribut der konfigurierten Android-TV-remote-Entity tatsächlich das waipu-Package zeigt (`de.exaring.waipu`) — den Zustand unter *Entwicklerwerkzeuge → Zustände* prüfen.

**Die waipu-Wiedergabe folgt einem Senderwechsel am Fernseher nicht.** Prüfen, ob unter *Konfigurieren → Android TV* die ADB-Entität eingetragen ist und ob sie erreichbar ist (nicht `unavailable`; am Fernseher muss das Debugging eingeschaltet und Home Assistant einmal bestätigt sein). Während waipu läuft, steht in ihrem Attribut `adb_response` der Titel (*Entwicklerwerkzeuge → Zustände*). Eine ganz neue Sendung kann bis zum nächsten Abruf (5 Minuten) brauchen, bis sie im EPG gefunden wird.

**Aufnahme-Entities/-Services tauchen gar nicht auf.** Dein Abo enthält kein Cloud-DVR — siehe *Cloud-DVR-Funktionen* oben. Das ist nicht konfigurierbar, es wird aus deinem Konto gelesen.

**Fehler "Kein Apple TV/Android TV in den Waipu-Optionen konfiguriert".** Genau das, was da steht — der jeweilige Fernseher ist nicht in *Konfigurieren* eingerichtet, oder (bei Services) die konfigurierte remote-/media_player-Entity existiert nicht mehr. In *Installation und Einrichtung* nachschauen.

**Eine Reparatur-Meldung sagt, eine Apple-TV-/Android-TV-Entity wurde nicht gefunden.** Dieselbe Situation wie oben ("konfigurierte Entity existiert nicht mehr"), nur proaktiv erkannt — wird bei jedem Poll geprüft, taucht also schon unter *Einstellungen → Reparaturen* auf, bevor ein Service-Aufruf tatsächlich fehlschlägt. Unter *Konfigurieren* die richtige Entity neu auswählen (oder die Kopplung entfernen, falls nicht mehr genutzt); die Meldung verschwindet automatisch beim nächsten erfolgreichen Poll nach der Behebung.

## Einen echten Bug melden

Erst den Abschnitt [Häufige Probleme](#h%C3%A4ufige-probleme) oben prüfen, dann ein Issue in dem Repository öffnen, aus dem installiert wurde (dieser Fork, oder das [Original](https://github.com/GB-1972/ha-waipu), falls dort installiert). Das Home-Assistant-Log rund um den Fehler mitschicken (`Einstellungen → System → Protokolle`, gefiltert auf `custom_components.waipu`), und idealerweise auch die Diagnose-Datei der Integration: *Einstellungen → Geräte & Dienste → waipu.tv → ⋮ → Diagnose herunterladen*. Das ist eine JSON-Datei mit geschwärzten Zugangsdaten/Tokens — unbedenklich anzuhängen, und liefert ein deutlich klareres Bild als nur das Log (Konfigurationsstand, letzter Update-Erfolg/-Fehler, Sender-/Aufnahme-Anzahl).
