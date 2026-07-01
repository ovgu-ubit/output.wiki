# JSONata-basierte Import-Workflows (Imports)

JSONata-basierte Import-Workflows ermöglichen den hochflexiblen Import von Publikationsdaten aus unterschiedlichen Quellen. Im Gegensatz zu den Legacy-Importen sind diese Workflows über eine JSON-Struktur frei konfigurierbar. Kernstück ist die Transformationssprache [JSONata](https://jsonata.org/), mit der beliebige XML-, JSON-, CSV- oder Excel-Datenstrukturen in das interne Datenmodell von Output überführt werden.

---

## 1. Import-Strategien (`strategy_type`)

Jeder Import-Workflow basiert auf einer von vier Strategien, die festlegen, wie die Daten bezogen werden:

### 1. FILE_UPLOAD
* **Beschreibung**: Wird für den manuellen Upload von Dateien (CSV, Excel, XML, JSON) über die Benutzeroberfläche genutzt.
* **Besonderheiten**: Benötigt keine Server-URLs. Die hochgeladene Datei wird direkt geparst und der Transformations-Pipeline übergeben.

### 2. URL_DOI
* **Beschreibung**: Wird zur Anreicherung oder zum direkten Import einer einzelnen Publikation über deren Digital Object Identifier (DOI) verwendet.
* **Parameter**:
  * `url_doi`: Die URL-Vorlage, die den Platzhalter `[doi]` enthält (z. B. `https://api.crossref.org/works/[doi]`).
  * `get_doi_item`: JSONata-Ausdruck, um das gewünschte Publikationsobjekt aus der Serverantwort zu extrahieren.

### 3. URL_QUERY_OFFSET
* **Beschreibung**: Sucht über eine API nach Publikationen (z. B. für das Berichtsjahr oder die Institution) und blättert mithilfe von Paging-Parametern durch die Ergebnisse.
* **Parameter**:
  * `url_count`: URL zur Abfrage der Gesamtzahl der Treffer.
  * `url_items`: URL zum Abrufen der eigentlichen Datensätze.
  * `max_res` (Standard: `20`): Anzahl der Einträge pro Seite (Limit).
  * `max_res_name` (optional): Name des Query-Parameters für das Limit (z. B. `rows` oder `limit`).
  * `request_mode` (`"offset"` | `"page"`): Bestimmt, ob per Offset (Datensatz-Index) oder Seite geblättert wird.
  * `offset_name` (optional): Name des Query-Parameters für das Paging (z. B. `offset` oder `page`).
  * `offset_start` (Standard: `0`): Der Startwert für das Paging.
  * `get_count`: JSONata-Ausdruck zur Ermittlung der Gesamtanzahl aus der `url_count`-Antwort.
  * `get_items`: JSONata-Ausdruck zur Extraktion des Arrays der Publikationen aus der `url_items`-Antwort.
  * `search_text_combiner` (Standard: `" "`): Trennzeichen, um mehrere Suchbegriffe in der URL zusammenzuführen.

### 4. URL_LOOKUP_AND_RETRIEVE
* **Beschreibung**: Ein zweistufiger Import-Prozess. Zuerst wird eine Liste von IDs abgerufen (Lookup) und anschließend für jede ID ein separater Detail-Abruf gestartet (Retrieve).
* **Parameter** (zusätzlich zu den Paging-Parametern):
  * `url_lookup`: URL für die anfängliche ID-Suche.
  * `url_retrieve`: URL zum Abruf der Details einer Publikation (enthält `[id]` oder `[lookup_id]`).
  * `get_count`: JSONata-Ausdruck zur Ermittlung der ID-Anzahl aus dem Lookup.
  * `get_lookup_ids`: JSONata-Ausdruck zur Extraktion der IDs aus dem Lookup (liefert ein Array).
  * `get_retrieve_item`: JSONata-Ausdruck zur Extraktion des Publikationsobjekts aus der Detail-Antwort.
  * `lookup_format` / `retrieve_format` (Standard: `json`): Datenformat des jeweiligen Schritts (`json` | `xml`).

---

## 2. Platzhalter in URL-Templates

Innerhalb der URLs können in eckigen Klammern Platzhalter definiert werden, die vor dem Absenden der HTTP-Anfrage dynamisch ersetzt werden.

### Konfigurations-Platzhalter
Diese Werte werden aus den globalen Einstellungen oder dem aktuellen Kontext der Ausführung geladen:
* `[year]`: Das ausgewählte Berichtsjahr (z. B. `2025`).
* `[search_tags]`: Die in der Konfiguration hinterlegten Suchbegriffe der Institution.
* `[affiliation_tags]`: Die hinterlegten Affiliations-Begriffe.
* `[max_res]`, `[max_res_name]`, `[offset_name]`, `[offset_count]`: Entsprechende Werte aus der Strategie-Konfiguration.
* `[<config_key>]`: Beliebige weitere Schlüssel aus der Datenbankkonfiguration (z. B. API-Keys).

### Array-Verarbeitung (`join`)
Enthält ein Platzhalter ein Array (z. B. `search_tags`), kann über den Filter `|join:` ein Trennzeichen definiert werden:
* Beispiel: `[search_tags|join: OR ]` konvertiert `["ovgu", "magdeburg"]` zu `ovgu OR magdeburg`.

### Laufzeit-Platzhalter
Werden für die Iteration und Einzelabfragen zur Laufzeit eingesetzt:
* `[doi]`: Die DOI der abzufragenden Publikation (nur bei `URL_DOI`).
* `[id]` / `[lookup_id]`: Die ID der abzufragenden Publikation (nur bei `URL_LOOKUP_AND_RETRIEVE`).
* `[offset]`: Der berechnete Offset-Wert (im Modus `"offset"`).
* `[page]`: Die berechnete Seitenzahl (im Modus `"page"`).

---

## 3. Daten-Transformation (`mapping`)

Das Feld `mapping` enthält den JSONata-Ausdruck, der auf jedes importierte Roh-Element angewendet wird. 

### Kontext der Evaluierung
Das Rohelement bildet das Hauptobjekt (Wurzelkontext). Zusätzlich steht das Objekt `params` zur Verfügung:
* `params.cfg`: Ermöglicht den Zugriff auf alle administrativen Einstellungen der Datenbank (z. B. `params.cfg.institution`).

### Ziel-Datenmodell (`JSONataParsedObject`)
Der JSONata-Ausdruck muss ein Objekt zurückgeben, welches die folgenden Felder des internen Datenmodells von Output bedient:

* **Bibliografische Daten**:
  * `title` (String): Titel der Publikation.
  * `doi` (String): DOI der Publikation.
  * `link` (String): URL zur Publikation.
  * `pub_type` (String): Typ der Publikation.
  * `language` (String): ISO-Sprachcode.
  * `license` (String): Lizenzangabe (z. B. `CC-BY 4.0`).
  * `abstract` (String): Kurzfassung.
  * `volume`, `issue`, `first_page`, `last_page`, `page_count` (String/Number): Band, Heft und Seitenangaben.
  * `publisher_location`, `edition`, `article_number` (String).
  * `pub_date`, `pub_date_print`, `pub_date_accepted`, `pub_date_submitted` (Date): Relevante Datumsangaben.
  * `peer_reviewed` (Boolean): Peer-Review-Status.
* **Verknüpfte Entitäten**:
  * `publisher`: Objekt `{ label: String }` (Verlag).
  * `greater_entity`: Objekt `{ label: String, identifiers: [ { type: String, value: String } ] }` (übergeordnete Entität wie Zeitschrift mit ISSN oder Buch mit ISBN).
  * `oa_category` (String): Name der Open-Access-Kategorie.
  * `contract` (String): Zugeordneter Verlagsvertrag.
  * `funder`: Array von Förderern `[ { label: String, doi?: String } ]`.
* **Autoren**:
  * `authors` (String): Vollständige Autorenzeile als Text.
  * `authors_inst`: Array von Autoren der eigenen Institution:
    ```json
    [
      {
        "first_name": "Max",
        "last_name": "Mustermann",
        "orcid": "0000-0002-1825-0097",
        "affiliation": "Institut für Informatik"
      }
    ]
    ```
* **Finanzen / Rechnungen (`invoices`)**:
  * Array von Rechnungen und deren Einzelpositionen:
    ```json
    [
      {
        "number": "RE-12345",
        "date": "2025-02-15",
        "booking_date": "2025-03-01",
        "booking_amount": 1200.50,
        "cost_center": "KST-9900",
        "cost_items": [
          {
            "euro_value": 1008.82,
            "vat": 19.0,
            "orig_value": 1008.82,
            "orig_currency": "EUR",
            "cost_type": "APC"
          }
        ]
      }
    ]
    ```

---

## 4. Gemeinsame Einstellungen und Filter

Jeder Workflow bietet Steuerungsparameter zur Qualitätssicherung und Ablaufsteuerung:

* **`exclusion_criteria`** (JSONata-Ausdruck): Wenn dieser Ausdruck für ein Element `true` ergibt, wird der Eintrag übersprungen und nicht importiert.
* **`only_import_if_authors_inst`** (Boolean): Wenn aktiv, werden Publikationen ohne zuzuordnende Autoren der eigenen Institution (leeres `authors_inst`-Array nach Transformation) verworfen.
* **`format`** (`"json"` | `"xml"` | `"csv"` | `"xlsx"`): Legt das Eingangsformat fest. 
  * Bei `"csv"` müssen zusätzliche Felder wie `delimiter`, `quote_char`, `skip_first_line` und `encoding` angegeben werden.
* **`delayInMs`** / **`parallelCalls`**: Dienen dem Rate-Limiting bei API-Importen, um Server-Blockaden (z. B. HTTP 429) zu vermeiden.
