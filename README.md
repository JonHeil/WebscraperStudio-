# Webscraper Studio – Projektfahrplan

Dieses Repository enthält unser internes Tool „Webscraper Studio“. Ziel ist es, ein Desktop-orientiertes Dashboard aufzubauen, das das Recherchieren und Aufbereiten von Produktdaten automatisiert. Der eigentliche Scraper ist dabei nur ein Bestandteil – langfristig wollen wir eine komplette Datendrehscheibe schaffen, die einmal erfasste Informationen (z. B. EAN-Nummern) wiederverwenden kann.

## Aktueller Stand

- Vue-Frontend mit moderner Landingpage und Arbeitsblöcken für den Scraper-Workflow steht.
- Analyse-Bereich besitzt bereits Eingabefelder und UI-Platzhalter für spätere Screenshot-/DOM-Previews.
- Es existiert noch kein Backend, keine Datenbank und keine Logik zum Speichern oder Abrufen von Ergebnissen.

## Roadmap & Verantwortlichkeiten

### Phase 1 – Scraper-Builder (aktuell in Arbeit)

1. **Analyse & Vorschau**
   - URL-Eingabe vervollständigen und an einen Headless-Service koppeln (Screenshot + DOM-Ansicht).
   - Preview-Service plant: Headless-Browser (z. B. Playwright/Puppeteer) + Beautiful Soup oder vergleichbar zur HTML-Aufbereitung.
2. **Scraper-Modulstruktur**
   - Definition der Bausteine: Request-Layer, Parsing-Layer, Output-Layer.
   - UI erweitern, um für jeden Baustein Einstellmöglichkeiten (z. B. Selektoren) festzuhalten.

### Phase 2 – Tabellen & Ergebnisdefinition

1. **Datenimport**
   - Tabellen-Upload (CSV/Excel) integrieren, um Listen von EANs oder ähnlichen IDs einzulesen.
   - UI-Komponente zum Auswählen der relevanten Spalten (z. B. Produktname, Preis, Händler).
2. **Scraping-Regeln anwenden**
   - Mapping zwischen importierten Spalten und zu scrapenden Informationen definieren.
   - Validierungsansichten für Stichproben einbauen.

### Phase 3 – Wissensspeicher / Datenbank

1. **Persistente EAN-Datenbank**
   - Datenbankschema entwerfen (EAN, Quellen, Zeitstempel, Qualitätsstatus).
   - Speicherung der als „gut“ markierten Ergebnisse, um erneutes Scraping zu vermeiden.
2. **Abgleichslogik**
   - Vor dem Scrape prüfen, ob zu einer EAN bereits aktuelle Informationen vorliegen.
   - Aktualisierungen versionieren und Änderungslogiken definieren.

### Phase 4 – Reporting & Export

1. **Ergebnisaufbereitung**
   - Zusammenstellen aller finalen Datensätze aus Scraper, Datenbank und manuellen Ergänzungen.
   - Qualitätssicherung (Vollständigkeit, Plausibilität).
2. **Export-Pipeline**
   - Ausgabe als Excel-/CSV-Sheet mit klar definiertem Layout.
   - Optional: API- oder Datenbank-Export für weitere Systeme.

## Nächste konkrete Aufgaben

- [ ] Backend-Service für Screenshot + DOM-Analyse konzipieren (Technologie festlegen, Architekturdiagramm erstellen).
- [ ] API-Schnittstelle zwischen Frontend und Preview-Service definieren.
- [ ] UX-Prototyp für Tabellen-Upload und Spaltenauswahl skizzieren.
- [ ] Datenbanktechnologie evaluieren (z. B. PostgreSQL, SQLite, Document Store) und Anforderungen dokumentieren.
- [ ] Kriterien für „vertrauenswürdige“ Daten festlegen (Versionierung, Freigabeprozess).

## Zusammenarbeit & Kommunikation

- Entscheidungen zu Technologien, Datenmodellen und Governance bitte im Team-Channel festhalten.
- Für jedes Feature eine kurze Spezifikation schreiben (Problem, Ziel, offene Fragen, Definition of Done).
- Pull-Requests sollten Tests, Screenshots oder GIFs enthalten, die die neue Funktion zeigen.

## Entwicklung & Setup

```bash
npm install
npm run dev
```

> Hinweis: Bis zur Implementierung des Backends liefern die Preview-Bereiche Platzhaltertexte. Backend-Endpoints bitte mit `/.env`-Konfigurationen anbinden, sobald verfügbar.

---

Fragen, Ideen oder Änderungswünsche? Meldet euch gern im Projekt-Channel. So behalten wir den Überblick und können die nächsten Schritte gemeinsam priorisieren.
