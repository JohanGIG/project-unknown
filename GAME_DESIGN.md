# PROJECT: UNKNOWN — verbindlicher Entwicklungsplan

## Spielziel
Ein storybasiertes 3D-Mystery-/Escape-Spiel in einer modernen, düsteren Berlin-Kulisse (2026). Eigenständige Geschichte, keine Kopie eines bestehenden Spiels. Zielumfang: ungefähr 60 Minuten für die Hauptstory, mittlere Weltgröße mit zehn verbundenen Schauplätzen.

## Kanonische Geschichte
Noah Winter sucht seinen vor drei Jahren verschwundenen älteren Bruder Elias. Ein anonymer Brief führt Noah in ein geheimes Archiv. Dort findet er die Kennzeichnung 017 und Hinweise auf die Organisation „Der Zirkel“. Mara Voss, die Archivarin, verbirgt eine zweite Identität als „Archivar“. Die Enthüllungen sollen sich über fünf Kapitel aufbauen:
1. Das Archiv
2. Raum 017
3. Die fünf Gesichter
4. Der Zirkel
5. Die letzte Akte

## Welt — zehn Schauplätze
1. Noahs Wohnung
2. Berliner Innenstadt
3. Geheimes Archiv
4. Alte Fabrik
5. Verlassene U-Bahn-Station
6. Altes Krankenhaus
7. Waldgebiet
8. Villa eines Zirkel-Mitglieds
9. Forschungseinrichtung
10. Hauptquartier des Zirkels

Die Orte gehören zu drei Regionen (Berlin, Industriegebiet, Umgebung). Story-Hinweise schalten neue Orte frei. Bereits besuchte Orte bleiben veränderbar und persistent. Die Welt ist mittelgroß und verbunden, keine riesige leere Open World. Reisen zwischen entfernten Orten erfolgen über Fahrzeuge oder Bahn.

## Steuerung und 3D
- Ego-Perspektive, WASD, Maus für 360°-Blick, E zum Interagieren, ESC für Pause.
- Three.js, realistische AAA-inspirierte Figuren und Umgebungen, Licht/Schatten, Wetter, Geräusche und individuelle Raumgestaltung.
- Kollisionen: Spieler dürfen nicht durch Wände, Möbel oder feste Dekoration laufen. Geöffnete Türen werden passierbar.
- Räume erhalten passende Details: Teppiche, Bücherregale, Bücher, Fenster, Vorhänge, Möbel, Akten, Bilder, Lampen, Pflanzen und versteckte Fächer.
- Interaktive Objekte besitzen Animationen und passende Reaktionen: Schubladen, Bücher, Schlüssel, Türen, Hebel, Bilder und Mechanismen.

## Rätsel, Inventar und Speichern
- Rätsel: Zahlencodes, Chiffren, versteckte Hinweise, Dokumente, Symbole, Logik, Zeugenaussagen und kombinierbare Gegenstände.
- Vollständiges Inventar: Schlüssel, Taschenlampe, UV-Lampe, Notizbuch, Fotos, Dokumente und Werkzeuge. Gegenstände inspizieren, drehen, kombinieren und einsetzen.
- Flashbacks werden durch Fotos/Gegenstände ausgelöst; einzelne Rückblicke sind spielbar und liefern Hinweise.
- Persistenz: geöffnete Schubladen, verschobene Bilder, aktivierte Mechanismen und entnommene Gegenstände bleiben verändert.
- Spielstand lokal speichern und fortsetzen; Multiplayer-Fortschritt serverseitig synchronisieren.
- Schwierigkeit jederzeit wechselbar: Leicht, Mittel, Schwer. Dreistufiges Hilfesystem, angepasst an die Schwierigkeit.

## Figuren und Entscheidungen
- Noah Winter (Spielfigur), Elias Winter (verschwundener Bruder), Mara Voss (Archivarin/Archivar), Jonas Weber (Ermittler), Dr. Keller (Wissenschaftler).
- NPCs mit Dialogoptionen, Aufgaben, Geheimnissen und unterschiedlichen Reaktionen. Aussagen und spätere Ereignisse hängen von gefundenen Hinweisen und Entscheidungen ab.
- Entscheidungen beeinflussen Beziehungen, Hinweise und mehrere mögliche Enden.

## Fahrzeuge und Navigation
- Fahrbare Autos mit Ein-/Aussteigen, Beschleunigen, Bremsen, Lenken, Verfolgerkamera und Cockpitansicht.
- Fahrzeuge fahren nur auf festgelegten Straßen/Strecken, nicht überall frei.
- Minikarte oben rechts zeigt Position, Straßen, Ziele, bekannte Orte, Mitspieler und Fahrzeug. Größere Weltkarte im Pausemenü.
- Routenmarkierung, Pfeile und Abbiegehinweise; bei falscher Abzweigung Neuberechnung. Straßensperren haben alternative Routen.
- Alle Navigations- und Fahrzeugfunktionen gibt es auch im Einzelspieler. Im Koop kann der zweite Spieler mitfahren und der Fahrer gewechselt werden.

## Einzelspieler und Online-Koop
- Einzelspieler enthält die vollständige Spielwelt, Story, Fahrzeuge, Rätsel und Navigation; keine abgespeckte Version.
- Online-Koop von unterschiedlichen Geräten: Sitzung erstellen, Einladungscode, Sitzung beitreten.
- Beide Figuren sind sichtbar und bewegen sich in derselben Welt. Räume, Rätsel, Türen, Hinweise, Entscheidungen und Fortschritt sind gemeinsam.
- Textchat mit Verlauf sowie Sprachchat mit Mikrofon-Stummschaltung, Mikrofonstatus und Lautstärke. Spieler können Gegenstände tauschen.
- Wenn jemand die Sitzung verlässt, kann der andere warten.
- Erfordert einen Realtime-Backenddienst und sichere Sitzungsverwaltung; GitHub Pages allein reicht dafür nicht.

## Atmosphäre
- Mittlere Schreckintensität: gelegentliches Flackern, Silhouetten, unerwartete Geräusche und bewegte Türen/Schubladen. Spannung bleibt atmosphärisch und nicht grafisch.
- Regen, Staub, Spiegelungen, Lichtstimmungen und passende Soundkulissen.

## Admin-/Testmodus
- Eigenes Feld im Hauptmenü; Code 4545.
- Keine Storywertung und kein normaler Storyfortschritt.
- Alle zehn Orte, Fahrzeuge, Figuren, Animationen, Dialoge, Rätsel, Kapitel und Multiplayer-Testwerkzeuge frei ausprobieren und zurücksetzen.
- Testspielstand getrennt vom Storyspielstand.
- Hinweis: Ein Code, der nur im Browser geprüft wird, ist kein sicherer Adminschutz. Öffentlicher Adminzugang muss serverseitig abgesichert werden.

## Entwicklungsstatus
Der aktuelle GitHub-Build ist ein früher, spielbarer Einzelspieler-Prototyp und kein fertiges Gesamtspiel. Vorhandene Funktionen müssen bei jeder Erweiterung erhalten bleiben. Die Punkte in diesem Dokument sind die vollständige Ziel-Spezifikation; Funktionen dürfen nicht stillschweigend gestrichen oder als fertig markiert werden, bevor sie umgesetzt und getestet sind.

## Umsetzung in überprüfbaren Meilensteinen
1. Stabiler Story-Kern: Menü, 3D-Bewegung/Kollision, Interaktionen, Inventar, Rätsel, NPC-Dialog, Speichern.
2. Kapitel- und Ortsstruktur: fünf Kapitel, zehn individuell gestaltete Orte, persistente Weltzustände, Flashbacks und Enden.
3. Fahrzeuge und Navigationssystem: feste Straßennetze, Minikarte, Routenführung und Solo-Fahrmodus.
4. Koop-Backend: Sitzungen/Einladungscodes, Synchronisierung, Inventar/Entscheidungen, Textchat und Sprachchat.
5. Testmodus, Polishing und Qualitätssicherung: Adminwerkzeuge, Grafik, Audio, Barrierefreiheit, Geräte- und Browserchecks.

Status wird nur nach tatsächlicher Implementierung und Prüfung aktualisiert.
