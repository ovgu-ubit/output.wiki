# Datenmodell der Output-Anwendung

Dieses Dokument beschreibt das relationale Datenmodell des Backends (`output-api`) der Output-Anwendung. Das Datenmodell wird über TypeORM-Entitäten in TypeScript definiert und in einer PostgreSQL-Datenbank persistiert.

---

## 1. Übersicht & Architektur

### 1.1 Allgemeine Konventionen
* **Primärschlüssel**: Fast alle Entitäten nutzen einen automatisch generierten numerischen Primärschlüssel (`id: number`, PostgreSQL `serial` / `integer`).
* **Datums- und Zeitfelder**: Werden als `timestamptz` (Timestamp with time zone) gespeichert, um Zeitzonenprobleme beim Im- und Export zu vermeiden.
* **Audit- und Lifecycle-Spalten**:
  * `import_date` / `created_at`: Erstellungszeitpunkt.
  * `edit_date` / `modified_at`: Automatisch aktualisierter Änderungszeitpunkt.
  * `delete_date` / `deleted_at`: Soft-Delete-Zeitstempel (TypeORM `@DeleteDateColumn`).
* **Sperren (Locks)**: Viele Entitäten verfügen über `locked_at` oder differenzierte Sperrflags (z. B. `locked_biblio`, `locked_oa`), um Datensätze bei paralleler Bearbeitung oder während Batch-Läufen zu schützen.
* **Alias-Konzept**: Für Personen, Organisationen, Verlage, Förderer und Publikationstypen existieren separate Alias-Tabellen (`elementId`, `alias`), um abweichende Schreibweisen bei Importen automatisch der passenden Stamm-Entität zuzuordnen.
* **Hierarchien**: Das `Institute`-Modell verwendet eine TypeORM-Closure-Table (`@Tree("closure-table")`), um mehrstufige Institutsbäume performant abzubilden.
* **Workflows & Validierungen**: Komplexe Transformationsregeln und Bedingungen werden in `jsonb`-Spalten abgelegt.

---

### 1.2 Visuelle Übersicht (Entity-Relationship-Diagramm)

```mermaid
erDiagram
    PUBLICATION ||--o{ AUTHOR_PUBLICATION : "hat Autoren"
    AUTHOR ||--o{ AUTHOR_PUBLICATION : "ist zugeordnet"
    ROLE ||--o{ AUTHOR_PUBLICATION : "definiert Rolle"
    INSTITUTE ||--o{ AUTHOR_PUBLICATION : "Affiliation"

    PUBLICATION }o--o| PUBLICATION_TYPE : "gehört zu Typ"
    PUBLICATION }o--o| OA_CATEGORY : "hat OA-Status"
    PUBLICATION }o--o| GREATER_ENTITY : "erscheint in (Journal/Reihe)"
    PUBLICATION }o--o| PUBLISHER : "wird verlegt von"
    PUBLICATION }o--o| CONTRACT : "fällt unter Vertrag"
    PUBLICATION }o--o| LANGUAGE : "Sprache"
    PUBLICATION ||--o{ PUBLICATION_IDENTIFIER : "hat Identifikatoren"
    PUBLICATION ||--o{ PUBLICATION_SUPPLEMENT : "hat Anhänge"
    PUBLICATION ||--o{ PUBLICATION_DUPLICATE : "hat Duplikate"
    PUBLICATION ||--o{ PUBLICATION_CHANGE : "Audit-Historie"
    PUBLICATION }o--o{ FUNDER : "gefördert durch"
    PUBLICATION ||--o{ INVOICE : "zugehörige Rechnungen"

    CONTRACT ||--o{ CONTRACT_COMPONENT : "besteht aus Komponenten"
    CONTRACT ||--o{ CONTRACT_IDENTIFIER : "Vertrags-IDs"
    CONTRACT_COMPONENT ||--o{ INVOICE : "verknüpfte Rechnungen"

    INVOICE }o--o| COST_CENTER : "Kostenstelle"
    INVOICE ||--o{ COST_ITEM : "Rechnungsposten"
    COST_ITEM }o--o| COST_TYPE : "Kostenart"

    INSTITUTE ||--o{ INSTITUTE : "super/sub Institute (Closure)"
    AUTHOR }o--o{ INSTITUTE : "Hauptzuordnung"

    WORKFLOW_REPORT ||--o{ WORKFLOW_REPORT_ITEM : "Logeinträge"
    WORKFLOW_REPORT ||--o{ PUBLICATION_CHANGE : "Änderungen durch Lauf"
```

### 1.3 Historische Referenzdiagramme

<details>
<summary>Klicken zum Anzeigen der ursprünglichen Diagrammentwürfe</summary>

#### Entitäten und Beziehungen (Entwurf)
![image](https://github.com/ovgu-ubit/output/assets/67256737/65f2438e-5026-456b-a354-f179094244dc)

#### Datenbankschema und Attribute (Entwurf)
![image](https://github.com/ovgu-ubit/output/assets/67256737/52c9fac9-d411-4368-9b8a-928e79ec8314)

</details>

---

## 2. Entitäten-Schnellzugriff

| Domäne | Entität | Tabelle | Beschreibung | Verknüpfte API-Routen |
| :--- | :--- | :--- | :--- | :--- |
| **Publikationen** | [`Publication`](#publication) | `publication` | Zentrale Publikationsentität mit bibliografischen und OA-Daten | [`/publications`](API-Endpunkte.md#33-publikationen-publications) |
| | [`AuthorPublication`](#authorpublication) | `author_publication` | Zuordnung Autor <-> Publikation mit Institut, Rolle und Corresponding-Flag | [`/publications`](API-Endpunkte.md#33-publikationen-publications), [`/authors`](API-Endpunkte.md#34-autoren-authors) |
| | [`PublicationIdentifier`](#publicationidentifier) | `publication_identifier` | Externe Identifikatoren (WOS, Scopus, PubMed, URN etc.) | [`/publications`](API-Endpunkte.md#33-publikationen-publications) |
| | [`PublicationSupplement`](#publicationsupplement) | `publication_supplement` | Verknüpfte Online-Anhänge und Forschungsdaten-Links | [`/publications`](API-Endpunkte.md#33-publikationen-publications) |
| | [`PublicationDuplicate`](#publicationduplicate) | `publication_duplicate` | Verknüpfung potenzieller Duplikatepaare | [`/publications/duplicates`](API-Endpunkte.md#33-publikationen-publications) |
| | [`PublicationChange`](#publicationchange) | `publication_change` | Audit-Trail aller Feldänderungen (inkl. JSON-Patch) | [`/publications/changes`](API-Endpunkte.md#33-publikationen-publications) |
| **Personen & Organisationen** | [`Author`](#author) | `author` | Autorenstammdaten mit ORCID, GND und Institutsbezug | [`/authors`](API-Endpunkte.md#34-autoren-authors) |
| | [`AliasAuthorFirstName`](#aliasauthor) / [`AliasAuthorLastName`](#aliasauthor) | `alias_author_first_name` / `alias_author_last_name` | Schreibvarianten von Autorenvornamen und -nachnamen | [`/authors/combine`](API-Endpunkte.md#34-autoren-authors) |
| | [`Institute`](#institute) | `institute` (inkl. `institute_closure`) | Hierarchischer Institutsbaum mit Abkürzungen und OPUS-IDs | [`/institute`](API-Endpunkte.md#35-institute-institute) |
| | [`AliasInstitute`](#aliasinstitute) | `alias_institute` | Synonyme und frühere Bezeichnungen von Instituten | [`/institute/combine`](API-Endpunkte.md#35-institute-institute) |
| | [`Publisher`](#publisher) | `publisher` | Wissenschaftliche Verlage | [`/publisher`](API-Endpunkte.md#38-weitere-stammdaten--lookups) |
| | [`PublisherDOI`](#publisherdoi) | `publisher_doi` | Dem Verlag zugeordnete DOI-Präfixe | [`/publisher`](API-Endpunkte.md#38-weitere-stammdaten--lookups) |
| | [`AliasPublisher`](#aliaspublisher) | `alias_publisher` | Namensvarianten von Verlagen | [`/publisher/combine`](API-Endpunkte.md#38-weitere-stammdaten--lookups) |
| | [`Funder`](#funder) | `funder` | Förderer und Drittmittelgeber (ROR, Crossref-Funder-ID) | [`/funder`](API-Endpunkte.md#38-weitere-stammdaten--lookups) |
| | [`AliasFunder`](#aliasfunder) | `alias_funder` | Schreibvarianten von Förderorganisationen | [`/funder/combine`](API-Endpunkte.md#38-weitere-stammdaten--lookups) |
| **Bibliografie & Lookups** | [`GreaterEntity`](#greaterentity) | `greater_entity` | Übergeordnete Einheiten (Journals, Konferenzbände, Buchreihen) | [`/greater_entity`](API-Endpunkte.md#38-weitere-stammdaten--lookups) |
| | [`GEIdentifier`](#geidentifier) | `identifier` | ISSN, eISSN, ISBN übergeordneter Einheiten | [`/greater_entity`](API-Endpunkte.md#38-weitere-stammdaten--lookups) |
| | [`PublicationType`](#publicationtype) | `publication_type` | Publikationstypen (z. B. Journal-Artikel, Sammelband) | [`/pub_type`](API-Endpunkte.md#38-weitere-stammdaten--lookups) |
| | [`AliasPubType`](#aliaspubtype) | `alias_pub_type` | Zuordnungen externer Typbezeichnungen | [`/pub_type/combine`](API-Endpunkte.md#38-weitere-stammdaten--lookups) |
| | [`OA_Category`](#oa_category) | `oa_category` | Open-Access-Kategorien (Gold, Green, Hybrid, etc.) | [`/oa_cat`](API-Endpunkte.md#38-weitere-stammdaten--lookups) |
| | [`Language`](#language) | `language` | Sprachkürzel und -bezeichnungen | [`/language`](API-Endpunkte.md#38-weitere-stammdaten--lookups) |
| | [`Status`](#status) | `status` | Publikationsstatus im Freigabe- und Melde-Workflow | [`/status`](API-Endpunkte.md#38-weitere-stammdaten--lookups) |
| | [`Role`](#role) | `role` | Autorenschafts-Rollen (Autor, Editor, etc.) | [`/role`](API-Endpunkte.md#38-weitere-stammdaten--lookups) |
| **Verträge & Finanzen** | [`Contract`](#contract) | `contract` | Verlags- und Transformationsverträge | [`/contract`](API-Endpunkte.md#36-verträge--vertragskomponenten-contract) |
| | [`ContractComponent`](#contractcomponent) | `contract_component` | Vertragskomponenten mit Berechnungsmodell und Filterbedingungen | [`/contract/component`](API-Endpunkte.md#36-verträge--vertragskomponenten-contract) |
| | [`ContractIdentifier`](#contractidentifier) | `contract_identifier` | Identifikatoren von Verträgen | [`/contract`](API-Endpunkte.md#36-verträge--vertragskomponenten-contract) |
| | [`Invoice`](#invoice) | `invoice` | Rechnungen und Vor-Rechnungen zu Publikationen / Verträgen | [`/invoice`](API-Endpunkte.md#37-rechnungen-kostenarten--kostenstellen-invoice) |
| | [`CostItem`](#costitem) | `cost_item` | Einzelne Rechnungspositionen (Netto, Währung, MwSt.) | [`/invoice`](API-Endpunkte.md#37-rechnungen-kostenarten--kostenstellen-invoice) |
| | [`CostType`](#costtype) | `cost_type` | Kostenarten (APC, Farbgebühren, Transformationsgebühr etc.) | [`/invoice/cost_type`](API-Endpunkte.md#37-rechnungen-kostenarten--kostenstellen-invoice) |
| | [`CostCenter`](#costcenter) | `cost_center` | Kostenstellen der Einrichtung | [`/invoice/cost_center`](API-Endpunkte.md#37-rechnungen-kostenarten--kostenstellen-invoice) |
| **Workflows & System** | [`ImportWorkflow`](#importworkflow) | `workflow_import` | Versionierte JSONata-Importdefinitionen | [`/workflow/import`](API-Endpunkte.md#310-workflows-workflow) |
| | [`ExportWorkflow`](#exportworkflow) | `workflow_export` | Versionierte JSONata-Exportdefinitionen | [`/workflow/export`](API-Endpunkte.md#310-workflows-workflow) |
| | [`ValidationWorkflow`](#validationworkflow) | `workflow_validation` | Deklarative Datenvalidierungs- und Plausibilitätsregeln | [`/workflow/validation`](API-Endpunkte.md#310-workflows-workflow) |
| | [`WorkflowReport`](#workflowreport) | `workflow_report` | Protokolle über Workflow-Durchläufe | [`/workflow/workflow-report`](API-Endpunkte.md#310-workflows-workflow) |
| | [`WorkflowReportItem`](#workflowreportitem) | `workflow_report_item` | Detaillierte Meldungen eines Workflow-Durchlaufs | [`/workflow/workflow-report`](API-Endpunkte.md#310-workflows-workflow) |
| | [`Config`](#config) | `config` | Dynamische Konfigurationsparameter | [`/config`](API-Endpunkte.md#32-konfiguration--systemzustand-config) |

---

## 3. Detaillierte Beschreibung der Entitäten

<a id="publication"></a>
### 3.1 Publication (`publication`)
Die zentrale Entität für alle erfassten wissenschaftlichen Publikationen der Einrichtung.

#### Attribute
| Feldname | TypeScript-Typ | DB-Typ | Nullable | Default | Beschreibung |
| :--- | :--- | :--- | :---: | :--- | :--- |
| `id` | `number` | `integer` (PK) | Nein | Auto-Increment | Eindeutige interne Publikations-ID. |
| `title` | `string` | `varchar` | Ja | `null` | Titel der Publikation. |
| `authors` | `string` | `varchar` | Ja | `null` | Autorenangabe als formatierter Textstring (z. B. aus Import). |
| `doi` | `string` | `varchar` | Ja | `null` | Digital Object Identifier (ohne `https://doi.org/`). |
| `pub_date` | `Date` | `timestamptz` | Ja | `null` | Offizielles Publikationsdatum. Dient der Zuordnung zum Berichtsjahr. |
| `pub_date_submitted`| `Date` | `timestamptz` | Ja | `null` | Einreichungsdatum beim Verlag. |
| `pub_date_accepted` | `Date` | `timestamptz` | Ja | `null` | Akzeptanzdatum (Peer-Review bestanden). |
| `pub_date_print` | `Date` | `timestamptz` | Ja | `null` | Erscheinungsdatum der gedruckten Fassung. |
| `link` | `string` | `varchar` | Ja | `null` | Web-Link oder Landingpage zur Publikation. |
| `dataSource` | `string` | `varchar` | Nein | - | Herkunft der Publikation (z. B. `manual`, `crossref`, `scopus`, `workflow`). |
| `second_pub` | `string` | `varchar` | Ja | `null` | Angaben zur Zweitveröffentlichung (z. B. Repositoriums-Link). |
| `add_info` | `string` | `varchar` | Ja | `''` | Freitextfeld für interne Anmerkungen. |
| `import_date` | `Date` | `timestamptz` | Nein | `now()` | Erstimport- bzw. Erstellungsdatum im System. |
| `edit_date` | `Date` | `timestamptz` | Nein | `now()` | Letztes Änderungsdatum des Datensatzes. |
| `delete_date` | `Date` | `timestamptz` | Ja | `null` | Soft-Delete-Zeitstempel. |
| `locked` | `boolean` | `boolean` | Nein | `false` | Globale Bearbeitungssperre. |
| `locked_author` | `boolean` | `boolean` | Nein | `false` | Sperre für personelle Zuordnungen (Autoren/Institute). |
| `locked_biblio` | `boolean` | `boolean` | Nein | `false` | Sperre für bibliografische Metadaten (Titel, Datum, DOI, etc.). |
| `locked_finance` | `boolean` | `boolean` | Nein | `false` | Sperre für finanzielle Zuordnungen (Rechnungen, Verträge). |
| `locked_oa` | `boolean` | `boolean` | Nein | `false` | Sperre für Open-Access-Status und -Kategorie. |
| `locked_at` | `Date` | `timestamptz` | Ja | `null` | Zeitpunkt, zu dem der Datensatz gesperrt wurde. |
| `status` | `number` | `integer` | Nein | `0` | Statuscode des Bearbeitungs- und Freigabeworkflows. |
| `is_oa` | `boolean` | `boolean` | Ja | `null` | Gibt an, ob die Publikation Open Access ist (aus Unpaywall). |
| `oa_status` | `string` | `varchar` | Ja | `null` | Detaillierter OA-Status aus externer Anreicherung (z. B. `gold`, `green`, `hybrid`). |
| `is_journal_oa` | `boolean` | `boolean` | Ja | `null` | Gibt an, ob das übergeordnete Journal ein reines OA-Journal ist. |
| `best_oa_host` | `string` | `varchar` | Ja | `null` | Hosting-Typ der besten OA-Version (z. B. `publisher`, `repository`). |
| `best_oa_license` | `string` | `varchar` | Ja | `null` | Lizenz der besten verfügbaren OA-Version (z. B. `cc-by`). |
| `abstract` | `string` | `text` | Ja | `null` | Zusammenfassung / Abstract der Publikation. |
| `volume` | `string` | `varchar` | Ja | `null` | Band / Jahrgang (Volume). |
| `issue` | `string` | `varchar` | Ja | `null` | Heftnummer (Issue). |
| `first_page` | `string` | `varchar` | Ja | `null` | Erste Seite. |
| `last_page` | `string` | `varchar` | Ja | `null` | Letzte Seite. |
| `publisher_location`| `string` | `varchar` | Ja | `null` | Verlagsort (bei Büchern / Konferenzbänden). |
| `edition` | `string` | `varchar` | Ja | `null` | Auflage / Edition. |
| `article_number` | `string` | `varchar` | Ja | `null` | Artikelnummer (bei rein elektronischen Zeitschriften). |
| `page_count` | `number` | `integer` | Ja | `null` | Berechnete oder importierte Gesamtseitenzahl. |
| `peer_reviewed` | `boolean` | `boolean` | Ja | `null` | Gibt an, ob die Publikation ein Peer-Review-Verfahren durchlaufen hat. |
| `cost_approach` | `number` | `float` | Ja | `null` | Kostenvoranschlag / geschätzte Publikationskosten. |
| `cost_approach_currency` | `string` | `varchar` | Nein | `'EUR'` | Währung des Kostenvoranschlags. |
| `not_budget_relevant` | `boolean` | `boolean` | Ja | `null` | Kennzeichnung, dass die Kosten nicht aus dem Publikationsfonds finanziert werden. |
| `grant_number` | `string` | `varchar` | Ja | `null` | Förderkennzeichen / Projektnummer. |
| `contract_year` | `number` | `integer` | Ja | `null` | Zugeordnetes Abrechnungsjahr für Verlagsverträge. |

#### Relationen
* **`authorPublications`** (`OneToMany` -> `AuthorPublication`): Verknüpfte Autorenzuordnungen mit Institutsangabe und Rolle. Kaskadierend (`cascade: true`).
* **`pub_type`** (`ManyToOne` -> `PublicationType`): Art der Publikation (z. B. Zeitschriftenaufsatz, Buch).
* **`oa_category`** (`ManyToOne` -> `OA_Category`): Systemweite Open-Access-Kategorie.
* **`greater_entity`** (`ManyToOne` -> `GreaterEntity`): Übergeordnetes Werk (Zeitschrift, Sammelband, Reihe).
* **`publisher`** (`ManyToOne` -> `Publisher`): Veröffentlichender Verlag.
* **`contract`** (`ManyToOne` -> `Contract`): Zuordnung zu einem Verlagsvertrag (z. B. DEAL).
* **`funders`** (`ManyToMany` -> `Funder` via Join-Table): Drittmittelgeber und Förderorganisationen.
* **`invoices`** (`OneToMany` -> `Invoice`): Zugeordnete Rechnungen. Kaskadierend (`cascade: true`).
* **`language`** (`ManyToOne` -> `Language`): Sprache der Publikation.
* **`identifiers`** (`OneToMany` -> `PublicationIdentifier`): Zusätzliche IDs. Kaskadierend (`cascade: true`).
* **`supplements`** (`OneToMany` -> `PublicationSupplement`): Forschungsdaten und Anhänge. Kaskadierend (`cascade: true`).
* **`duplicates`** (`OneToMany` -> `PublicationDuplicate`): Erkannte Duplikate. Kaskadierend (`cascade: true`).
* **`changes`** (`OneToMany` -> `PublicationChange`): Historie der Änderungen.

---

<a id="authorpublication"></a>
### 3.2 AuthorPublication (`author_publication`)
Löst die m:n-Beziehung zwischen Autoren und Publikationen auf und speichert rollenspezifische Zusatzinformationen.

#### Attribute & Relationen
| Feldname | Typ | Nullable | Beschreibung |
| :--- | :--- | :---: | :--- |
| `id` | `number` (PK) | Nein | Eindeutige ID der Autorenzuordnung. |
| `authorId` | `number` (FK) | Nein | Fremdschlüssel auf die Entität `Author`. |
| `author` | `ManyToOne` -> `Author` | Nein | Der verknüpfte Autor. |
| `publicationId` | `number` (FK) | Nein | Fremdschlüssel auf die Entität `Publication`. |
| `publication` | `ManyToOne` -> `Publication` | Nein | Die verknüpfte Publikation. |
| `role` | `ManyToOne` -> `Role` | Ja | Autorenschafts-Rolle (z. B. Erstautor, Co-Autor, Editor). |
| `affiliation` | `string` | Ja | Im Dokument angegebene Affiliationsbezeichnung als Text. |
| `institute` | `ManyToOne` -> `Institute` | Ja | Zugeordnetes Institut der eigenen Einrichtung. |
| `corresponding` | `boolean` | Ja | Gibt an, ob dieser Autor als Corresponding Author fungiert (wichtig für Kostenübernahme). |

---

<a id="publicationidentifier"></a>
### 3.3 PublicationIdentifier (`publication_identifier`)
Zusätzliche persistente Identifikatoren einer Publikation neben der DOI.

| Feldname | Typ | Nullable | Beschreibung |
| :--- | :--- | :---: | :--- |
| `id` | `number` (PK) | Nein | Eindeutige ID. |
| `type` | `string` | Nein | Typ des Identifikators (z. B. `wos_id`, `scopus_id`, `pmid`, `pmcid`, `arxiv`, `urn`, `handle`). |
| `value` | `string` | Nein | Wert des Identifikators. |
| `entity` | `ManyToOne` -> `Publication` | Ja | Zuverknüpfende Publikation. |

---

<a id="publicationsupplement"></a>
### 3.4 PublicationSupplement (`publication_supplement`)
Verknüpfte Weblinks zu Ergänzungsmaterialien, Repositorien oder Forschungsdaten.

| Feldname | Typ | Nullable | Beschreibung |
| :--- | :--- | :---: | :--- |
| `id` | `number` (PK) | Nein | Eindeutige ID. |
| `link` | `string` | Nein | Vollständige URL oder URI zum Ergänzungsmaterial. |
| `publication` | `ManyToOne` -> `Publication` | Ja | Die zugehörige Publikation. |

---

<a id="publicationduplicate"></a>
### 3.5 PublicationDuplicate (`publication_duplicate`)
Verwaltet Paarbeziehungen zwischen Publikationen, die als potenzielle oder bestätigte Duplikate erkannt wurden.

| Feldname | Typ | Nullable | Beschreibung |
| :--- | :--- | :---: | :--- |
| `id` | `number` (PK) | Nein | Eindeutige ID. |
| `id_first` | `number` (FK) | Ja | ID der ersten Publikation (Master). |
| `first` | `ManyToOne` -> `Publication` | Ja | Referenzierte Master-Publikation. |
| `id_second` | `number` | Nein | ID der zweiten Publikation (Duplikat). |
| `description` | `string` | Ja | Beschreibung der Ähnlichkeit oder Bemerkung zum Prüfstatus. |
| `delete_date` | `Date` (`timestamptz`) | Ja | Soft-Delete-Zeitstempel (z. B. nach Auflösung oder Bestätigung als Nicht-Duplikat). |

---

<a id="publicationchange"></a>
### 3.6 PublicationChange (`publication_change`)
Detailliertes Audit-Log aller manuellen oder workflowbasierten Feldänderungen an einer Publikation.

| Feldname | Typ | Nullable | Beschreibung |
| :--- | :--- | :---: | :--- |
| `id` | `number` (PK) | Nein | Eindeutige ID des Änderungseintrags. |
| `publication` | `ManyToOne` -> `Publication` | Ja | Geänderte Publikation. |
| `publicationId` | `number` | Ja | ID der Publikation. |
| `workflowReport` | `ManyToOne` -> `WorkflowReport` | Ja | Referenz zum Workflow-Bericht, falls die Änderung automatisiert erfolgte (`ON DELETE SET NULL`). |
| `workflowReportId` | `number` | Ja | ID des ausführenden Workflow-Berichts. |
| `timestamp` | `Date` (`timestamptz`) | Ja | Zeitpunkt der Änderung. |
| `by_user` | `string` | Ja | Benutzername des Ausführenden (oder Systemdienstes). |
| `patch_data` | `jsonb` | Nein | JSON-Patch / Diff der geänderten Felder (vorheriger und neuer Wert). |
| `dry_change` | `boolean` | Nein | Gibt an, ob es sich um eine simulierte Änderung im Dry-Run handelte (Standard: `false`). |

---

<a id="author"></a>
### 3.7 Author (`author`)
Repräsentiert Autoren und Forschende.

#### Attribute & Relationen
| Feldname | Typ | Nullable | Beschreibung |
| :--- | :--- | :---: | :--- |
| `id` | `number` (PK) | Nein | Eindeutige ID. |
| `first_name` | `string` | Nein | Vorname des Autors. |
| `last_name` | `string` | Nein | Nachname des Autors. |
| `title` | `string` | Ja | Akademischer Titel (z. B. `Prof. Dr.`). |
| `orcid` | `string` | Ja | ORCID iD im Format `0000-0000-0000-0000`. |
| `gnd_id` | `string` | Ja | GND-Nummer der Gemeinsamen Normdatei. |
| `internal_remark` | `string` | Ja | Interne Notizen zur Person. |
| `locked_at` | `Date` (`timestamptz`) | Ja | Bearbeitungssperre. |
| `institutes` | `ManyToMany` -> `Institute` | Ja | Zugeordnete Stamm-Institute der Person. |
| `authorPublications` | `OneToMany` -> `AuthorPublication` | Ja | Alle Publikationsverknüpfungen dieser Person. |
| `aliases_first_name` | `OneToMany` -> `AliasAuthorFirstName` | Ja | Alternative Vornamensschreibweisen. |
| `aliases_last_name` | `OneToMany` -> `AliasAuthorLastName` | Ja | Alternative Nachnamensschreibweisen. |

---

<a id="aliasauthor"></a>
### 3.8 AliasAuthorFirstName & AliasAuthorLastName
Erlauben das Matching unvollständiger oder alternativer Namensangaben (z. B. Initialen oder frühere Nachnamen) auf den Stamm-Autor.
* **`AliasAuthorFirstName`** (`alias_author_first_name`): Primärschlüssel `(elementId, alias)`.
* **`AliasAuthorLastName`** (`alias_author_last_name`): Primärschlüssel `(elementId, alias)`.

---

<a id="institute"></a>
### 3.9 Institute (`institute`)
Strukturiert die Einrichtung hierarchisch (z. B. Universität -> Fakultät -> Institut -> Lehrstuhl) über eine TypeORM-Closure-Table.

#### Attribute & Relationen
| Feldname | Typ | Nullable | Beschreibung |
| :--- | :--- | :---: | :--- |
| `id` | `number` (PK) | Nein | Eindeutige Instituts-ID. |
| `label` | `string` | Nein | Vollständiger Name des Instituts / der Organisationseinheit. |
| `short_label` | `string` | Ja | Kurzbezeichnung oder Akronym (z. B. `FIN`, `FEIT`, `IAUT`). |
| `opus_id` | `string` | Ja | Instituts-Kennung in einem Repositorium wie OPUS. |
| `locked_at` | `Date` (`timestamptz`) | Ja | Bearbeitungssperre. |
| `super_institute` | `TreeParent` -> `Institute` | Ja | Übergeordnete Einrichtung (z. B. Fakultät für ein Institut). |
| `sub_institutes` | `TreeChildren` -> `Institute[]` | Ja | Untergeordnete Einrichtungen. |
| `authors` | `ManyToMany` -> `Author` | Ja | Zugeordnete Forschende. |
| `authorPublications`| `OneToMany` -> `AuthorPublication` | Ja | Publikationen mit Affiliation zu diesem Institut. |
| `aliases` | `OneToMany` -> `AliasInstitute` | Ja | Namensvarianten und historische Bezeichnungen. |

---

<a id="aliasinstitute"></a>
### 3.10 AliasInstitute (`alias_institute`)
Speichert alternative Institutsbezeichnungen für das automatische Affiliations-Matching.
* Primärschlüssel: zusammengesetzt aus `elementId` (`Institute`) und `alias` (`string`).

---

<a id="publisher"></a>
### 3.11 Publisher (`publisher`)
Verlage wissenschaftlicher Publikationen.

#### Attribute & Relationen
| Feldname | Typ | Nullable | Beschreibung |
| :--- | :--- | :---: | :--- |
| `id` | `number` (PK) | Nein | Eindeutige Verlags-ID. |
| `label` | `string` | Nein | Name des Verlags (z. B. `Springer Nature`, `Elsevier`, `Wiley`). |
| `locked_at` | `Date` (`timestamptz`) | Ja | Bearbeitungssperre. |
| `doi_prefixes` | `OneToMany` -> `PublisherDOI` | Ja | DOI-Präfixe des Verlags zur automatischen Verlagserkennung. |
| `publications` | `OneToMany` -> `Publication` | Ja | Publikationen, die bei diesem Verlag erschienen sind. |
| `aliases` | `OneToMany` -> `AliasPublisher` | Ja | Alternative Verlagsschreibweisen. |

---

<a id="publisherdoi"></a>
### 3.12 PublisherDOI (`publisher_doi`)
Ordnet DOI-Präfixe (z. B. `10.1016` oder `10.1007`) Verlagen zu, sodass importierte Publikationen anhand der DOI automatisch dem korrekten Verlag zugeordnet werden können.
* Primärschlüssel: `(publisherId, doi_prefix)`.

---

<a id="aliaspublisher"></a>
### 3.13 AliasPublisher (`alias_publisher`)
Alternative Namensschreibweisen für Verlage.
* Primärschlüssel: `(elementId, alias)`.

---

<a id="funder"></a>
### 3.14 Funder (`funder`)
Förderorganisationen, Stiftungen und Förderprogramme.

#### Attribute & Relationen
| Feldname | Typ | Nullable | Beschreibung |
| :--- | :--- | :---: | :--- |
| `id` | `number` (PK) | Nein | Eindeutige Förderer-ID. |
| `label` | `string` | Nein | Name der Förderorganisation (z. B. `DFG`, `EU Horizon Europe`). |
| `doi` | `string` | Ja | Crossref Funder DOI (z. B. `10.13039/501100001659`). |
| `ror_id` | `string` | Ja | ROR-Identifikator der Organisation. |
| `third_party` | `boolean` | Ja | Kennzeichnung als Drittmittelgeber. |
| `locked_at` | `Date` (`timestamptz`) | Ja | Bearbeitungssperre. |
| `publications` | `ManyToMany` -> `Publication` | Ja | Geförderte Publikationen. |
| `aliases` | `OneToMany` -> `AliasFunder` | Ja | Namensvarianten und Akronyme des Förderers. |

---

<a id="aliasfunder"></a>
### 3.15 AliasFunder (`alias_funder`)
Alternative Förderer-Bezeichnungen.
* Primärschlüssel: `(elementId, alias)`.

---

<a id="greaterentity"></a>
### 3.16 GreaterEntity (`greater_entity`)
Übergeordnete Medien, in denen Publikationen erscheinen: wissenschaftliche Zeitschriften (Journals), Sammelbände, Proceedings oder Buchreihen.

#### Attribute & Relationen
| Feldname | Typ | Nullable | Beschreibung |
| :--- | :--- | :---: | :--- |
| `id` | `number` (PK) | Nein | Eindeutige ID. |
| `label` | `string` | Nein | Name des übergeordneten Werks (z. B. Journaltitel). |
| `rating` | `string` | Ja | Bibliometrisches Rating / Einstufung (z. B. VHB-Jourqual, ERA). |
| `doaj_since` | `Date` (`timestamptz`) | Ja | Datum der Aufnahme in das Directory of Open Access Journals (DOAJ). |
| `doaj_until` | `Date` (`timestamptz`) | Ja | Datum des Ausscheidens aus dem DOAJ. |
| `locked_at` | `Date` (`timestamptz`) | Ja | Bearbeitungssperre. |
| `identifiers` | `OneToMany` -> `GEIdentifier` | Ja | ISSNs, eISSNs, ISBNs des Mediums. |
| `publications` | `OneToMany` -> `Publication` | Ja | Enthaltene Publikationen / Artikel. |

---

<a id="geidentifier"></a>
### 3.17 GEIdentifier (`identifier`)
Identifikatoren übergeordneter Werke.
| Feldname | Typ | Nullable | Beschreibung |
| :--- | :--- | :---: | :--- |
| `id` | `number` (PK) | Nein | Eindeutige ID. |
| `type` | `string` | Nein | Art des Identifikators (`issn`, `eissn`, `isbn`). |
| `value` | `string` | Nein | Wert des Identifikators (z. B. `1234-567X`). |
| `entity` | `ManyToOne` -> `GreaterEntity` | Ja | Verknüpftes Journal bzw. übergeordnetes Werk. |

---

<a id="publicationtype"></a>
### 3.18 PublicationType (`publication_type`)
Klassifikation der Publikationsform.

#### Attribute & Relationen
| Feldname | Typ | Nullable | Beschreibung |
| :--- | :--- | :---: | :--- |
| `id` | `number` (PK) | Nein | Eindeutige ID. |
| `label` | `string` | Nein | Bezeichnung (z. B. `Journal Article`, `Book`, `Book Chapter`, `Conference Paper`). |
| `review` | `boolean` | Ja | Standard-Peer-Review-Einstufung für diesen Typ. |
| `locked_at` | `Date` (`timestamptz`) | Ja | Bearbeitungssperre. |
| `publications` | `OneToMany` -> `Publication` | Ja | Zugeordnete Publikationen. |
| `aliases` | `OneToMany` -> `AliasPubType` | Ja | Externe Typbezeichnungen für Importe. |

---

<a id="aliaspubtype"></a>
### 3.19 AliasPubType (`alias_pub_type`)
Zuordnungsregeln für externe Publikationstyp-Namen (z. B. `journal-article` -> `Journal Article`).
* Primärschlüssel: `(elementId, alias)`.

---

<a id="oa_category"></a>
### 3.20 OA_Category (`oa_category`)
Kategorisierung des Open-Access-Status.

| Feldname | Typ | Nullable | Beschreibung |
| :--- | :--- | :---: | :--- |
| `id` | `number` (PK) | Nein | Eindeutige ID. |
| `label` | `string` | Nein | Name der Kategorie (`Gold`, `Green`, `Hybrid`, `Diamond`, `Bronze`, `Closed`). |
| `is_oa` | `boolean` | Ja | Definiert, ob diese Kategorie als Open Access gewertet wird. |
| `locked_at` | `Date` (`timestamptz`) | Ja | Bearbeitungssperre. |
| `publications` | `OneToMany` -> `Publication` | Ja | Publikationen mit dieser Kategorie. |

---

<a id="language"></a>
### 3.21 Language (`language`)
Sprachkatalog.

| Feldname | Typ | Nullable | Beschreibung |
| :--- | :--- | :---: | :--- |
| `id` | `number` (PK) | Nein | Eindeutige ID. |
| `label` | `string` | Nein | Sprachbezeichnung oder ISO-Code (z. B. `de`, `en`, `fr`). |

---

<a id="status"></a>
### 3.22 Status (`status`)
Definiert die Phasen im Redaktions- und Prüfprozess einer Publikation.

| Feldname | Typ | Nullable | Beschreibung |
| :--- | :--- | :---: | :--- |
| `id` | `number` (PK) | Nein | Statuscode (numerischer Primärschlüssel). |
| `label` | `string` | Nein | Statusname (z. B. `Importiert`, `Geprüft`, `Freigegeben`, `Archiviert`). |
| `description` | `string` | Ja | Ausführliche Beschreibung des Status. |
| `locked_at` | `Date` (`timestamptz`) | Ja | Bearbeitungssperre. |

---

<a id="role"></a>
### 3.23 Role (`role`)
Rollen von beteiligten Personen an einer Veröffentlichung.

| Feldname | Typ | Nullable | Beschreibung |
| :--- | :--- | :---: | :--- |
| `id` | `number` (PK) | Nein | Eindeutige ID. |
| `label` | `string` | Nein | Rollenname (z. B. `Autor`, `Herausgeber`, `Übersetzer`, `Begutachter`). |
| `locked_at` | `Date` (`timestamptz`) | Ja | Bearbeitungssperre. |

---

<a id="contract"></a>
### 3.24 Contract (`contract`)
Verlags- und Transformationsverträge zur Regelung von Publikationsrechten und -kosten (z. B. DEAL Wiley, DEAL Springer, Elsevier Freedom Collection).

#### Attribute & Relationen
| Feldname | Typ | Nullable | Beschreibung |
| :--- | :--- | :---: | :--- |
| `id` | `number` (PK) | Nein | Eindeutige Vertrags-ID. |
| `label` | `string` | Nein | Name oder Titel des Vertrags. |
| `publisher` | `ManyToOne` -> `Publisher` | Nein | Vertragspartner / Verlag. |
| `start_date` | `Date` (`timestamptz`) | Ja | Vertragsbeginn. |
| `end_date` | `Date` (`timestamptz`) | Ja | Vertragsende. |
| `internal_number` | `string` | Ja | Interne Vertrags- oder Aktennummer. |
| `invoice_amount` | `number` | Ja | Gesamtvertragssumme / Finanzvolumen. |
| `invoice_information`| `string` | Ja | Abrechnungshinweise und Konditionen. |
| `sec_pub` | `string` | Ja | Regelungen zur Zweitveröffentlichung (Embargofrist, Version etc.). |
| `gold_option` | `string` | Ja | Bedingungen für reine Gold-OA-Zeitschriften im Vertrag. |
| `verification_method`| `string` | Ja | Berechtigungsprüfung (z. B. Affiliation, E-Mail-Domain, IP-Range). |
| `locked_at` | `Date` (`timestamptz`) | Ja | Bearbeitungssperre. |
| `publications` | `OneToMany` -> `Publication` | Ja | Alle Publikationen, die unter diesen Vertrag fallen. |
| `identifiers` | `OneToMany` -> `ContractIdentifier` | Ja | Externe Vertragsidentifikatoren. |
| `components` | `OneToMany` -> `ContractComponent` | Ja | Detaillierte Vertragskomponenten und Berechnungsmodelle. |

---

<a id="contractcomponent"></a>
### 3.25 ContractComponent (`contract_component`)
Definiert Abrechnungsmodule innerhalb eines Vertrags (z. B. Flatrate für hybride Zeitschriften, Rabattmodell für Gold-OA).

#### Attribute & Relationen
| Feldname | Typ | Nullable | Beschreibung |
| :--- | :--- | :---: | :--- |
| `id` | `number` (PK) | Nein | Eindeutige ID der Komponente. |
| `contract` | `ManyToOne` -> `Contract` | Nein | Übergeordneter Vertrag (`ON DELETE CASCADE`). |
| `label` | `string` | Ja | Bezeichnung der Komponente. |
| `contract_model` | `enum ContractModel` | Ja | Berechnungsmodell: `0 = DISCOUNT`, `1 = PUBLISH_AND_READ`, `2 = FLATRATE`. |
| `contract_model_version` | `number` | Ja | Version des Berechnungsmodells. |
| `contract_model_params` | `jsonb` | Ja | Modellspezifische Parameter (z. B. Rabattprozent, Service-Pauschale, Höchstgrenzen). |
| `linked_invoices` | `OneToMany` -> `Invoice` | Ja | Rechnungen, die über diese Komponente abgerechnet wurden. |
| `oa_categories` | `ManyToMany` -> `OA_Category` | Ja | Eingeschränkte OA-Kategorien für diese Komponente. |
| `pub_types` | `ManyToMany` -> `PublicationType` | Ja | Eingeschränkte Publikationstypen. |
| `greater_entities` | `ManyToMany` -> `GreaterEntity` | Ja | Explizite Zeitschriftenliste (White-/Blacklist). |
| `cost_types` | `ManyToMany` -> `CostType` | Ja | Erlaubte Kostenarten. |

---

<a id="contractidentifier"></a>
### 3.26 ContractIdentifier (`contract_identifier`)
Identifikatoren eines Vertrags (z. B. Konsortialvertrags-ID).
* Attribute: `id` (PK), `type` (Typ), `value` (Wert), `entity` (`ManyToOne` -> `Contract`).

---

<a id="invoice"></a>
### 3.27 Invoice (`invoice`)
Rechnungsdokumente zu Publikationen oder vertraglichen Vorauszahlungen.

#### Attribute & Relationen
| Feldname | Typ | Nullable | Beschreibung |
| :--- | :--- | :---: | :--- |
| `id` | `number` (PK) | Nein | Eindeutige Rechnungs-ID. |
| `invoice_kind` | `enum InvoiceKind` | Nein | Typ: `'invoice'` (Abschlussrechnung) oder `'pre_invoice'` (Vorab-Rechnung). |
| `number` | `string` | Ja | Rechnungsnummer des Verlags oder Buchhaltungsbelegnummer. |
| `date` | `Date` | Ja | Ausstellungsdatum der Rechnung. |
| `booking_date` | `Date` | Ja | Buchungsdatum in der Finanzbuchhaltung. |
| `booking_amount` | `number` (`float`) | Ja | Tatsächlich gebuchter Gesamtbetrag in EUR. |
| `publication` | `ManyToOne` -> `Publication` | Ja | Zuverknüpfende Publikation. |
| `contract_component` | `ManyToOne` -> `ContractComponent` | Ja | Verknüpfte Vertragskomponente. |
| `cost_center` | `ManyToOne` -> `CostCenter` | Ja | Belastete Kostenstelle. |
| `cost_items` | `OneToMany` -> `CostItem` | Ja | Einzelposten der Rechnung (kaskadierend). |

---

<a id="costitem"></a>
### 3.28 CostItem (`cost_item`)
Einzeilige Kostenpositionen einer Rechnung (z. B. APC, Page Charges, Open-Access-Option).

#### Attribute & Relationen
| Feldname | Typ | Nullable | Beschreibung |
| :--- | :--- | :---: | :--- |
| `id` | `number` (PK) | Nein | Eindeutige ID. |
| `label` | `string` | Ja | Bezeichnung der Kostenposition. |
| `invoice` | `ManyToOne` -> `Invoice` | Ja | Zugehörige Rechnung. |
| `cost_type` | `ManyToOne` -> `CostType` | Ja | Klassifizierte Kostenart. |
| `euro_value` | `number` (`float`) | Ja | Nettobetrag umgerechnet in EUR. |
| `orig_value` | `number` (`float`) | Ja | Rechnungsbetrag in Originalwährung. |
| `orig_currency` | `string` | Ja | Währungscode (z. B. `USD`, `GBP`, `CHF`). |
| `normal_price` | `number` (`float`) | Ja | Regulärer Listenpreis vor Abzug von Rabatten. |
| `vat` | `number` (`float`) | Ja | Mehrwertsteuer-Betrag. |

---

<a id="costtype"></a>
### 3.29 CostType (`cost_type`)
Katalog der abrechenbaren Kostenarten (z. B. APC = Article Processing Charge, BPC = Book Processing Charge, Farbgebühr, Open-Access-Gebühr).
* Attribute: `id` (PK), `label` (Name der Kostenart), `locked_at` (Sperrzeitstempel).

---

<a id="costcenter"></a>
### 3.30 CostCenter (`cost_center`)
Interne Kostenstellen der Hochschule oder Forschungseinrichtung.
* Attribute: `id` (PK), `number` (Kostenstellennummer), `label` (Bezeichnung der Kostenstelle), `locked_at` (Sperrzeitstempel).
* Relationen: `invoices` (`ManyToOne` -> `Invoice`).

---

<a id="importworkflow"></a>
### 3.31 ImportWorkflow (`workflow_import`)
Deklarative Definition für Datenimporte aus REST-APIs, OAI-PMH-Schnittstellen oder Dateiuploads via JSONata.

#### Attribute & Relationen
| Feldname | Typ | Nullable | Beschreibung |
| :--- | :--- | :---: | :--- |
| `id` | `number` (PK) | Nein | Eindeutige technische ID. |
| `workflow_id` | `string` | Nein | Fachliche ID des Workflows (z. B. `crossref-default`). |
| `version` | `number` (`integer`) | Nein | Versionsnummer. Zusammen mit `workflow_id` eindeutig (`UNIQUE`). |
| `label` | `string` | Nein | Anzeigename des Workflows. |
| `description` | `string` | Ja | Beschreibung der Zielsetzung und Schnittstelle. |
| `strategy_type` | `enum ImportStrategy` | Ja | Paging- und Abfragestrategie (z. B. `URL_QUERY_OFFSET`, `CURSOR`, `FILE`). |
| `strategy` | `jsonb` | Ja | Konfiguration der Strategie (URLs, Headers, Paging-Parameter, Ratenbegrenzung). |
| `mapping` | `string` (`text`) | Ja | JSONata-Transformationsausdruck auf das Output-Zielschema. |
| `update_config` | `jsonb` (`UpdateMapping`) | Ja | Strategien zur Aktualisierung bestehender Felder (z. B. überschreiben, nur ergänzen, ignorieren). |
| `created_at` | `Date` (`timestamptz`) | Nein | Erstellungsdatum. |
| `modified_at` | `Date` (`timestamptz`) | Nein | Letzte Änderung. |
| `published_at` | `Date` (`timestamptz`) | Ja | Zeitpunkt der Produktivsetzung. |
| `deleted_at` | `Date` (`timestamptz`) | Ja | Archivierungs- / Soft-Delete-Datum. |
| `locked_at` | `Date` (`timestamptz`) | Ja | Bearbeitungssperre. |
| `reports` | `OneToMany` -> `WorkflowReport` | Ja | Ausführungsprotokolle dieses Workflows. |

---

<a id="exportworkflow"></a>
### 3.32 ExportWorkflow (`workflow_export`)
Deklarative Definition strukturierter Datenexporte (z. B. nach Excel, XML oder JSON).

#### Attribute & Relationen
| Feldname | Typ | Nullable | Beschreibung |
| :--- | :--- | :---: | :--- |
| `id` | `number` (PK) | Nein | Eindeutige ID. |
| `workflow_id` | `string` | Nein | Eindeutige fachliche Kennung. |
| `version` | `number` (`integer`) | Nein | Versionsnummer (`UNIQUE` mit `workflow_id`). |
| `label` | `string` | Nein | Anzeigename des Exports. |
| `description` | `string` | Ja | Erläuterung des Exportformats und -zwecks. |
| `strategy_type` | `enum ExportStrategy` | Ja | Ausgabestrategie (z. B. `HTTP_RESPONSE`, `FILE`). |
| `strategy` | `jsonb` | Ja | Exportparameter (Dateiformat `json`, `csv`, `xlsx`, `xml`, Disposition). |
| `mapping` | `string` (`text`) | Ja | JSONata-Ausdruck zur Transformation der Publikationsdaten in das Zielformat. |
| `created_at` | `Date` (`timestamptz`) | Nein | Erstellungszeitpunkt. |
| `modified_at` | `Date` (`timestamptz`) | Nein | Änderungszeitpunkt. |
| `published_at` | `Date` (`timestamptz`) | Ja | Zeitpunkt der Veröffentlichung. |
| `deleted_at` | `Date` (`timestamptz`) | Ja | Soft-Delete-Zeitstempel. |
| `locked_at` | `Date` (`timestamptz`) | Ja | Bearbeitungssperre. |
| `reports` | `OneToMany` -> `WorkflowReport` | Ja | Ausführungsberichte. |

---

<a id="validationworkflow"></a>
### 3.33 ValidationWorkflow (`workflow_validation`)
Definiert Validierungs- und Plausibilitätsregeln zur automatisierten Prüfung des Datenbestands.

#### Attribute & Relationen
| Feldname | Typ | Nullable | Beschreibung |
| :--- | :--- | :---: | :--- |
| `id` | `number` (PK) | Nein | Eindeutige ID. |
| `workflow_id` | `string` | Nein | Fachliche Kennung. |
| `version` | `number` (`integer`) | Nein | Versionsnummer (`UNIQUE` mit `workflow_id`). |
| `label` | `string` | Nein | Name der Validierung (z. B. `Prüfung Gold-OA Lizenzen`). |
| `target` | `ValidationTarget` | Ja | Zielobjekt der Prüfung (Standard: `publication`). |
| `target_filter` | `jsonb` (`SearchFilter`) | Ja | Filterkriterien zur Einschränkung des zu prüfenden Bestands (z. B. Berichtsjahr). |
| `rules` | `jsonb` (`ValidationRule[]`)| Nein | Array von Validierungsregeln (z. B. `required`, `compare`, `regex`, `conditional`). |
| `mapping` | `string` | Ja | Optionaler JSONata-Transformationsausdruck vor Regelauswertung. |
| `created_at` | `Date` (`timestamptz`) | Nein | Erstellungsdatum. |
| `modified_at` | `Date` (`timestamptz`) | Nein | Änderungsdatum. |
| `published_at` | `Date` (`timestamptz`) | Ja | Freigabedatum. |
| `deleted_at` | `Date` (`timestamptz`) | Ja | Löschdatum. |
| `locked_at` | `Date` (`timestamptz`) | Ja | Bearbeitungssperre. |
| `reports` | `OneToMany` -> `WorkflowReport` | Ja | Protokolle der Validierungsläufe. |

---

<a id="workflowreport"></a>
### 3.34 WorkflowReport (`workflow_report`)
Dokumentiert die Ausführung eines Import-, Export- oder Validierungs-Workflows.

#### Attribute & Relationen
| Feldname | Typ | Nullable | Beschreibung |
| :--- | :--- | :---: | :--- |
| `id` | `number` (PK) | Nein | Eindeutige ID des Laufs. |
| `workflow_type` | `enum WorkflowType` | Nein | Art des Workflows (`import`, `export`, `validation`). |
| `importWorkflow` | `ManyToOne` -> `ImportWorkflow` | Ja | Verknüpfter Import-Workflow. |
| `exportWorkflow` | `ManyToOne` -> `ExportWorkflow` | Ja | Verknüpfter Export-Workflow. |
| `validationWorkflow`| `ManyToOne` -> `ValidationWorkflow` | Ja | Verknüpfter Validierungs-Workflow. |
| `params` | `jsonb` | Nein | Übergabeparameter des Laufs (z. B. Berichtsjahr, IDs, Filter). |
| `by_user` | `string` | Ja | Benutzername des Auslösenden. |
| `status` | `string` | Ja | Ausführungsstatus (`running`, `finished`, `failed`, `cancelled`). |
| `progress` | `number` (`double`) | Nein | Fortschritt in Prozent (0 bis 100). |
| `started_at` | `Date` (`timestamptz`) | Nein | Startzeitpunkt. |
| `updated_at` | `Date` (`timestamptz`) | Nein | Letzter Aktualisierungszeitpunkt (Heartbeat). |
| `finished_at` | `Date` (`timestamptz`) | Ja | Beendigungszeitpunkt. |
| `summary` | `jsonb` | Ja | Statistische Zusammenfassung (z. B. Anzahl verarbeiteter, erstellter, geänderter Datensätze). |
| `dry_run` | `boolean` | Nein | Kennzeichnung, ob der Lauf ein Probelauf ohne DB-Schreibzugriffe war. |
| `items` | `OneToMany` -> `WorkflowReportItem` | Ja | Einzelne Logmeldungen des Laufs. |
| `publication_changes`| `OneToMany` -> `PublicationChange` | Ja | Alle durch diesen Lauf vorgenommenen Datenfeldänderungen. |

---

<a id="workflowreportitem"></a>
### 3.35 WorkflowReportItem (`workflow_report_item`)
Einzelne Protokollzeile innerhalb eines Workflow-Berichts.

| Feldname | Typ | Nullable | Beschreibung |
| :--- | :--- | :---: | :--- |
| `id` | `number` (PK) | Nein | Eindeutige ID. |
| `workflowReport` | `ManyToOne` -> `WorkflowReport` | Nein | Zugehöriger Gesamtbericht (`ON DELETE CASCADE`). |
| `timestamp` | `Date` (`timestamptz`) | Nein | Zeitstempel der Meldung. |
| `level` | `enum WorkflowReportItemLevel` | Nein | Meldegrad (`INFO`, `WARNING`, `ERROR`). |
| `code` | `string` | Ja | Fehler- oder Ereigniscode. |
| `message` | `string` | Ja | Detailnachricht oder Validierungsfehlermeldung. |

---

<a id="config"></a>
### 3.36 Config (`config`)
Speichert dynamische, über die API oder Admin-Oberfläche konfigurierbare Systemeinstellungen in der Datenbank.

| Feldname | Typ | Nullable | Beschreibung |
| :--- | :--- | :---: | :--- |
| `id` | `number` (PK) | Nein | Eindeutige ID. |
| `key` | `string` | Nein | Eindeutiger Konfigurationsschlüssel (`UNIQUE`, z. B. `reporting_year`, `search_tags`, `import_services`). |
| `value` | `any` (`simple-json`) | Ja | JSON-serialisierter Konfigurationswert. |
| `description` | `string` | Ja | Erläuterung der Bedeutung und des Einsatzzwecks des Parameters. |
| `scope` | `ConfigScope` | Nein | Sichtbarkeits- und Berechtigungsbereich (`'public'`, `'user'`, `'admin'`). Standard: `'admin'`. |
