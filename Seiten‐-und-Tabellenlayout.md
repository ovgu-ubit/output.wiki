# Dokumentation: Seiten- und Tabellenlayout der UI

Diese Dokumentation beschreibt das grundlegende Design- und Layoutsystem der "Output"-Webanwendung. Die Anwendung basiert auf Angular und nutzt Angular Material für die UI-Komponenten.

## 1. Globales Seitenlayout

Das Seitenlayout ist konsistent über die gesamte Anwendung hinweg aufgebaut und besteht aus drei Hauptbereichen:

### 1.1 Globaler Header (Navigation)
Der Header (`mat-toolbar`) ist am oberen Bildschirmrand fixiert und dient als zentrale Navigationsleiste (`primary-toolbar`).
- **Logo & Titel**: Verlinkung zur Startseite.
- **Hauptnavigation**: Direkter Zugriff auf "Publikationen", "Personen" und "Berichte".
- **Dropdown-Menüs**:
  - **Stammdaten verwalten**: Zugriff auf Institute, Verträge, Verlage, Förderer etc.
  - **Verwaltung**: Administrative Funktionen wie Importe, Exporte, Konfiguration und Dublettenprüfung.
  - **Workflows**: Verwaltung von Import-, Export- und Validierungsworkflows.
- **Benutzerbereich**: Login-Button bzw. Benutzerprofil und Logout-Funktion.

### 1.2 Breadcrumbs
Direkt unter dem Header wird auf den meisten Seiten eine Breadcrumb-Komponente (`app-breadcrump`) angezeigt. Diese dient der Orientierung und ermöglicht die schnelle Rückkehr zu übergeordneten Ebenen (z. B. von einer Detailansicht zurück zur Liste).

### 1.3 Dashboard-Layout (Startseite)
Die Startseite verwendet ein Kachel-Design (`mat-card`), um schnellen Zugriff auf die wichtigsten Programmbereiche zu ermöglichen:
- **Publikationsübersicht**
- **Statistiken**
- **Verwaltung**
Diese Kacheln sind in einem flexiblen Layout (`flex-flow: row wrap`) angeordnet und passen sich der Bildschirmgröße an.

### 1.4 Inhaltsbereich (Allgemein)
Der eigentliche Inhalt wird über den `router-outlet` geladen. In der Regel handelt es sich hierbei entweder um eine Listenansicht (Tabelle), ein Formular oder einen Bericht.

---

## 2. Tabellenlayout (`appTable`)

Die zentrale Komponente für die Datendarstellung ist die `appTable`-Komponente. Sie bietet eine einheitliche Schnittstelle für alle Listenansichten in der Anwendung.

### 2.1 Aufbau der Tabellenseite
Eine typische Tabellenseite ist wie folgt strukturiert:

1. **Tabellen-Toolbar (`secondary-toolbar`)**:
   - Zeigt den Namen der Entität und die Anzahl der Datensätze an.
   - Enthält Aktionsbuttons wie "Hinzufügen", "Löschen" oder "Zusammenführen".
   - Bietet Platz für kontextspezifische Buttons (z. B. Exports).
2. **Filter- und Paginierungsbereich**:
   - **Volltextsuche**: Über die `app-table-filter`-Komponente.
   - **Seitensprung**: Ein Eingabefeld, um direkt zu einer bestimmten Seite zu navigieren.
   - **Paginator**: Steuerung der Datensätze pro Seite (Standard: 10, 20, 100).
3. **Daten-Tabelle**:
   - Basierend auf `mat-table`.
   - Unterstützt horizontales Scrollen bei breiten Inhalten (`table-wide`).

### 2.2 Funktionen der Tabelle
- **Sortierung**: Unterstützung von Multi-Column-Sort. Die Sortierreihenfolge wird durch Pfeilsymbole und kleine Zahlen im Header visualisiert.
- **Spaltenfilter**: Jede Spalte verfügt über ein individuelles Filterfeld im Header für gezielte Suchen.
- **Selektion**: Eine Checkbox-Spalte ermöglicht die Auswahl mehrerer Zeilen für Massenaktionen (z. B. Löschen).
- **Aktionen**: Eine fixierte Spalte (meist am Anfang) enthält Buttons zum Bearbeiten (Stiftsymbol) oder Ansehen (Augensymbol) eines Datensatzes.

### 2.3 Unterstützte Spaltentypen
Die Tabelle verarbeitet verschiedene Datentypen automatisch mit passender Formatierung:
- **String / Number**: Standardtext oder formatierte Zahlen.
- **Euro**: Währungsformatierung.
- **Datum / Zeit**: Formatierung gemäß deutscher Lokalisierung (TT.MM.JJJJ HH:mm).
- **Boolean**: Darstellung als Checkbox-Icon.
- **DOI / ORCID / GND**: Automatische Verlinkung zu externen Registrierungsstellen.
- **Pubs**: Zeigt die Anzahl verknüpfter Publikationen mit einem Link zur gefilterten Ansicht.
- **Link**: Externe oder interne Routen-Links.

---

## 3. Designvorgaben und Styling

Das Styling ist zentral in `styles.scss` definiert und folgt dem Corporate Design der Universität (OVGU-Thema).

### 3.1 Farbwelt
- **Primärfarbe**: Ein dunkles Rot/Maroon (OVGU-Farbe).
- **Hintergründe**: Die Tabelle nutzt ein Zebra-Design zur besseren Lesbarkeit:
  - Ungerade Zeilen: Weiß (`neutral 100`).
  - Gerade Zeilen: Sehr helles Grau (`secondary 98`).
  - Hover-Effekt: Zeilen werden beim Überfahren mit der Maus hervorgehoben (`primary 90`).

### 3.2 Typografie und Abstände
- **Schriftgröße**: Innerhalb der Tabellenzellen wird eine Schriftgröße von `12px` verwendet, um eine hohe Informationsdichte zu ermöglichen.
- **Kürzung**: Lange Texte werden automatisch gekürzt (`tableTruncate`). Der vollständige Text ist bei Mouseover via Tooltip sichtbar.
- **Rahmen**: Zellen sind durch dezente graue Linien voneinander getrennt.

---

## 4. Formulare und Dialoge

Formulare werden meist in Dialogfenstern (`mat-dialog`) geöffnet.
- **Maximierung**: Große Formulare (wie das Publikationsformular) können auf Vollbild maximiert werden.
- **Layout**: Innerhalb der Formulare werden `mat-form-field` Komponenten verwendet, die farblich auf das globale Thema abgestimmt sind.
- **Validierung**: Fehler werden direkt am Feld angezeigt und durch Snackbars (Erfolg, Warnung, Fehler) ergänzt.
