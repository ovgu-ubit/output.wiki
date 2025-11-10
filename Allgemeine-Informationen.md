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

### Überblick

#### Datenquellen
* Öffentliche Quellen
   * Indizierungsdienste wie Crossref, Scopus
   * Kostenverzeichnisse wie OpenAPC und OpenCost
   * Repositorien und Bibliografien
* Lokale Quellen
   * Vertragsdaten aus LBS/FOLIO
   * Finanzdaten aus HIS/ERP
   * CRIS/FIS
   * Verlagsdashboards

#### Import und Normalisierung
* Publikationsübersichten können importiert werden
   * Auf Dateibasis (CSV, XLSX, XML, JSON)
   * Auf API-Basis (XML, JSON)
* Publikationen werden automatisch angelegt, sofern sie noch nicht existieren (Test auf Basis von Identifikatoren und Titel)
* Informationen aus Datenquellen werden über konfigurierbare Aliase normalisiert (z.B. Publikationstyp "Journalartikel" mit Aliasen "article" und "artikel") und den Stammentitäten zugeordnet




# Workflow
* Hauptquelle für neue Publikationen sind die Import-Funktionen
* Import- und Anreicherungsfunktionen können genutzt werden, um weitere Informationen zu den Publikationen zu erhalten
* Publikationen/Informationen können von Sachbearbeitenden geprüft und ggf. ergänzt werden
* Entscheidungsträger können das Publikationsaufkommen und die assoziierten Kosten analysieren
* Informationen zu Publikationen können an weitere Datenkonsumenten weitergegeben werden