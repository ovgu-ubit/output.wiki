# Mission Statement
Output unterstützt wissenschaftliche Bibliotheken dabei, Publikationsaufkommen und zugehörige Kosten und Verträge transparent nachzuvollziehen. Es ermöglicht sowohl einen schnellen Überblick als auch detaillierte Auswertungen, um strategische Entscheidungen im Bereich Open Access fundiert treffen zu können – insbesondere hinsichtlich Kostenentwicklung, Vertragsgestaltung und Fördermechanismen.

Aus Entwicklersicht ist Output so entworfen, dass es langfristig wartbar und veränderungsfähig bleibt. Rahmenbedingungen, Förderlogiken oder Vertragssituationen ändern sich regelmäßig – daher muss das System sich anpassen lassen, ohne dass die Architektur bricht, sodass Erweiterungen, Feature Requests und neue Partnereinrichtungen stabil, nachvollziehbar und mit geringem Aufwand umgesetzt werden können.

Output ist eine Weiterentwicklung von Output.UP, entwickelt von der UB Potsdam.

# Design-Prinzipien
## Erweiterbarkeit vor Speziallogik

Neue Anforderungen entstehen regelmäßig durch Deals, Verlage, Förderregularien und lokale Prozesse.
Daher werden Regeln und Datenmodelle abstrahiert, statt Sonderfälle fest einzucodieren.
Jeder „Sonderfall“ ist ein Hinweis auf eine fehlende generelle Struktur, nicht auf ein Individuum.

→ Wenn eine Ausnahme auftaucht, wird zuerst gefragt:
„Was ist der allgemeine Mechanismus dahinter?“

## Konfiguration statt Forking

Neue Einrichtungen, Kostenmodelle oder Datenquellen führen nicht zu Codekopien oder Varianten.
Stattdessen werden Unterschiede über Parameter, Mappings und Konfigurationsschichten abgebildet.

→ Ziel: „Ein System, viele Nutzungen“, statt „viele Varianten desselben Systems“.

## Fehler müssen verständlich sein

Fehler sind Teil des Arbeitsflusses – nicht Ausnahmezustand.
Jede Fehlermeldung erklärt daher in Klartext,
* was das System erwartet hat,
* was vorgefunden wurde,
* und welche Schritte wahrscheinlich zur Lösung führen.

→ Debugging soll lernen fördern, nicht Stress erzeugen.

# System Topologie

## Fachliche Ebene

### Datenquellen
* Öffentliche Quellen
   * Indizierungsdienste wie Crossref, Scopus
   * Kostenverzeichnisse wie OpenAPC und OpenCost
   * Repositorien und Bibliografien
* Lokale Quellen
   * Vertragsdaten aus LBS/FOLIO
   * Finanzdaten aus HIS/ERP
   * CRIS/FIS
   * Verlagsdashboards

### Import und Normalisierung
* Publikationsübersichten können importiert werden
   * Auf Dateibasis (CSV, XLSX, XML, JSON)
   * Auf API-Basis (XML, JSON)
* Publikationen werden automatisch angelegt, sofern sie noch nicht existieren (Test auf Basis von Identifikatoren und Titel)
* Relevante Informationen werden auf Stammentitäten abgebildet wie Personen, Institute, Verträge, Verlag, Kostenstellen oder Kostenarten
* Informationen aus Datenquellen werden über konfigurierbare Aliase normalisiert (z.B. Publikationstyp "Journalartikel" mit Aliasen "article" und "artikel")

### Manuelle Prüfung und Anreicherung
* Die importierten Publikationen werden durch Sachbearbeitende geprüft und angereichert
* Dabei unterstützen automatische Anreicherungsfunktionen z.B. über Unpaywall zum OA-Status
* Dubletten können durch Zusammenführungen aufgelöst werden
* Plausibilitätschecks überprüfen die semantische Integrität

### Analyse und Berichte
* Daten können über verschiedene Filtersichten tabellarisch und grafisch aufbereitet werden
* Diagramme können für Publikationsanzahl oder Kosten erstellt werden
* Daten können in verschiedenen Formaten exportiert werden, in Dateien oder über einen API-Endpoint
* Für jeden Datensatz können die geänderten Informationen nachvollzogen werden

## Technische Ebene
Output ist in drei Layer unterteilt: Frontend als Web-Anwendung, Backend als unabhängige Serveranwendung und Datenbank zur Persistierung.

### Angular Frontend
* Publikationsmodul - Publikationstabelle und -formular
* Stammdatenmodul - Stammdatentabellen und -formulare
* Verwaltungsmodul - Importe, Anreicherungen, Exporte, Plausibilitätsprüfungen und Konfiguration
* Statistikmodul - Diagramme und Filter
* Kommunikation mit Backend über HTTP im JSON-Format oder mit Dateiübertragung (für Dateiimporte)

### Nest.JS Backend
* definiert das Datenschema über TypeORM in Entitäten
* Geschäftslogik wird über Services abgebildet
* Endpoints und Zugriffsmodell wird über Controller abgebildet
* in Module unterteilt aus jeweils mindestens einer Entität, einem Service und einem Controller
* Extension Points zur Ableitung und Einbindung von eigenen Implementierungen
  * `AbstractImport` - definiert Importe
  * `AbstractExport` - definiert Exporte
  * `AbstractPlausibilityCheck` - definiert Plausibilitätsprüfungen
  * `InitService` - definiert die Dateninitialisierung
  * `AuthorizationService` - definiert wie Rollen zu Nutzern zugeordnet werden

### Postgres Datenbank
* Enthält alle relevanten Informationen
* Kommunikation wird automatisch durch das Backend verwaltet
* Wird über Migrationen auf neuen Versionen geupdatet ohne dass Daten verloren gehen

# Workflow
* Hauptquelle für neue Publikationen sind die Import-Funktionen
* Import- und Anreicherungsfunktionen können genutzt werden, um weitere Informationen zu den Publikationen zu erhalten
* Publikationen/Informationen können von Sachbearbeitenden geprüft und ggf. ergänzt werden
* Entscheidungsträger können das Publikationsaufkommen und die assoziierten Kosten analysieren
* Informationen zu Publikationen können an weitere Datenkonsumenten weitergegeben werden