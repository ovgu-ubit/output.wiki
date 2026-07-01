# Export-Workflows (Exporte)

Export-Workflows in Output dienen dem strukturierten Export von Publikations- und Stammdaten aus der Datenbank in verschiedene Ausgabeformate. Die Steuerung der Exporte erfolgt über deklarative Workflows (`ExportWorkflow`-Entität) und nutzt – analog zum Import – die Transformationssprache [JSONata](https://jsonata.org/) zur Aufbereitung der Daten.

---

## 1. Export-Strategien und Formate

Aktuell unterstützt das System die Strategie **`HTTP_RESPONSE`**, bei der die exportierten Daten direkt als Serverantwort zurückgeliefert werden. 

Das Format und das Verhalten der Dateiübertragung werden über das Feld `strategy` konfiguriert:

### Gemeinsame Parameter
* **`format`** (`"json"` | `"xml"` | `"csv"` | `"xlsx"`): Bestimmt das Zielformat des Exports.
* **`disposition`** (`"inline"` | `"attachment"`):
  * `"inline"`: Die Daten werden direkt im Browser angezeigt (für JSON und XML).
  * `"attachment"`: Die Daten werden als Datei zum Download angeboten.

---

### Formatspezifische Konfiguration

#### 1. JSON (`format: "json"`)
* **Beschreibung**: Exportiert die selektierten Publikationen als formatiertes JSON-Array.
* **Optionen**: `disposition` (`"inline"` oder `"attachment"`).

#### 2. XML (`format: "xml"`)
* **Beschreibung**: Konvertiert das Ergebnis der Transformation in ein XML-Dokument.
* **Optionen**:
  * `root_name` (Standard: `"export"`): Der Name des XML-Wurzelelements.
  * `item_name` (Standard: `"item"`): Der Name des Elements für jeden einzelnen Datensatz.

#### 3. CSV (`format: "csv"`)
* **Beschreibung**: Konvertiert die transformierten Daten in eine CSV-Tabelle.
* **Optionen**:
  * `delimiter` (Standard: `";"`): Das Spaltentrennzeichen.
  * `quote_char` (Standard: `'"'`): Das Anführungszeichen zur Maskierung von Texten.
* **Normalisierung**: Da JSONata geschachtelte Strukturen erzeugen kann, werden diese für die CSV-Zeile flachgeklopft (Zellwerte wie Datumsangaben werden als ISO-String gespeichert; Arrays oder Unterobjekte werden als JSON-Zeichenkette serialisiert).

#### 4. Excel (`format: "xlsx"`)
* **Beschreibung**: Erzeugt eine Microsoft Excel-Datei.
* **Optionen**:
  * `sheet_name` (Standard: `"Export"`): Name des Hauptarbeitsblattes.
  * **Hinweis**: Bei Excel muss `disposition` zwingend auf `"attachment"` gesetzt sein.
* **Zusatzfunktion (Stammdaten)**: Wenn die Option `withMasterData` beim Export aktiviert wird, werden der Excel-Datei zusätzliche Reiter mit den systemweiten Stammdaten angehängt.

---

## 2. Stammdaten-Export (Master Data Sheets)

Bei Aktivierung von `withMasterData` (nur für das XLSX-Format verfügbar) fügt das System folgende Tabellenblätter an das Excel-Dokument an:

| Blattname | Spaltenstruktur | Beschreibung |
| :--- | :--- | :--- |
| **Personen** | `id`, `title`, `first_name`, `last_name`, `orcid`, `gnd_id`, `institutes` | Alle erfassten Autoren und deren zugeordnete Institute (mit `\|` getrennt). |
| **Institute** | `id`, `label`, `short_label`, `super_institute` | Organisationshierarchie der Institute inklusive übergeordneter Einheiten. |
| **Größere Einheiten** | `id`, `label`, `doaj_since`, `doaj_until`, `identifiers` | Zeitschriften und Sammelwerke inklusive ISSNs/ISBNs und DOAJ-Laufzeiten. |
| **Verlage** | `id`, `label`, `doi_prefixes` | Verlage und deren registrierte DOI-Präfixe. |
| **Verträge** | `id`, `label`, `publisher`, `start_date`, `end_date`, `internal_number`, `invoice_amount`, `invoice_information`, `gold_option`, `verification_method` | Verlagsverträge mit Laufzeiten, Rechnungsbeträgen und Abrechnungsmodalitäten. |
| **Förderer** | `id`, `label`, `doi`, `ror_id` | Drittmittelgeber inklusive ROR- und DOI-Identifikatoren. |
| **OA-Kategorien** | `id`, `label`, `is_oa` | Erfasste Open-Access-Kategorien und deren OA-Status-Kennzeichnung. |
| **Publikationsarten**| `id`, `label`, `review` | Publikationsmedientypen (z. B. Journal-Artikel) und Peer-Review-Pflicht. |
| **Kostenstellen** | `id`, `label`, `number` | Finanzielle Buchungsstellen. |
| **Kostenarten** | `id`, `label` | Kategorisierung von Kostenpositionen (z. B. APC, Farbgebühren). |

---

## 3. Daten-Transformation (`mapping`)

Die Transformation der Publikationsdaten erfolgt zeilenweise für jede ausgewählte Publikation mithilfe des hinterlegten JSONata-Ausdrucks (`mapping`).

### Kontext der Evaluierung
Das zu exportierende Publikations-Objekt (Entität `Publication`) bildet den Wurzelkontext der Evaluierung. Zusätzlich steht über den Parameter `params` die globale Konfiguration zur Verfügung:
* `params.cfg`: Zugriff auf die Datenbankkonfiguration (z. B. `params.cfg.institution`).

### Beispiel-Mapping
Ein einfaches Mapping zur Reduzierung der exportierten Daten auf Titel, DOI und Autorenzeile:
```jsonata
{
  "title": title,
  "doi": doi,
  "authors": authors,
  "institution": params.cfg.institution_short_label
}
```
Wenn der JSONata-Ausdruck für eine Publikation `null` oder `undefined` zurückgibt, wird dieser Eintrag im Export übersprungen.
