# Projektportfolio Manager

Browserbasierte Projektportfoliomanagement-Lösung mit Team- und Ressourcenplanung ohne Server-Abhängigkeiten.

## Funktionen

- Projekte mit Nummer, Name, Beschreibung, Laufzeit, Auftraggeber, Status und Priorität erstellen, bearbeiten und löschen.
- Teams und Kapazitäten in Vollzeitäquivalenten (FTE) verwalten.
- Dauerhaft reservierten FTE-Anteil pro Team für Betrieb/Tagesgeschäft erfassen.
- Mehrere zeitlich gestaffelte Ressourcenzuteilungen pro Projekt und Team mit beliebigem FTE-Wert.
- Grafische monatliche Portfolio-Auslastung, Kapazitätsbalken pro Team und 12-Monats-Auslastungsmatrix.
- Live-Neuberechnung nach Mutationen. Pausierte und abgeschlossene Projekte werden aus aktiver Kapazitätsrechnung ausgeschlossen, historische Zuteilungen bleiben erhalten.
- Projektkommentare mit automatisch generiertem Zeitstempel.
- Datenimport/-export als JSON, Speicherung im Browser (`localStorage`).
- Responsive Layout für Desktop, Tablet und Mobilgerät.

## Start

Datei `index.html` im Browser öffnen. Für einen lokalen Webserver optional:

```bash
python3 -m http.server 8000
```

Dann http://localhost:8000 öffnen.

## GitHub-Repository erstellen

1. Auf https://github.com/new anmelden.
2. Repository `projektportfolio-manager` erstellen (Public oder Private), **ohne** vorausgewählte README, .gitignore oder Lizenz.
3. Projektordner öffnen und ausführen:

```bash
git init
git add .
git commit -m "Initiale Projektportfolio- und Ressourcenplanung"
git branch -M main
git remote add origin https://github.com/marcelry-ops/projektportfolio-manager.git
git push -u origin main
```

Falls die Organisation statt des persönlichen Accounts verwendet werden soll, Remote-URL entsprechend ändern.

### Optional: GitHub Pages

Bei einem öffentlichen Repository unter **Settings → Pages → Build and deployment → Deploy from a branch** die Branch `main` mit Ordner `/ (root)` auswählen. Daten liegen weiterhin nur im Browser des jeweiligen Nutzers.

## Berechnung

Je Team und Kalendermonat:

- `Projekt-FTE = Σ (Zuteilungs-FTE × aktive Tage im Monat / Kalendertage des Monats)`.
- Es werden nur die Schnittmengen aus Projektlaufzeit, Zuteilungszeitraum und Kalendermonat berücksichtigt.
- `Auslastung (%) = (Betriebs-FTE + Projekt-FTE) / Teamkapazität-FTE × 100`.
- Beim Status `done` (Abgeschlossen) und `paused` (Pausiert) zählen Zuteilungen **nicht** in die Kapazitätsplanung. Die Daten werden weiterhin angezeigt.
- Betriebs-FTE gilt für das gesamte Zeitfenster als fixe Dauerreservierung.
- Alle Berechnungen beruhen auf Kalendertagen und Monatsdurchschnittswerten; Feiertage und individuelle Abwesenheiten sind nicht berücksichtigt.

## Datenschutz und Grenzen der MVP-Version

Die Daten bleiben auf dem jeweiligen Browser/Gerät (`localStorage`) und sind **nicht** automatisch zwischen Nutzern synchronisiert. Browserdaten können gelöscht werden; regelmässig JSON exportieren. Es gibt noch keine Benutzerrollen, Authentifizierung, zentrale Datenspeicherung, Audit-Historie oder Mehrbenutzer-Kollisionskontrolle. Zur produktiven organisationsweiten Nutzung sollten Backend, Datenbank, Rechtekonzept, Sicherheitsprüfungen, Backups und Datenschutzabklärung ergänzt werden. Die beigelegten Beispieldaten lassen sich bearbeiten oder über einen Import ersetzen.

## Projekt- und Teamerfassung (Version 1.1)

Auf der **Übersicht** im Abschnitt **Neue Daten erfassen** direkt **Projekt erfassen**, **Team erfassen** oder **Ressource zuteilen** wählen. Alternativ links **Projekte**, **Teams & Betrieb** oder **Ressourcenplanung** öffnen. Die Formulare werden in einem Dialog angezeigt.

Falls die Schaltflächen nicht reagieren: Sicherstellen, dass `index.html`, `app.js` und `styles.css` direkt im Hauptverzeichnis des GitHub-Repositorys liegen. Über Browser-Entwicklerwerkzeuge / Netzwerk kontrollieren, ob `app.js?v=1.1` erfolgreich geladen wird. Nach dem Hochladen GitHub Pages neu laden (Windows: Ctrl+F5, Mac: Cmd+Shift+R). Die Anzeige links unten muss **Version 1.1** lauten.
