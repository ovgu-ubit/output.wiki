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

| Präfix | Controller | Domäne / Zweck | Entität(en) im [[Datenmodell|Datenmodell]] |
| :--- | :--- | :--- | :--- |
| `/auth` | `DemoAuthController` | Authentifizierung, Login, Logout und Demo-Modus | - |
| `/config` | `ConfigController` | Anwendungskonfiguration und Health-Check | [[Datenmodell#config|Config]] |
| `/publications` | `PublicationController` | Publikationsverwaltung, Historie, Duplikate, Filter & Index | [[Datenmodell#publication|Publication]], [[Datenmodell#authorpublication|AuthorPublication]], [[Datenmodell#publicationduplicate|PublicationDuplicate]], [[Datenmodell#publicationchange|PublicationChange]], [[Datenmodell#publicationidentifier|PublicationIdentifier]] |
| `/authors` | `AuthorController` | Autorenstammdaten, Jahresindex und Autoren-Zusammenführung | [[Datenmodell#author|Author]], [[Datenmodell#aliasauthor|AliasAuthor]] |
| `/institute` | `InstituteController` | Institutsverwaltung, Hierarchien und Zusammenführung | [[Datenmodell#institute|Institute]], [[Datenmodell#aliasinstitute|AliasInstitute]] |
| `/contract` | `ContractController` | Verlagsverträge, Vertragskomponenten und Index | [[Datenmodell#contract|Contract]], [[Datenmodell#contractcomponent|ContractComponent]], [[Datenmodell#contractidentifier|ContractIdentifier]] |
| `/invoice` | `InvoiceController` | Rechnungen, Kostenarten (`cost_type`) und Kostenstellen (`cost_center`) | [[Datenmodell#invoice|Invoice]], [[Datenmodell#costitem|CostItem]], [[Datenmodell#costtype|CostType]], [[Datenmodell#costcenter|CostCenter]] |
| `/funder` | `FunderController` | Förderorganisationen und Drittmittelgeber | [[Datenmodell#funder|Funder]], [[Datenmodell#aliasfunder|AliasFunder]] |
| `/greater_entity` | `GreaterEntityController` | Übergeordnete Einheiten (Zeitschriften, Sammelbände, Reihen) | [[Datenmodell#greaterentity|GreaterEntity]], [[Datenmodell#geidentifier|GEIdentifier]] |
| `/publisher` | `PublisherController` | Verlage | [[Datenmodell#publisher|Publisher]], [[Datenmodell#publisherdoi|PublisherDOI]], [[Datenmodell#aliaspublisher|AliasPublisher]] |
| `/oa_cat` | `OACategoryController` | Open-Access-Kategorien (Gold, Green, Hybrid, etc.) | [[Datenmodell#oa_category|OA_Category]] |
| `/pub_type` | `PublicationTypeController` | Publikationstypen (Artikel, Buch, Konferenzbeitrag, etc.) | [[Datenmodell#publicationtype|PublicationType]], [[Datenmodell#aliaspubtype|AliasPubType]] |
| `/language` | `LanguageController` | Sprachen-Lookup | [[Datenmodell#language|Language]] |
| `/status` | `StatusController` | Bearbeitungs- und Freigabestatus | [[Datenmodell#status|Status]] |
| `/role` | `RoleController` | Autorenrollen (Erstautor, Co-Autor, Corresponding) | [[Datenmodell#role|Role]] |
| `/statistics` | `StatisticController` | Statistische Auswertungen und Dashboard-Berechnungen | - *(aggregiert aus [[Datenmodell#publication|Publication]])* |
| `/workflow` | `WorkflowController` | JSONata-basierte Import-, Export- und Validierungs-Workflows | [[Datenmodell#importworkflow|ImportWorkflow]], [[Datenmodell#exportworkflow|ExportWorkflow]], [[Datenmodell#validationworkflow|ValidationWorkflow]], [[Datenmodell#workflowreport|WorkflowReport]] |
| `/import` | `ImportController` | Klassische Datei- (CSV/Excel) und API-Importe | [[Datenmodell#importworkflow|ImportWorkflow]] |
| `/enrich` | `EnrichController` | Datenanreicherungsdienste (z. B. Unpaywall) | - |
| `/export` | `ExportController` | Exportdienste (Master-Export, Excel) | [[Datenmodell#exportworkflow|ExportWorkflow]] |
| `/check` | `PlausibilityController` | Plausibilitätsprüfungen für Publikationsdaten | [[Datenmodell#validationworkflow|ValidationWorkflow]] |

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

> **Zugehörige Entität im Datenmodell**: [[Datenmodell#config|Config]]

| Methode | Pfad | Berechtigung | Request-Body / Parameter | Beschreibung |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/config` | Authentifiziert | Query: `key?: string` | Ruft für den Benutzer sichtbare Konfigurationsparameter ab. |
| `POST` | `/config` | `admin` | `{ key: string, value: any }` | Speichert oder ändert einen Konfigurationswert in der Datenbank. |
| `GET` | `/config/health` | Öffentlich | Keine | Führt einen Healthcheck durch (Datenbankverbindung, Integrität) und liefert `HealthState` zurück. |

---

### 3.3 Publikationen (`/publications`)
Zentrale Schnittstelle zur Verwaltung von Publikationen, Indexen, Duplikaterkennung und Filterung.

> **Zugehörige Entitäten im Datenmodell**: [[Datenmodell#publication|Publication]], [[Datenmodell#authorpublication|AuthorPublication]], [[Datenmodell#publicationduplicate|PublicationDuplicate]], [[Datenmodell#publicationchange|PublicationChange]], [[Datenmodell#publicationidentifier|PublicationIdentifier]], [[Datenmodell#publicationsupplement|PublicationSupplement]]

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

---

### 3.4 Autoren (`/authors`)
Basiert auf `AbstractCrudController` mit zusätzlichen Endpunkten für Index und Konsolidierung.

> **Zugehörige Entitäten im Datenmodell**: [[Datenmodell#author|Author]], [[Datenmodell#aliasauthor|AliasAuthorFirstName / AliasAuthorLastName]]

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

> **Zugehörige Entitäten im Datenmodell**: [[Datenmodell#institute|Institute]], [[Datenmodell#aliasinstitute|AliasInstitute]]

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

> **Zugehörige Entitäten im Datenmodell**: [[Datenmodell#contract|Contract]], [[Datenmodell#contractcomponent|ContractComponent]], [[Datenmodell#contractidentifier|ContractIdentifier]]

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

> **Zugehörige Entitäten im Datenmodell**: [[Datenmodell#invoice|Invoice]], [[Datenmodell#costitem|CostItem]], [[Datenmodell#costtype|CostType]], [[Datenmodell#costcenter|CostCenter]]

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
> **Zugehörige Entität**: [[Datenmodell#funder|Funder]], [[Datenmodell#aliasfunder|AliasFunder]]
* `GET /funder/index?reporting_year=<year>`: Index mit Publikationszahlen.
* `POST /funder/combine`: Zusammenführen von Förderern (`{ id1: number, ids: number[], aliases?: string[] }`, Rolle `writer`/`admin`).

#### Übergeordnete Einheiten / Zeitschriften (`/greater_entity`)
> **Zugehörige Entität**: [[Datenmodell#greaterentity|GreaterEntity]], [[Datenmodell#geidentifier|GEIdentifier]]
* `GET /greater_entity/index?reporting_year=<year>`: Index mit Publikationszahlen.
* `POST /greater_entity/combine`: Zusammenführen von Einheiten (`{ id1: number, ids: number[] }`, Rolle `writer`/`admin`).

#### Verlage (`/publisher`)
> **Zugehörige Entität**: [[Datenmodell#publisher|Publisher]], [[Datenmodell#publisherdoi|PublisherDOI]], [[Datenmodell#aliaspublisher|AliasPublisher]]
* `GET /publisher/index?reporting_year=<year>`: Index mit Publikationszahlen.
* `POST /publisher/combine`: Zusammenführen von Verlagen (`{ id1: number, ids: number[], aliases?: string[] }`, Rolle `writer`/`admin`).

#### Open-Access-Kategorien (`/oa_cat`)
> **Zugehörige Entität**: [[Datenmodell#oa_category|OA_Category]]
* `GET /oa_cat/index?reporting_year=<year>`: Index mit Publikationszahlen.
* `POST /oa_cat/combine`: Zusammenführen von OA-Kategorien (`{ id1: number, ids: number[] }`, Rolle `writer`/`admin`).

#### Publikationstypen (`/pub_type`)
> **Zugehörige Entität**: [[Datenmodell#publicationtype|PublicationType]], [[Datenmodell#aliaspubtype|AliasPubType]]
* `GET /pub_type/index?reporting_year=<year>`: Index mit Publikationszahlen.
* `POST /pub_type/combine`: Zusammenführen von Publikationstypen (`{ id1: number, ids: number[], aliases?: string[] }`, Rolle `writer`/`admin`).

#### Sprachen (`/language`)
> **Zugehörige Entität**: [[Datenmodell#language|Language]]
* `GET /language` und `GET /language/one?id=`: Öffentlich lesbar ohne Authentifizierung.
* Standard-CRUD zum Erstellen, Bearbeiten und Löschen (Rolle `writer`/`admin`).

#### Status (`/status`)
> **Zugehörige Entität**: [[Datenmodell#status|Status]]
* Standard-CRUD für Publikationsstatus (Rolle `writer`/`admin`).

#### Autorenrollen (`/role`)
> **Zugehörige Entität**: [[Datenmodell#role|Role]]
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

> **Zugehörige Entitäten im Datenmodell**: [[Datenmodell#importworkflow|ImportWorkflow]], [[Datenmodell#exportworkflow|ExportWorkflow]], [[Datenmodell#validationworkflow|ValidationWorkflow]], [[Datenmodell#workflowreport|WorkflowReport]], [[Datenmodell#workflowreportitem|WorkflowReportItem]]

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
