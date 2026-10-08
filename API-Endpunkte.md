# API-Endpunkte der Output-Anwendung

Diese Seite dokumentiert alle REST-API-Endpunkte des Backends (`output-api`) der Output-Anwendung in strukturierter Form.

---

## 1. Allgemeines & Architektur

### 1.1 Basis-URL und Swagger UI
* **Basis-Präfix**: Alle Routen werden standardmäßig unter dem in der Konfiguration festgelegten Präfix betrieben (Standard: `/api`, steuerbar über Umgebungsvariable `APP_BASE_PATH`).
* **Interaktive OpenAPI / Swagger-Dokumentation**:
  Unter `http(s)://<host>:<port>/swagger` steht die von NestJS automatisch generierte Swagger-UI zur Verfügung, über die Endpunkte auch interaktiv getestet werden können. Diese wird i.d.R. auch über das Frontend eingebunden, so dass die Swagger-UI auch unter `<frontend-url>/api/swagger` erreicht werden kann.

### 1.2 Authentifizierung & Autorisierung
Die meisten Endpunkte sind durch den `AccessGuard` geschützt. Der Guard validiert JWT-Token, die entweder als HTTP-Cookie (`auth-token`) oder über den `Authorization: Bearer <token>`-Header übertragen werden.

Folgende Rollen werden unterschieden:
* **`reader`**: Lesender Zugriff auf Entitäten und Basisberichte.
* **`publication_writer`**: Spezifische Schreibrechte für Publikationen und Duplikate.
* **`writer`**: Schreib- und Löschrechte für Stammdaten, Verträge, Rechnungen und Prüfungen.
* **`admin`**: Vollzugriff inkl. Systemkonfiguration, Import-/Export-Diensten, Workflows und Berichtsdateiverwaltung.

### 1.3 Einheitliches CRUD-Muster (`AbstractCrudController`)
Viele Stammdaten-Controller erben von der Basisklasse `AbstractCrudController<TEntity, TService>`. Sie stellen standardmäßig ein konsistentes CRUD-Set zur Verfügung:

| Methode | Pfad | Beschreibung | Mindestrolle |
| :--- | :--- | :--- | :--- |
| `GET` | `/<ressource>` | Liste aller Entitäten abrufen | `reader` (bzw. authentifiziert) |
| `GET` | `/<ressource>/one?id=<id>` | Einzelne Entität anhand der ID abrufen | `reader` (bzw. authentifiziert) |
| `POST` | `/<ressource>` | Neue Entität erstellen (ID darf nicht im Body übergeben werden) | `writer` / `admin` |
| `PUT` | `/<ressource>` | Bestehende Entität aktualisieren | `writer` / `admin` |
| `DELETE` | `/<ressource>` | Ein oder mehrere Entitäten als JSON-Array löschen | `writer` / `admin` |

---

## 2. Modulübersicht

| Präfix | Controller | Domäne / Zweck | Entität(en) im [Datenmodell](Datenmodell) |
| :--- | :--- | :--- | :--- |
| `/auth` | `DemoAuthController` | Authentifizierung, Login, Logout und Demo-Modus | - |
| `/config` | `ConfigController` | Anwendungskonfiguration und Health-Check | [Config](Datenmodell#config) |
| `/publications` | `PublicationController` | Publikationsverwaltung, Historie, Duplikate, Filter & Index | [Publication](Datenmodell#publication), [AuthorPublication](Datenmodell#authorpublication), [PublicationDuplicate](Datenmodell#publicationduplicate), [PublicationChange](Datenmodell#publicationchange), [PublicationIdentifier](Datenmodell#publicationidentifier) |
| `/authors` | `AuthorController` | Autorenstammdaten, Jahresindex und Autoren-Zusammenführung | [Author](Datenmodell#author), [AliasAuthor](Datenmodell#aliasauthor) |
| `/institute` | `InstituteController` | Institutsverwaltung, Hierarchien und Zusammenführung | [Institute](Datenmodell#institute), [AliasInstitute](Datenmodell#aliasinstitute) |
| `/contract` | `ContractController` | Verlagsverträge, Vertragskomponenten und Index | [Contract](Datenmodell#contract), [ContractComponent](Datenmodell#contractcomponent), [ContractIdentifier](Datenmodell#contractidentifier) |
| `/invoice` | `InvoiceController` | Rechnungen, Kostenarten (`cost_type`) und Kostenstellen (`cost_center`) | [Invoice](Datenmodell#invoice), [CostItem](Datenmodell#costitem), [CostType](Datenmodell#costtype), [CostCenter](Datenmodell#costcenter) |
| `/funder` | `FunderController` | Förderorganisationen und Drittmittelgeber | [Funder](Datenmodell#funder), [AliasFunder](Datenmodell#aliasfunder) |
| `/greater_entity` | `GreaterEntityController` | Übergeordnete Einheiten (Zeitschriften, Sammelbände, Reihen) | [GreaterEntity](Datenmodell#greaterentity), [GEIdentifier](Datenmodell#geidentifier) |
| `/publisher` | `PublisherController` | Verlage | [Publisher](Datenmodell#publisher), [PublisherDOI](Datenmodell#publisherdoi), [AliasPublisher](Datenmodell#aliaspublisher) |
| `/oa_cat` | `OACategoryController` | Open-Access-Kategorien (Gold, Green, Hybrid, etc.) | [OA_Category](Datenmodell#oa_category) |
| `/pub_type` | `PublicationTypeController` | Publikationstypen (Artikel, Buch, Konferenzbeitrag, etc.) | [PublicationType](Datenmodell#publicationtype), [AliasPubType](Datenmodell#aliaspubtype) |
| `/language` | `LanguageController` | Sprachen-Lookup | [Language](Datenmodell#language) |
| `/status` | `StatusController` | Bearbeitungs- und Freigabestatus | [Status](Datenmodell#status) |
| `/role` | `RoleController` | Autorenrollen (Erstautor, Co-Autor, Corresponding) | [Role](Datenmodell#role) |
| `/statistics` | `StatisticController` | Statistische Auswertungen und Dashboard-Berechnungen | - *(aggregiert aus [Publication](Datenmodell#publication))* |
| `/workflow` | `WorkflowController` | JSONata-basierte Import-, Export- und Validierungs-Workflows | [ImportWorkflow](Datenmodell#importworkflow), [ExportWorkflow](Datenmodell#exportworkflow), [ValidationWorkflow](Datenmodell#validationworkflow), [WorkflowReport](Datenmodell#workflowreport) |
| `/import` | `ImportController` | Klassische Datei- (CSV/Excel) und API-Importe | [ImportWorkflow](Datenmodell#importworkflow) |
| `/enrich` | `EnrichController` | Datenanreicherungsdienste (z. B. Unpaywall) | - |
| `/export` | `ExportController` | Exportdienste (Master-Export, Excel) | [ExportWorkflow](Datenmodell#exportworkflow) |
| `/check` | `PlausibilityController` | Plausibilitätsprüfungen für Publikationsdaten | [ValidationWorkflow](Datenmodell#validationworkflow) |

---

## 3. Endpunkte im Detail

### 3.1 Authentifizierung (`/auth`)
Stellt Endpunkte für die Authentifizierung im Demo-Betrieb bzw. Token-Handling bereit.

| Methode | Pfad | Berechtigung | Request-Body / Parameter | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/auth/login` | Öffentlich | `{ username: string, password: string }` | Meldet einen Benutzer an und setzt Cookies `auth-token` (HttpOnly) sowie `auth-details`. |
| `GET` | `/auth/publickey` | Öffentlich | Keine | Liefert den öffentlichen RSA-Schlüssel zur Signaturvalidierung (nur im Demo-Modus). |
| `POST` | `/auth/logout` | Öffentlich | Keine | Beendet die Sitzung und invalidiert die gesetzten Authentifizierungs-Cookies. |
| `GET` | `/auth/logout` | Öffentlich | Keine | GET-Alternative zum Abmelden. |

---

### 3.2 Konfiguration & Systemzustand (`/config`)
Verwaltet dynamische Anwendungskonfigurationen und Systemstatusabfragen.

> **Zugehörige Entität im Datenmodell**: [Config](Datenmodell#config)

| Methode | Pfad | Berechtigung | Request-Body / Parameter | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/config` | Authentifiziert | Query: `key?: string` | Ruft für den Benutzer sichtbare Konfigurationsparameter ab. |
| `POST` | `/config` | `admin` | `{ key: string, value: any }` | Speichert oder ändert einen Konfigurationswert in der Datenbank. |
| `GET` | `/config/health` | Öffentlich | Keine | Führt einen Healthcheck durch (Datenbankverbindung, Integrität) und liefert `HealthState` zurück. |

---

### 3.3 Publikationen (`/publications`)
Zentrale Schnittstelle zur Verwaltung von Publikationen, Indexen, Duplikaterkennung und Filterung.

> **Zugehörige Entitäten im Datenmodell**: [Publication](Datenmodell#publication), [AuthorPublication](Datenmodell#authorpublication), [PublicationDuplicate](Datenmodell#publicationduplicate), [PublicationChange](Datenmodell#publicationchange), [PublicationIdentifier](Datenmodell#publicationidentifier), [PublicationSupplement](Datenmodell#publicationsupplement)

| Methode | Pfad | Berechtigung | Request-Body / Parameter | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/publications` | Authentifiziert | Query: `yop: number` (Pflicht) | Lädt alle vollständigen Publikationen für ein spezifisches Berichtsjahr (`yop`). |
| `GET` | `/publications/one` | Authentifiziert | Query: `id: number` (Pflicht) | Ruft eine einzelne Publikation mit allen verknüpften Relationen anhand ihrer ID ab. |
| `GET` | `/publications/publicationIndex` | Authentifiziert | Query: `yop: number`, `soft?: boolean` | Liefert schlanke Index-Einträge (`PublicationIndex[]`) für die Tabellenansicht. |
| `GET` | `/publications/changes` | `reader`, `publication_writer`, `writer`, `admin` | Query: `id: number` | Ruft das Änderungsprotokoll (Audit-Trail) für die angegebene Publikation ab. |
| `GET` | `/publications/reporting_year` | Öffentlich | Keine | Liefert eine Liste aller in der Datenbank vorhandenen Berichtsjahre zurück. |
| `POST` | `/publications` | `publication_writer`, `writer`, `admin` | Body: `Publication` (ohne ID) | Erstellt eine neue Publikation. |
| `PUT` | `/publications` | `publication_writer`, `writer`, `admin` | Body: `Publication` oder `Publication[]` | Aktualisiert eine oder mehrere Publikationen. |
| `DELETE` | `/publications` | `publication_writer`, `writer`, `admin` | Body: `{ publications: Publication[], soft?: boolean }` | Löscht die angegebenen Publikationen (optional als Soft-Delete). |
| `POST` | `/publications/combine` | `publication_writer`, `writer`, `admin` | Body: `{ id1: number, ids: number[], ignoreLocks?: boolean }` | Führt mehrere Publikationen zusammen: `id1` ist die Zielpublikation, `ids` die zu übernehmenden Quellen. |
| `GET` | `/publications/filter` | Öffentlich | Keine | Liefert die verfügbaren Filterdefinitionen und Feldpfade. |
| `POST` | `/publications/filter` | Authentifiziert | Body: `{ filter: SearchFilter, paths: string[] }` | Wendet strukturierte Filterbedingungen auf den Publikationsbestand an. |
| `GET` | `/publications/duplicates` | `reader`, `publication_writer`, `writer`, `admin` | Query: `id?: number`, `soft?: boolean` | Ruft erkannte Publikationsduplikate ab. |
| `POST` | `/publications/duplicates` | `publication_writer`, `writer`, `admin` | Body: `PublicationDuplicate` | Erfasst ein neues Duplikatepaar manuell. |
| `PUT` | `/publications/duplicates` | `publication_writer`, `writer`, `admin` | Body: `PublicationDuplicate` | Aktualisiert den Status eines Duplikateeintrags. |
| `DELETE` | `/publications/duplicates` | `publication_writer`, `writer`, `admin` | Body: `{ duplicate: PublicationDuplicate, soft?: boolean }` | Löscht einen Duplikateeintrag. |

#### Publikationen ohne UI filtern (`POST /publications/filter`)

Der Filter wird nicht als Query-String, sondern als JSON-Body an den Endpoint übergeben. Die Antwort ist ein Array von schlanken, für die Tabellenansicht konfigurierten `PublicationIndex`-Einträgen. Welche Spalten diese Einträge enthalten, hängt von der Anwendungskonfiguration `pub_index_columns` ab.

Der Endpoint benötigt eine Authentifizierung. Das JWT kann wie bei den anderen geschützten Endpunkten entweder im Header `Authorization: Bearer <token>` oder im Cookie `auth-token` gesendet werden.

```json
{
  "filter": {
    "expressions": [
      {
        "op": 0,
        "key": "title",
        "comp": 0,
        "value": "Open Access"
      }
    ]
  },
  "paths": []
}
```

Die Eigenschaften eines Ausdrucks haben folgende Bedeutung:

| Eigenschaft | Bedeutung |
| :--- | :--- |
| `op` | Verknüpfung dieses Ausdrucks mit dem vorherigen Ausdruck (`JoinOperation`) |
| `key` | Zu filterndes Feld; zulässige Schlüssel stehen weiter unten |
| `comp` | Vergleichsoperator (`CompareOperation`) |
| `value` | Vergleichswert; je nach Feld ein String, eine Zahl, ein Boolean oder bei `IN` ein Array |

`filter` und `paths` können unabhängig voneinander verwendet werden. Für einen reinen Spezialfilter kann `filter.expressions` leer sein; ohne Spezialfilter wird `paths` als leeres Array übergeben oder weggelassen.

##### Numerische Werte der Operatoren

Da die Operatoren im gemeinsamen TypeScript-Interface als numerische Enums definiert sind, müssen beim direkten JSON-Aufruf Zahlen statt Bezeichnungen wie `"AND"` oder `"EQUALS"` gesendet werden.

| `op` | Verknüpfung | Bedeutung |
| :---: | :--- | :--- |
| `0` | `AND` | Bedingung muss zusätzlich erfüllt sein |
| `1` | `OR` | Alternative Bedingung |
| `2` | `AND_NOT` | Bedingung wird negiert und mit `AND` verknüpft |

| `comp` | Vergleich | Bedeutung |
| :---: | :--- | :--- |
| `0` | `INCLUDES` | Enthält den Wert; Groß-/Kleinschreibung wird ignoriert |
| `1` | `EQUALS` | Ist exakt gleich |
| `2` | `STARTS_WITH` | Beginnt mit dem Wert; Groß-/Kleinschreibung wird ignoriert |
| `3` | `GREATER_THAN` | Ist größer bzw. später als der Wert |
| `4` | `SMALLER_THAN` | Ist kleiner bzw. früher als der Wert |
| `5` | `IN` | Ist exakt einer der Werte aus `value` |

Beim ersten Ausdruck wird normalerweise `op: 0` verwendet. `op: 1` hat dort keine besondere Wirkung; `op: 2` negiert auch den ersten Ausdruck. Verschachtelte Gruppen oder Klammern werden nicht unterstützt. Beim Mischen von `OR` und `AND` gilt daher die SQL-Operatorrangfolge (`AND` vor `OR`).

##### Zulässige Operatoren nach Feldtyp

| Feldtyp | Zulässige `comp`-Werte | Format von `value` |
| :--- | :--- | :--- |
| String | `0`, `1`, `2`, `5` | String; für `IN` ein String-Array |
| Zahl | `1`, `3`, `4`, `5` | Zahl; für `IN` ein Zahlen-Array |
| ID | `1`, `5` | Ganzzahl; für `IN` ein Ganzzahlen-Array |
| Datum | `1`, `3`, `4` | ISO-8601-Datum bzw. -Zeitstempel, z. B. `"2026-01-31T00:00:00.000Z"` |
| Boolean | `1` | Vorzugsweise JSON-Boolean `true` oder `false` |
| Jahr | `1`, `3`, `4`, `5` | Ganzzahliges Jahr; für `IN` ein Ganzzahlen-Array |

Bei einem direkten API-Aufruf muss `IN` als JSON-Array übergeben werden. Die kommaseparierte Eingabe ist nur eine Komfortfunktion der UI, die den Text vor dem Aufruf in ein Array umwandelt.

##### Zulässige Feldschlüssel

| Feldtyp | `key`-Werte |
| :--- | :--- |
| String | `title`, `doi`, `other_ids`, `authors`, `inst_authors`, `institute`, `greater_entity`, `oa_category`, `link`, `dataSource`, `language`, `second_pub`, `add_info`, `pub_type`, `publisher`, `contract`, `funder`, `cost_center`, `cost_type`, `oa_status`, `best_oa_host`, `best_oa_license`, `abstract`, `volume`, `issue`, `first_page`, `last_page`, `publisher_location`, `edition`, `article_number`, `cost_approach_currency`, `grant_number` |
| Zahl | `status`, `page_count`, `cost_approach` |
| ID | `id`, `author_id`, `author_id_corr`, `institute_id`, `institute_id_corr`, `greater_entity_id`, `oa_category_id`, `pub_type_id`, `publisher_id`, `contract_id`, `funder_id`, `cost_center_id`, `cost_type_id` |
| Datum | `pub_date`, `pub_date_accepted`, `pub_date_submitted`, `pub_date_print`, `locked_at`, `edit_date`, `import_date`, `delete_date` |
| Boolean | `locked`, `locked_author`, `locked_biblio`, `locked_finance`, `locked_oa`, `is_oa`, `is_journal_oa`, `peer_reviewed`, `not_budget_relevant` |
| Jahr | `invoice_year`, `contract_year` |

`secound_pub` wird aus Kompatibilitätsgründen ebenfalls akzeptiert; für neue Aufrufe sollte der korrigierte Schlüssel `second_pub` verwendet werden. Felder, die in der UI über `optional_fields` ausgeblendet sind, können über die API trotzdem gefiltert werden.

Die Schlüssel mit dem Suffix `_corr` berücksichtigen nur als „corresponding“ markierte institutionelle Autorenschaften. Bei `institute_id` und `institute_id_corr` werden außerdem Unterinstitute der angegebenen Institute einbezogen.

##### Aufrufbeispiele

Ein einzelner Textfilter mit Bearer-Token:

```bash
curl --request POST "https://<host>/api/publications/filter" \
  --header "Authorization: Bearer <TOKEN>" \
  --header "Content-Type: application/json" \
  --data '{
    "filter": {
      "expressions": [
        { "op": 0, "key": "title", "comp": 0, "value": "Open Access" }
      ]
    },
    "paths": []
  }'
```

Dasselbe Beispiel mit PowerShell:

```powershell
$requestBody = @{
  filter = @{
    expressions = @(
      @{ op = 0; key = "title"; comp = 0; value = "Open Access" }
    )
  }
  paths = @()
} | ConvertTo-Json -Depth 5

Invoke-RestMethod `
  -Method Post `
  -Uri "https://<host>/api/publications/filter" `
  -Headers @{ Authorization = "Bearer <TOKEN>" } `
  -ContentType "application/json" `
  -Body $requestBody
```

Falls ein Cookie statt des Bearer-Headers verwendet wird, kann `curl` den Token mit `--cookie "auth-token=<TOKEN>"` senden.

Mehrere Werte mit `IN` sowie eine zusätzliche Bedingung:

```json
{
  "filter": {
    "expressions": [
      {
        "op": 0,
        "key": "contract_year",
        "comp": 5,
        "value": [2025, 2026]
      },
      {
        "op": 0,
        "key": "locked",
        "comp": 1,
        "value": false
      }
    ]
  },
  "paths": []
}
```

`publisher` beginnt mit „Springer“ **oder** die OA-Kategorie ist exakt „Gold“:

```json
{
  "filter": {
    "expressions": [
      { "op": 0, "key": "publisher", "comp": 2, "value": "Springer" },
      { "op": 1, "key": "oa_category", "comp": 1, "value": "Gold" }
    ]
  },
  "paths": []
}
```

##### Spezialfilter über `paths`

Zusätzlich zu den Feldbedingungen gibt es serverseitige Spezialfilter. Die aktuell verfügbaren Werte und ihre Beschriftungen können ohne Authentifizierung abgefragt werden:

```bash
curl "https://<host>/api/publications/filter"
```

Beispielantwort:

```json
[
  { "path": "missing-invoice", "label": "Fehlende Rechnungsinformationen bei corr. Publikationen" },
  { "path": "missing-institute", "label": "Fehlende Institutsangaben" },
  { "path": "missing-inst_auth", "label": "Kein*e Autor*in der Institution zugeordnet" }
]
```

Die zurückgegebenen `path`-Werte können im POST-Body kombiniert werden. Sie werden nach den strukturierten Ausdrücken der Reihe nach angewendet und schränken das Ergebnis jeweils weiter ein:

```json
{
  "filter": { "expressions": [] },
  "paths": ["missing-institute", "missing-invoice"]
}
```

Ein unbekannter Feldschlüssel oder ein für den Feldtyp nicht erlaubter Vergleich führt zu `400 Bad Request`; ein unbekannter Eintrag in `paths` zu `404 Not Found`. Für eine reine Auswahl nach Berichtsjahr ist `GET /publications/publicationIndex?yop=<jahr>` einfacher und bildet zusätzlich die Fallback-Logik über alternative Publikationsdaten ab.

---

### 3.4 Autoren (`/authors`)
Basiert auf `AbstractCrudController` mit zusätzlichen Endpunkten für Index und Konsolidierung.

> **Zugehörige Entitäten im Datenmodell**: [Author](Datenmodell#author), [AliasAuthorFirstName / AliasAuthorLastName](Datenmodell#aliasauthor)

| Methode | Pfad | Berechtigung | Request-Body / Parameter | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/authors` | Authentifiziert | Keine | Liste aller Autoren abrufen. |
| `GET` | `/authors/:id` | Authentifiziert | Pfad: `id: number` | Einzelnen Autor anhand der ID abrufen. |
| `GET` | `/authors/one` | Authentifiziert | Query: `id: number` | Alternative Abfrage eines einzelnen Autors via Query-Parameter. |
| `GET` | `/authors/index` | Authentifiziert | Query: `reporting_year: number` | Ruft den Autorenindex mit aggregierten Publikationszahlen für das Berichtsjahr ab. |
| `POST` | `/authors` | `writer`, `admin` | Body: `Author` | Neuen Autor anlegen. |
| `PUT` | `/authors` | `writer`, `admin` | Body: `Author` | Autor aktualisieren. |
| `DELETE` | `/authors` | `writer`, `admin` | Body: `Author[]` | Autoren löschen. |
| `POST` | `/authors/combine` | `writer`, `admin` | Body: `{ id1: number, ids: number[], aliases_first_name?: string[], aliases_last_name?: string[] }` | Führt Autoren zusammen und ordnet Namensvarianten als Aliase zu. |

---

### 3.5 Institute (`/institute`)
Verwaltet Organisationsstrukturen, Unterinstitute und Institutszuordnungen.

> **Zugehörige Entitäten im Datenmodell**: [Institute](Datenmodell#institute), [AliasInstitute](Datenmodell#aliasinstitute)

| Methode | Pfad | Berechtigung | Request-Body / Parameter | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/institute` | Authentifiziert | Keine | Alle Institute abrufen. |
| `GET` | `/institute/:id` | Authentifiziert | Pfad: `id: number` | Einzelnes Institut laden. |
| `GET` | `/institute/index` | Authentifiziert | Query: `reporting_year: number` | Instituts-Index für ein Berichtsjahr mit aggregierten Publikationszahlen. |
| `GET` | `/institute/subs/:id` | Authentifiziert | Pfad: `id: number` | Liefert flache Liste aller IDs von Unterinstituten des angegebenen Instituts. |
| `POST` | `/institute` | `writer`, `admin` | Body: `Institute` | Neues Institut erstellen. |
| `PUT` | `/institute` | `writer`, `admin` | Body: `Institute` | Institut aktualisieren. |
| `DELETE` | `/institute` | `writer`, `admin` | Body: `Institute[]` | Institute löschen. |
| `POST` | `/institute/combine` | `writer`, `admin` | Body: `{ id1: number, ids: number[], aliases?: string[] }` | Mehrere Institute zusammenführen und Aliase übernehmen. |

---

### 3.6 Verträge & Vertragskomponenten (`/contract`)
Verwaltet Open-Access-Transformationsverträge und deren Abrechnungskomponenten.

> **Zugehörige Entitäten im Datenmodell**: [Contract](Datenmodell#contract), [ContractComponent](Datenmodell#contractcomponent), [ContractIdentifier](Datenmodell#contractidentifier)

| Methode | Pfad | Berechtigung | Request-Body / Parameter | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/contract` | Authentifiziert | Keine | Alle Verträge abrufen. |
| `GET` | `/contract/one` | Authentifiziert | Query: `id: number` | Einzelnen Vertrag abrufen. |
| `GET` | `/contract/index` | Authentifiziert | Query: `reporting_year?: number` | Vertrags-Index mit aggregierten Publikationszahlen abrufen. |
| `POST` | `/contract` | `writer`, `admin` | Body: `Contract` | Neuen Vertrag anlegen. |
| `PUT` | `/contract` | `writer`, `admin` | Body: `Contract` | Vertrag aktualisieren. |
| `DELETE` | `/contract` | `writer`, `admin` | Body: `Contract[]` | Verträge löschen. |
| `POST` | `/contract/combine` | `writer`, `admin` | Body: `{ id1: number, ids: number[] }` | Vertrags-Duplikate zusammenführen. |
| `GET` | `/contract/component` | Authentifiziert | Query: `contract_id?: number` | Vertragskomponenten auflisten (optional gefiltert nach Vertrag). |
| `GET` | `/contract/component/one` | Authentifiziert | Query: `id: number` | Einzelne Vertragskomponente abrufen. |
| `POST` | `/contract/component` | `writer`, `admin` | Body: `ContractComponent` | Neue Vertragskomponente erstellen (inkl. Validierung der Modellparameter). |
| `PUT` | `/contract/component` | `writer`, `admin` | Body: `ContractComponent` | Vertragskomponente aktualisieren. |
| `DELETE` | `/contract/component` | `writer`, `admin` | Body: `ContractComponent[]` | Vertragskomponenten löschen. |

---

### 3.7 Rechnungen, Kostenarten & Kostenstellen (`/invoice`)
Enthält Endpunkte für die Rechnungsverwaltung sowie die zugehörigen Kostenstrukturen.

> **Zugehörige Entitäten im Datenmodell**: [Invoice](Datenmodell#invoice), [CostItem](Datenmodell#costitem), [CostType](Datenmodell#costtype), [CostCenter](Datenmodell#costcenter)

#### Rechnungen
| Methode | Pfad | Berechtigung | Request-Body / Parameter | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/invoice` | `reader`, `writer`, `admin` | Query: `pub_id: number` | Alle Rechnungen zu einer bestimmten Publikation abrufen. |
| `GET` | `/invoice/one` | `reader`, `writer`, `admin` | Query: `id: number` | Einzelne Rechnung laden. |
| `POST` | `/invoice` | `writer`, `admin` | Body: `Invoice` | Neue Rechnung erstellen. |
| `PUT` | `/invoice` | `writer`, `admin` | Body: `Invoice` | Rechnung aktualisieren. |
| `DELETE` | `/invoice` | `writer`, `admin` | Body: `Invoice[]` | Rechnungen löschen. |

#### Kostenarten (`/invoice/cost_type`)
| Methode | Pfad | Berechtigung | Request-Body / Parameter | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/invoice/cost_type` | Authentifiziert | Keine | Alle Kostenarten auflisten. |
| `GET` | `/invoice/cost_type_index` | Authentifiziert | Query: `reporting_year: number` | Kostenarten-Index mit Publikations- und Betragssummen. |
| `GET` | `/invoice/cost_type/:id` | Authentifiziert | Pfad: `id: number` | Einzelne Kostenart abrufen. |
| `POST` | `/invoice/cost_type` | `writer`, `admin` | Body: `CostType` | Neue Kostenart anlegen. |
| `PUT` | `/invoice/cost_type` | `writer`, `admin` | Body: `CostType` | Kostenart bearbeiten. |
| `DELETE` | `/invoice/cost_type` | `writer` | Body: `CostType[]` | Kostenarten löschen. |

#### Kostenstellen (`/invoice/cost_center`)
| Methode | Pfad | Berechtigung | Request-Body / Parameter | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/invoice/cost_center` | Authentifiziert | Keine | Alle Kostenstellen auflisten. |
| `GET` | `/invoice/cost_center/index` | Authentifiziert | Query: `reporting_year: number` | Kostenstellen-Index mit aggregierten Zahlen. |
| `GET` | `/invoice/cost_center/:id` | Authentifiziert | Pfad: `id: number` | Einzelne Kostenstelle abrufen. |
| `POST` | `/invoice/cost_center` | `writer`, `admin` | Body: `CostCenter` | Neue Kostenstelle anlegen. |
| `PUT` | `/invoice/cost_center` | `writer`, `admin` | Body: `CostCenter` | Kostenstelle bearbeiten. |
| `DELETE` | `/invoice/cost_center` | `writer`, `admin` | Body: `CostCenter[]` | Kostenstellen löschen. |

---

### 3.8 Weitere Stammdaten & Lookups
Alle folgenden Controller implementieren das Standard-CRUD-Set (`GET /`, `GET /one?id=`, `POST /`, `PUT /`, `DELETE /`). Zusätzliche Methoden sind nachfolgend aufgeführt:

#### Förderer (`/funder`)
> **Zugehörige Entität**: [Funder](Datenmodell#funder), [AliasFunder](Datenmodell#aliasfunder)
* `GET /funder/index?reporting_year=<year>`: Index mit Publikationszahlen.
* `POST /funder/combine`: Zusammenführen von Förderern (`{ id1: number, ids: number[], aliases?: string[] }`, Rolle `writer`/`admin`).

#### Übergeordnete Einheiten / Zeitschriften (`/greater_entity`)
> **Zugehörige Entität**: [GreaterEntity](Datenmodell#greaterentity), [GEIdentifier](Datenmodell#geidentifier)
* `GET /greater_entity/index?reporting_year=<year>`: Index mit Publikationszahlen.
* `POST /greater_entity/combine`: Zusammenführen von Einheiten (`{ id1: number, ids: number[] }`, Rolle `writer`/`admin`).

#### Verlage (`/publisher`)
> **Zugehörige Entität**: [Publisher](Datenmodell#publisher), [PublisherDOI](Datenmodell#publisherdoi), [AliasPublisher](Datenmodell#aliaspublisher)
* `GET /publisher/index?reporting_year=<year>`: Index mit Publikationszahlen.
* `POST /publisher/combine`: Zusammenführen von Verlagen (`{ id1: number, ids: number[], aliases?: string[] }`, Rolle `writer`/`admin`).

#### Open-Access-Kategorien (`/oa_cat`)
> **Zugehörige Entität**: [OA_Category](Datenmodell#oa_category)
* `GET /oa_cat/index?reporting_year=<year>`: Index mit Publikationszahlen.
* `POST /oa_cat/combine`: Zusammenführen von OA-Kategorien (`{ id1: number, ids: number[] }`, Rolle `writer`/`admin`).

#### Publikationstypen (`/pub_type`)
> **Zugehörige Entität**: [PublicationType](Datenmodell#publicationtype), [AliasPubType](Datenmodell#aliaspubtype)
* `GET /pub_type/index?reporting_year=<year>`: Index mit Publikationszahlen.
* `POST /pub_type/combine`: Zusammenführen von Publikationstypen (`{ id1: number, ids: number[], aliases?: string[] }`, Rolle `writer`/`admin`).

#### Sprachen (`/language`)
> **Zugehörige Entität**: [Language](Datenmodell#language)
* `GET /language` und `GET /language/one?id=`: Öffentlich lesbar ohne Authentifizierung.
* Standard-CRUD zum Erstellen, Bearbeiten und Löschen (Rolle `writer`/`admin`).

#### Status (`/status`)
> **Zugehörige Entität**: [Status](Datenmodell#status)
* Standard-CRUD für Publikationsstatus (Rolle `writer`/`admin`).

#### Autorenrollen (`/role`)
> **Zugehörige Entität**: [Role](Datenmodell#role)
* Standard-CRUD für Autorenschafts-Rollen (Rolle `writer`/`admin`).

---

### 3.9 Statistiken (`/statistics`)
Berechnet Kennzahlen und Daten für Diagramme und Auswertungen im Frontend.

| Methode | Pfad | Berechtigung | Request-Body / Parameter | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/statistics/publication_statistic` | Authentifiziert | `{ year: number, statistic: STATISTIC, group: GROUP[], timeframe: TIMEFRAME, filterOptions: FilterOptions, highlightOptions: HighlightOptions }` | Liefert aggregierte Publikations- und Kostendaten für Visualisierungen (z. B. nach Jahren, OA-Kategorien, Instituten, Verlagen). |

---

### 3.10 Workflows (`/workflow`)
Verwaltet dynamische JSONata-basierte Import-, Export- und Validierungs-Workflows inklusive Versionierung, Ausführung und Audit-Reports.

> **Zugehörige Entitäten im Datenmodell**: [ImportWorkflow](Datenmodell#importworkflow), [ExportWorkflow](Datenmodell#exportworkflow), [ValidationWorkflow](Datenmodell#validationworkflow), [WorkflowReport](Datenmodell#workflowreport), [WorkflowReportItem](Datenmodell#workflowreportitem)

#### Verwaltung von Workflow-Definitionen
| Methode | Pfad | Berechtigung | Request-Body / Parameter | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/workflow/import` | `admin` | Query: `type?: 'draft'\|'published'\|'archived'` | Alle Import-Workflows auflisten. |
| `GET` | `/workflow/export` | `admin` | Query: `type?: 'draft'\|'published'\|'archived'` | Alle Export-Workflows auflisten. |
| `GET` | `/workflow/validation` | `admin` | Query: `type?: 'draft'\|'published'\|'archived'` | Alle Validierungs-Workflows auflisten. |
| `GET` | `/workflow/import/:id` | `admin` | Pfad: `id: number` | Einzelnen Import-Workflow abrufen. |
| `GET` | `/workflow/export/:id` | `admin` | Pfad: `id: number` | Einzelnen Export-Workflow abrufen. |
| `GET` | `/workflow/validation/:id` | `admin` | Pfad: `id: number` | Einzelnen Validierungs-Workflow abrufen. |
| `POST` | `/workflow/import` | `admin` | Body: `ImportWorkflow` | Import-Workflow anlegen oder aktualisieren. |
| `POST` | `/workflow/export` | `admin` | Body: `ExportWorkflow` | Export-Workflow anlegen oder aktualisieren. |
| `POST` | `/workflow/validation` | `admin` | Body: `ValidationWorkflow` | Validierungs-Workflow anlegen oder aktualisieren. |
| `DELETE` | `/workflow/import` | `admin` | Body: `[{ id: number }]` | Import-Workflows löschen. |
| `DELETE` | `/workflow/export` | `admin` | Body: `[{ id: number }]` | Export-Workflows löschen. |
| `DELETE` | `/workflow/validation` | `admin` | Body: `[{ id: number }]` | Validierungs-Workflows löschen. |

#### Workflow-Import/-Export als JSON-Datei
| Methode | Pfad | Berechtigung | Request-Body / Parameter | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/workflow/import/:id/export` | `admin` | Pfad: `id: number` | Lädt die Import-Workflow-Definition als JSON-Datei herunter. |
| `GET` | `/workflow/export/:id/export` | `admin` | Pfad: `id: number` | Lädt die Export-Workflow-Definition als JSON-Datei herunter. |
| `GET` | `/workflow/validation/:id/export` | `admin` | Pfad: `id: number` | Lädt die Validierungs-Workflow-Definition als JSON-Datei herunter. |
| `POST` | `/workflow/import/import` | `admin` | Multipart-Form: `file` (.json) | Importiert eine Import-Workflow-Definition aus einer JSON-Datei. |
| `POST` | `/workflow/export/import` | `admin` | Multipart-Form: `file` (.json) | Importiert eine Export-Workflow-Definition aus einer JSON-Datei. |
| `POST` | `/workflow/validation/import` | `admin` | Multipart-Form: `file` (.json) | Importiert eine Validierungs-Workflow-Definition aus einer JSON-Datei. |

#### Ausführung, Tests & Sperren (Locks)
| Methode | Pfad | Berechtigung | Request-Body / Parameter | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/workflow/import/:id/test` | `admin` | Pfad: `id`, Query: `pos?: number` | Führt einen Trockenlauf für den angegebenen Datensatz aus und gibt das Mapping-Ergebnis zurück. |
| `POST` | `/workflow/import/:id/run` | `admin` | Body/Form: `reporting_year`, `ids`, `file`, `update`, `dry_run` | Startet den Import-Workflow. |
| `GET` | `/workflow/import/:id/run` | `admin` | Pfad: `id: number` | Status der Import-Workflow-Ausführung abfragen. |
| `POST` | `/workflow/export/:id/run` | `admin` | Body: `{ filter, withMasterData }` | Führt einen Export-Workflow aus und liefert das Ergebnis als Datei/Stream. |
| `GET` | `/workflow/export/:id/run` | `admin` | Pfad: `id: number` | Status der Export-Workflow-Ausführung abfragen. |
| `POST` | `/workflow/validation/:id/run` | `admin` | Pfad: `id: number` | Führt einen Validierungs-Workflow aus. |
| `GET` | `/workflow/validation/:id/run` | `admin` | Pfad: `id: number` | Status der Validierungs-Workflow-Ausführung abfragen. |
| `GET` | `/workflow/import/:id/locked` | `admin` | Pfad: `id: number` | Prüft, ob der Import-Workflow durch laufende Bearbeitung gesperrt ist. |
| `POST` | `/workflow/import/:id/unlock` | `admin` | Pfad: `id: number` | Hebt die Bearbeitungssperre für den Import-Workflow auf. |
| `GET` | `/workflow/export/:id/locked` | `admin` | Pfad: `id: number` | Prüft Sperrstatus des Export-Workflows. |
| `POST` | `/workflow/export/:id/unlock` | `admin` | Pfad: `id: number` | Hebt Sperre des Export-Workflows auf. |
| `GET` | `/workflow/validation/:id/locked` | `admin` | Pfad: `id: number` | Prüft Sperrstatus des Validierungs-Workflows. |
| `POST` | `/workflow/validation/:id/unlock` | `admin` | Pfad: `id: number` | Hebt Sperre des Validierungs-Workflows auf. |

#### Workflow-Konfiguration & Ausführungsberichte
| Methode | Pfad | Berechtigung | Request-Body / Parameter | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/workflow/import/:id/config` | `admin` | Pfad: `id: number` | Ruft das Update-Mapping für einen Import-Workflow ab. |
| `POST` | `/workflow/import/:id/config` | `admin` | Body: `{ mapping: UpdateMapping }` | Setzt das Update-Mapping für einen Import-Workflow. |
| `GET` | `/workflow/import/:id/workflow-reports` | `admin` | Query: `limit?: number`, `offset?: number` | Ruft Ausführungsberichte für den Import-Workflow ab. |
| `GET` | `/workflow/export/:id/workflow-reports` | `admin` | Query: `limit?: number`, `offset?: number` | Ruft Ausführungsberichte für den Export-Workflow ab. |
| `GET` | `/workflow/validation/:id/workflow-reports` | `admin` | Query: `limit?: number`, `offset?: number` | Ruft Ausführungsberichte für den Validierungs-Workflow ab. |
| `GET` | `/workflow/workflow-report/:reportId` | `admin` | Pfad: `reportId: number` | Ruft einen einzelnen Ausführungsbericht im Detail ab. |
| `DELETE` | `/workflow/workflow-report/:reportId` | `admin` | Pfad: `reportId: number` | Löscht einen Ausführungsbericht. |
| `GET` | `/workflow/reports` | `admin` | Keine | Liste aller textbasierten Report-Dateien für Workflows. |
| `GET` | `/workflow/report` | `admin` | Query: `filename: string` | Textbasierten Workflow-Report herunterladen. |
| `DELETE` | `/workflow/report` | `admin` | Body: `{ filename: string }` | Textbasierten Workflow-Report löschen. |

---

### 3.11 Dateibasierte & API-Importe (`/import`)
Verwaltet Batch-Importe über Dateien (CSV, XLSX) sowie fest programmierte API-Importer (z. B. Crossref, PubMed, Scopus, OpenAlex).

| Methode | Pfad | Berechtigung | Request-Body / Parameter | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/import` | `admin` | Keine | Liefert alle verfügbaren und aktiven Importdienste. |
| `GET` | `/import/reports` | `admin` | Keine | Liste aller Protokolle/Reports für Importläufe. |
| `GET` | `/import/report` | `admin` | Query: `filename: string` | Lädt den Inhalt einer Import-Protokolldatei herunter. |
| `DELETE` | `/import/report` | `admin` | Body: `{ filename: string }` | Löscht ein Import-Protokoll. |
| `POST` | `/import/csv` | `admin` | Multipart: `file` (.csv), `update`, `format`, `dry_run` | Startet einen Import auf Basis einer CSV-Datei. |
| `GET` | `/import/csv` | `admin` | Keine | Status des aktuellen CSV-Imports abfragen. |
| `GET` | `/import/csv/config` | `admin` | Keine | Update-Mapping-Strategie für CSV-Importe abrufen. |
| `POST` | `/import/csv/config` | `admin` | Body: `{ mapping: UpdateMapping }` | Update-Mapping-Strategie für CSV-Importe setzen. |
| `GET` | `/import/csv/mapping` | `admin` | Keine | Gespeicherte CSV-Spaltenkonfigurationen (`CSVMapping[]`) auflisten. |
| `POST` | `/import/csv/mapping` | `admin` | Body: `CSVMapping` | Neue CSV-Spaltenkonfiguration anlegen. |
| `DELETE` | `/import/csv/mapping` | `admin` | Body: `{ name: string }` | Gespeicherte CSV-Spaltenkonfiguration löschen. |
| `POST` | `/import/xls` | `admin` | Multipart: `file` (.xlsx), `update`, `format`, `dry_run` | Startet einen Import auf Basis einer Excel-Datei. |
| `GET` | `/import/xls` | `admin` | Keine | Status des Excel-Imports abfragen. |
| `GET` | `/import/xls/config` | `admin` | Keine | Update-Mapping-Strategie für Excel-Importe abrufen. |
| `POST` | `/import/xls/config` | `admin` | Body: `{ mapping: UpdateMapping }` | Update-Mapping-Strategie für Excel-Importe setzen. |
| `POST` | `/import/:path` | `admin` | Pfad: `path`, Body: `{ reporting_year: string, update: boolean, dry_run: boolean }` | Startet einen spezifischen API-Importdienst (z. B. `crossref`, `scopus`). |
| `GET` | `/import/:path` | `admin` | Pfad: `path` | Status des laufenden API-Importdienstes abfragen. |
| `GET` | `/import/:path/config` | `admin` | Pfad: `path` | Update-Mapping für den API-Importdienst abrufen. |
| `POST` | `/import/:path/config` | `admin` | Pfad: `path`, Body: `{ mapping: UpdateMapping }` | Update-Mapping für den API-Importdienst speichern. |

---

### 3.12 Datenanreicherungen (`/enrich`)
Dienste zur nachträglichen automatischen Anreicherung von Publikationsdaten (z. B. Open-Access-Status via Unpaywall oder Transformationsregeln via JSONata).

| Methode | Pfad | Berechtigung | Request-Body / Parameter | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/enrich` | Öffentlich | Keine | Liste aller aktiven Anreicherungsdienste abrufen. |
| `GET` | `/enrich/reports` | `admin` | Keine | Liste aller Protokolle/Reports für Anreicherungsdurchläufe. |
| `GET` | `/enrich/report` | `admin` | Query: `filename: string` | Lädt den Inhalt einer Anreicherungs-Protokolldatei. |
| `DELETE` | `/enrich/report` | `admin` | Body: `{ filename: string }` | Löscht ein Anreicherungs-Protokoll. |
| `POST` | `/enrich/:path` | `admin` | Pfad: `path`, Body: `{ reporting_year?: number, ids?: number[], dry_run?: boolean }` | Startet einen Anreicherungsdurchlauf (z. B. `unpaywall` oder `jsonata`). |
| `GET` | `/enrich/:path` | `admin` | Pfad: `path` | Status des laufenden Anreicherungsdienstes abfragen. |
| `GET` | `/enrich/:path/config` | `admin` | Pfad: `path` | Update-Mapping für den Anreicherungsdienst abrufen. |
| `POST` | `/enrich/:path/config` | `admin` | Pfad: `path`, Body: `{ mapping: UpdateMapping }` | Update-Mapping für den Anreicherungsdienst setzen. |

---

### 3.13 Exporte (`/export`)
Stellt Auszugs- und Exportdienste bereit (z. B. Master-Export nach Excel).

| Methode | Pfad | Berechtigung | Request-Body / Parameter | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/export` | `reader`, `writer`, `admin` | Keine | Liste der verfügbaren Exportdienste abrufen. |
| `GET` | `/export/reports` | `reader`, `writer`, `admin` | Keine | Liste aller Export-Reports abrufen. |
| `GET` | `/export/report` | `reader`, `writer`, `admin` | Query: `filename: string` | Inhalt eines Export-Reports abrufen. |
| `DELETE` | `/export/report` | `writer`, `admin` | Body: `{ filename: string }` | Export-Report löschen. |
| `POST` | `/export/:path` | `reader`, `writer`, `admin` | Pfad: `path`, Body: `{ filter?: { filter: SearchFilter, paths: string[] }, withMasterData?: boolean }` | Führt den Exportdienst aus (liefert Excel-Datei als Download oder JSON-Ergebnis). |
| `GET` | `/export/:path` | `reader`, `writer`, `admin` | Pfad: `path` | Status eines laufenden Exportdienstes abfragen. |

---

### 3.14 Plausibilitätsprüfungen (`/check`)
Prüft bestehende Publikationsdatenbestände auf Unstimmigkeiten, fehlende Pflichtfelder und Konsistenz.

| Methode | Pfad | Berechtigung | Request-Body / Parameter | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/check` | `writer`, `admin` | Keine | Liste aller verfügbaren Plausibilitätsprüfungen abrufen. |
| `GET` | `/check/reports` | `writer`, `admin` | Keine | Liste aller Prüf-Reports abrufen. |
| `GET` | `/check/report` | `writer`, `admin` | Query: `filename: string` | Inhalt eines Prüf-Reports abrufen. |
| `DELETE` | `/check/report` | `writer`, `admin` | Body: `{ filename: string }` | Prüf-Report löschen. |
| `POST` | `/check/:path` | `writer`, `admin` | Pfad: `path` | Startet die angegebene Plausibilitätsprüfung. |
| `GET` | `/check/:path` | `writer`, `admin` | Pfad: `path` | Status der Plausibilitätsprüfung abfragen. |
