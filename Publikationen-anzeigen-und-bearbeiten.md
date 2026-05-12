# Publikationen anzeigen und bearbeiten

Diese Dokumentation beschreibt die Funktionen zur Anzeige und Bearbeitung von Publikationsdaten in der Output-Anwendung.

## 1. Übersicht

Die Verwaltung von Publikationen ist das Herzstück der Anwendung. Hier werden bibliografische Informationen, Personenbeteiligungen, Open-Access-Status und finanzielle Details zentral erfasst und gepflegt.

## 2. Publikationen anzeigen

Die Hauptansicht der Publikationen bietet eine tabellarische Übersicht aller erfassten Datensätze.

### 2.1 Die Publikationstabelle
Die Tabelle zeigt die wichtigsten Informationen auf einen Blick:
- **Titel und DOI**: Die primären Identifikationsmerkmale.
- **Autor*innen**: Die am Werk beteiligten Personen.
- **Datum**: Das Publikationsdatum.
- **Status**: Der aktuelle Bearbeitungsstatus der Publikation.

### 2.2 Filtern und Suchen
Über die Filteransicht (Filter-Button oberhalb der Tabelle) können Publikationen nach verschiedenen Kriterien eingegrenzt werden:
- **Zeitraum**: Filterung nach Publikations- oder Berichtsjahr.
- **Status**: Anzeige von Entwürfen, validierten oder gelöschten Datensätzen.
- **Institution**: Filterung nach beteiligten Instituten oder Abteilungen.
- **OA-Kategorie**: Filterung nach dem Open-Access-Status.

### 2.3 Tabellenfunktionen
- **Sortierung**: Durch Klick auf die Spaltenüberschriften kann die Liste sortiert werden.
- **Aktionen**: Jede Zeile bietet Quick-Actions zum Bearbeiten, Anzeigen des Änderungsprotokolls oder zum (Soft-)Löschen.

---

## 3. Publikationen bearbeiten

Durch Klick auf das Bearbeiten-Icon (Stift) öffnet sich der Bearbeitungsdialog. Dieser ist in mehrere thematische Abschnitte unterteilt, die über ein Akkordeon-Menü erreichbar sind.

### 3.1 Basis-Informationen
Im oberen Bereich werden die grundlegenden Daten gepflegt:
- **ID & Status**: Systeminterne Kennung und Bearbeitungsstatus.
- **Titel**: Der vollständige Titel der Publikation.
- **DOI & Link**: Digitale Objekt-Identifikatoren und direkte Links zur Veröffentlichung.
- **Weitere Identifikatoren**: Über eine separate Tabelle können weitere IDs (z.B. Scopus-ID, PubMed-ID) hinterlegt werden.

### 3.2 Personeninformationen
Hier werden die Urheber der Publikation verwaltet:
- **Autor*innen-Angabe**: Die textuelle Repräsentation der Autorenzeile.
- **Beteiligte Personen der Institution**: Eine Verknüpfung zu den in der Master-Datenbank hinterlegten Personen. Hier können Rollen (z.B. Erstautor, Corresponding Author) und die Institutszugehörigkeit pro Person festgelegt werden.

### 3.3 Bibliografische Informationen
Enthält alle Details zur Erscheinungsform:
- **Publikationstyp & Verlag**: Zuordnung zu Kategorien (z.B. Zeitschriftenartikel, Buch) und Verlagen.
- **Größere Einheit**: Verknüpfung zu Journals, Buchreihen oder Sammelwerken.
- **Daten der Veröffentlichung**: Unterscheidung zwischen Online-Release, Print-Datum, Akzeptanz und Einreichung.
- **Zitationsangaben**: Volume, Issue, Seitenbereich und Abstract.

### 3.4 Open-Access-Informationen
Dokumentation des freien Zugangs:
- **OA-Kategorie**: Einstufung nach dem internen Schema (z.B. Gold, Green, Hybrid).
- **Unpaywall-Daten**: Automatisch bezogene Informationen zum OA-Status, der Lizenz und der Quelle.

### 3.5 Finanzielle Informationen
Verwaltung der Kosten und Förderung (nur für berechtigte Rollen sichtbar):
- **Vertrag & Vertragsjahr**: Zuordnung zu Publikationsverträgen (z.B. DEAL).
- **Rechnungen**: Hinterlegung von Einzelrechnungen inklusive Datum und Betrag.
- **Förderer & Grant Numbers**: Angabe von Drittmittelgebern und spezifischen Projektnummern (z.B. DFG-Förderung).

### 3.6 Meta-Informationen & Änderungslog
- **Datenquelle**: Information darüber, woher der Datensatz ursprünglich stammt (z.B. Import aus Web of Science).
- **Zeitstempel**: Anzeige von Erstellungs- und Änderungsdatum.
- **Änderungslog**: Eine detaillierte Historie aller manuellen und automatischen Änderungen am Datensatz.

---

## 4. Besondere Funktionen

### 4.1 Sperren von Abschnitten (Locking)
Einige Abschnitte (Personen, Bibliografie, OA, Finanzen) verfügen über ein Schloss-Symbol. 

> [!TIP]
> Nutzen Sie die Sperrfunktion, um manuell verifizierte Daten vor dem Überschreiben durch automatisierte Import-Prozesse zu schützen.

- **Offen**: Daten können bei einem erneuten Import aus externen Quellen überschrieben werden.
- **Gesperrt**: Der Abschnitt ist vor automatischen Änderungen geschützt. Manuelle Änderungen sind weiterhin möglich, sofern der Nutzer die entsprechenden Rechte besitzt.

### 4.2 Soft-Delete und Wiederherstellung
Publikationen können aus der Datenbank endgültig gelöscht werden, z.B. bei Fehleingaben oder Dubletten. Um zu verhindern, dass eine falsch zugeordnete Publikation immer wieder importiert wird, kann diese auch soft gelöscht werden. Dann werden Datensätze mit diesem Titel oder DOI nicht mehr importiert.

> [!IMPORTANT]
> Soft-gelöschte Datensätze werden standardmäßig in der Hauptübersicht ausgeblendet.

- Sie können über die Filterfunktion ("Soft-gelöschte anzeigen") gefunden werden.
- In den Meta-Informationen eines gelöschten Datensatzes befindet sich ein **Wiederherstellen-Button** (Recycling-Symbol), um die Publikation zu reaktivieren.

### 4.3 Validierung
Bevor eine Publikation für Berichte genutzt werden kann, muss sie oft einen Validierungsprozess durchlaufen. 

> [!WARNING]
> Fehler oder fehlende Pflichtangaben werden im Bearbeitungsdialog oben in einer roten Zusammenfassung angezeigt. Diese müssen behoben werden, um den Status "Validiert" zu erreichen.
