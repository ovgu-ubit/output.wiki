# Mission Statement
Output unterstützt wissenschaftliche Bibliotheken dabei, Publikationsaufkommen und zugehörige Kosten und Verträge transparent nachzuvollziehen. Es ermöglicht sowohl einen schnellen Überblick als auch detaillierte Auswertungen, um strategische Entscheidungen im Bereich Open Access fundiert treffen zu können – insbesondere hinsichtlich Kostenentwicklung, Vertragsgestaltung und Fördermechanismen.

Aus Entwicklersicht ist Output so entworfen, dass es langfristig wartbar und veränderungsfähig bleibt. Rahmenbedingungen, Förderlogiken oder Vertragssituationen ändern sich regelmäßig – daher muss das System sich anpassen lassen, ohne dass die Architektur bricht, sodass Erweiterungen, Feature Requests und neue Partnereinrichtungen stabil, nachvollziehbar und mit geringem Aufwand umgesetzt werden können.

Output ist eine Weiterentwicklung von Output.UP, entwickelt von der UB Potsdam.

# System-Prinzipien
## Erweiterbarkeit vor Speziallogik

Neue Anforderungen entstehen regelmäßig durch Verträge, Verlage, Förderregularien und lokale Prozesse.
Daher werden Regeln und Datenmodelle abstrahiert, statt Sonderfälle fest einzucodieren.
Jeder „Sonderfall“ ist ein Hinweis auf eine fehlende generelle Struktur, nicht auf ein Individuum.

→ Wenn eine Ausnahme auftaucht, wird zuerst gefragt:
„Was ist der allgemeine Mechanismus dahinter?“

## Konfiguration statt Forking

Neue Einrichtungen, Kostenmodelle oder Datenquellen führen nicht zu Codekopien oder Varianten.
Stattdessen werden Unterschiede über Parameter, Abbildungen und Konfigurationsschichten abgebildet.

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
* Manuelle Eingaben
   * Sachbearbeitende
   * Meldende Personen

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

### PostgreSQL Datenbank
* Enthält alle relevanten Informationen
* Kommunikation wird automatisch durch das Backend verwaltet
* Wird über Migrationen auf neuen Versionen aktualisiert ohne dass Daten verloren gehen

# Systementwurf

## Grenzen des Systems

### Einheitliches Datenmodell
* Beliebige Datenformate können importiert werden
* Import-Definitionen bilden diese Formate auf das Output-Datenmodell ab
* Nach der Abbildung ist die Datenquelle unerheblich für die Weiterverarbeitung

### Vertragslogik
* Verträge können mit allen Bedingungen eingegeben werden
* Vertragsmodelle definieren, wie diese Bedingungen auf die Publikationen und deren Rechnungen anzuwenden sind (Regelsatz)

### Reporting
* Reports können zwar auf Entitätsebene gefiltert werden, aber bilden immer die Wahrheit im System ab
* Reports verändern keine Daten
* Spezielle Abbildungen für Reports (z.B. Zusammenfassung von OA-Kategorien) müssen im Nachgang erfolgen

## Erweiterungspunkte
Zur Ableitung und Einbindung von eigenen Implementierungen für
* Spezielle Importe und Anreicherungen
* Spezielle Exporte
* Spezielle Plausibilitätsprüfungen
* Spezielle Vertragsmodelle
* Spezielle Diagramme

Aber auch für systemseitige Dienste wie
* Initialisierung der Datenbank mit Stammdaten
* Authentifizierung und Autorisierung

## Sicherheit
Output verfolgt einen Secury-by-Backend-Ansatz. D.h. sensible Daten werden nur über das Backend bereitgestellt bei erfolgreicher Authentifizierung und Autorisierung. Im Frontend werden Berechtigungen nur zur Steuerung der Bedienoberfläche genutzt. Das Sicherheitskonzept ist deklarativ und daher mit verschiedenen Technologien nutzbar.

Fünf Rollen werden in Output unterschieden:
| Rolle                      | Beschreibung                                                                                           |
| ------------------------- | ----------------------------------------------------------------------------------------------------- |
| **Öffentlicher Zugriff** | Kann alle Übersichtstabellen einsehen                                       |
| **Authentifizierter Nutzer** | Kann zusätzlich Statistiken einsehen und Einzeldaten, aber ohne Kosteninformationen                          |
| **Reader**             | Kann zusätzlich Kostendaten einsehen und Exporte starten                                  |
| **Publication Writer** | Kann zusätzlich Publikationsdaten verändern, aber keine Stammdaten                                             |
| **Writer**             | Kann zusätzlich Stammdaten bearbeiten und Plausibilitätsprüfungen starten                          |
| **Admin**              | Vollzugriff, kann zusätzlich Importe und Anreicherungen starten sowie die Konfiguration bearbeiten |


## Protokollkonzept
* Workflows wie Importe erzeugen nachvollziehbare Protokolle
   * Fehler werden angezeigt mit Ursache
   * Bei Matching-Konflikten werden nötige Informationen angezeigt, um diese später auflösen zu können
* Anwendung von Vertragsmodellen ist nachvollziehbar
* Veränderungen an Entitäten werden protokolliert

## Konfigurationsfluss
* Durch Anpassung der Konfiguration ist Output für verschiedene Einrichtungen nutzbar (siehe Details unter [[Konfiguration|Konfiguration]])
* Environment-Dateien für Back- und Frontend enthalten
   * Web- und Systempfade
   * Autorisierungseinstellungen
   * Secrets
* Datenbankkonfiguration ist zur Laufzeit veränderbar und enthält
   * Konfiguration der Einrichtungsbezeichnungen
   * Verfügbare Workflows und Felder

## Wartbarkeit
* Healthcheck-Endpoint ermöglicht Admin-Sicht auf Systemparameter
* Server-Logs enthalten Details zu Problemen und Nutzung 
* Testdefinitionen sichern die Qualität des Quellcodes

# Kernbegriffe

## Publikation
Eine Publikation ist jede für die Einrichtung interessante Veröffentlichung, z.B. Artikel, Bücher, Kapitel, Blogs. Sie stellt die zentrale Entität in Output dar, in der bibliografische, personelle, finanzielle und Open-Access-bezogene Informationen zusammenkommen. Der konkrete Inhalt einer Publikation ist dabei nicht relevant, sondern die Meta-Informationen.

## Sperrung
Eine Publikation und ihre Informationsbereiche können gesperrt werden. Dann ist eine Änderung der Daten durch Nutzer oder Workflows nicht mehr möglich. Damit stellen gesperrte Datensätze die finale Form der Bearbeitung dar und können weiterverarbeitet werden.

## Person
Dies sind i.d.R. natürliche Personen, die im Namen der Einrichtung sich an Publikationen beteiligen können. Neben Vor- und Nachnamen können auch Identifikatoren wie ORCID oder GND-ID gepflegt werden. Einer Person können mehrere Institute zugeordnet werden.

## Institut
Eine Untereinheit der Einrichtung, die hierarchisch in Beziehung gesetzt werden können. So können verschiedene Organisationsebenen, z.B. Fakultät - Institut - Lehrstuhl, abgebildet werden. 

## Beteiligung
Eine Beteiligung ist die Kombination aus einer Publikation, einer Person, einem Institut sowie einer Rolle (z.B. Autor, Gutachter). Eine Publikation kann mehrere Beteiligungen (auch ein und derselben Person) enthalten. Eine Beteiligung kann "corresponding" sein

## "Corresponding"
Im Sinne von Output bedeutet eine Corresponding-Beteiligung, dass die Publikation maßgeblich von der Einrichtung erarbeitet wurde und diese dafür finanzielle Verantwortung übernimmt. Dies deckt sich mit der entsprechenden Definition im Kontext der DEAL-Verträge.

## Vertrag
Publikationen können Verträgen zugeordnet werden. Dies sind Vereinbarungen mit einem Verlag, in denen die Abwicklung der Publikationskosten geregelt sind. Sie können verschiedene Vertragsmodelle enthalten. 

## Vertragsmodell
Dies sind standardisierte Vertragsbausteine, welche die (Weiter-)Berechnung von Kosten regeln. Beispielsweise wird ein Pauschalbetrag gezahlt, der auf alle zugeordneten Publikationen aufgeteilt werden soll.

## Kostenposition
Publikationen und Verträgen können Rechnungen zugeordnet werden. Diese Rechnungen bestehen ihrerseits aus Kostenpositionen, welche aus Netto- und Bruttobeträgen sowie einer Kostenart (z.B. APC) bestehen. Kostenstellen ermöglichen des Weiteren die Abbildung von Finanzflüssen.

## Alias
Vielen Entitäten können mehrere Aliase zugeordnet werden, ein Alias stellt dabei eine Zeichenkette dar. Beim Import von Publikationsdaten liegen die Meta-Informationen i.d.R. als Text vor. Um diese Texte korrekt auf die existierenden Entitäten abzubilden, werden die Aliase jeder Entität geprüft. Wenn eine Importquelle die definierte Alias-Zeichenkette komplett enthält, wird diese der jeweiligen Entität zugeordnet. Dies ermöglicht z.B. auch die Abbildung von Verlagsfusionen.

# Spannungsfelder
Folgende Themen sind noch nicht abschließend geklärt und werden in der Zukunft weiter diskutiert.

## Reportingeinheiten
* Verschiedene Einrichtungen haben verschiedene Reporting-Anforderungen
* Welche Ebene der Institute soll für Auswertung herangezogen werden? Sollen hierarchische Informationen aggregiert werden?
* Wie sollen mit Mehrfachzuordnungen umgegangen werden?
* Wie sollen mit non-corresponding Beteiligungen umgegangen werden?
* Idealerweise konfigurierbar

## Nachvollziehbarkeit
* die Nachvollziehbarkeit von Änderungen ist derzeit eher gering
* bei Workflows werden Textdokumente erzeugt, die nicht wirklich nutzbar sind
* diese Informationen sollten auf DB-Ebene in Entitäten persistent und nachvollziehbar gespeichert werden

## Modellierung von Verträgen und Vertragsmodellen
* Hohe Dynamik und Heterogenität bei Verlagsangeboten
* Publikations- und Subskriptionskomponenten u.U. nicht sauber getrennt
* Vergleichbarkeit stark eingeschränkt
* Datenmodell muss gleichzeitig einheitlich und flexibel sein
* Einem Vertrag sollen mehrere Vertragsmodelle zugeordnet werden können z.B. Hybrid-Flatrate, Gold-Rabatt
* Vertragsmodelle bisher noch nicht abgebildet, Berechnung erfolgt manuell

## Integration in lokale Systeme
* Viele Informationen werden schon an anderen Stellen gepflegt, z.B. Bibliografien, Bibliothekssystem, Finanzsystem, Forschungsinformationssystem, Personenverzeichnis
* verschiedene Systeme sind in den Einrichtungen im Einsatz
* Integration dieser Daten wünschenswert
* Auch Export der Daten in diese Systeme ermöglichen
* Data Contracts als Systembausteine mit Datenformat, Abbildungen und ggf. Geschäftslogik

