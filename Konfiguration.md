# Konfiguration der Output-Anwendung

Dieses Dokument beschreibt die Konfiguration der Output-Anwendung. Die Konfiguration teilt sich in zwei Hauptbereiche auf:
1. **Environment-Dateien** (statische bzw. deploymentspezifische Einstellungen für Backend und Frontend)
2. **UI- und Laufzeitkonfiguration** (über die Datenbank persistierte und im Betrieb änderbare Einstellungen, die das Verhalten und Aussehen der Benutzeroberfläche steuern)

---

## 1. Konfiguration über Environment-Dateien

Die grundlegende Konfiguration von Backend und Frontend erfolgt über textbasierte Konfigurations- oder Environment-Dateien, die vor dem Start der Anwendung bzw. beim Build konfiguriert werden.

### Backend (`output-api`)
Für die lokale Entwicklung wird eine Datei `.env.dev` (auf Basis der `env.template`) im Hauptverzeichnis des Backends angelegt. Die Umgebungsvariablen lassen sich in folgende funktionale Bereiche unterteilen:

#### Authentifizierung & Autorisierung (Authorization)
* **`AUTH`** (z. B. `true` / `false`): Aktiviert oder deaktiviert die Autorisierungsprüfung.
* **`AUTH_API`** (z. B. `http://localhost:3002`): URL des Authentifizierungsdienstes zur JWT-Verifizierung über `/auth/publickey`.
* **`AUTH_SERVICE_PATH`** (z. B. `authorization/token.authorization.service`): Der Pfad zur Implementierung des `AuthorizationService`.
* **`AUTH_SERVICE_EXPORT`** (z. B. `TokenAuthorizationService`): Name der exportierten Klasse für den Autorisierungsdienst.

#### Anwendungs- & Server-Einstellungen (Application)
* **`APP_PORT`** (Standard: `3003`): Port, unter dem das Backend läuft.
* **`APP_SSL`** (z. B. `true` / `false`): Aktiviert HTTPS/SSL. Falls `true`, müssen folgende Werte definiert werden:
  * `APP_SSL_KEY`: Pfad zur privaten Schlüsseldatei (`.key`).
  * `APP_SSL_PUB`: Pfad zur Zertifikatsdatei (`.crt`).
  * `APP_SSL_CHAIN`: Pfad zur Certificate-Authority-Datei.
  * `APP_SSL_PASSPHRASE`: Passwort für den privaten Schlüssel.
* **`APP_CORS_ORIGINS`**: Erlaubte Frontend-Ursprünge (CORS-Konfiguration), getrennt durch Kommata (z. B. `https://<host>,http://localhost:4200`).
* **`APP_BASE_PATH`** (Standard: `/api`): Basis-Pfadpräfix der API. Wird u.a. für Swagger verwendet.
* **`APP_LOG_PATH`** (Standard: `./log/`): Verzeichnis für Reports und Logdateien.
* **`APP_CONFIG_PATH`** (Standard: `./config/`): Pfad zu Konfigurationsdateien (z. B. CSV/XLS-Spaltenzuordnungen wie `csv-mappings.json`).

#### Datenbank-Verbindung (Database / TypeORM)
* **`DATABASE_DROPSCHEMA`** (z. B. `false`): Wenn `true`, wird das Datenbankschema bei jedem Start neu generiert (Vorsicht: Datenverlust, meist nur für Tests).
* **`DATABASE_TYPE`** (Standard: `postgres`): Datenbanktyp (unterstützt von TypeORM).
* **`DATABASE_HOST` / `DATABASE_PORT`**: Hostname und Port der Datenbank.
* **`DATABASE_NAME` / `DATABASE_USER` / `DATABASE_PASSWORD`**: Name der Datenbank sowie Benutzername und Passwort.

#### Demo-Modus (Demo)
* **`DEMO_MODE`** (z. B. `false`): Aktiviert den Demo-Modus (erfordert `AUTH=true`).
* **`DEMO_USER` / `DEMO_PW`**: Anmeldedaten für den Demo-Benutzer.
* **`DEMO_RESET_SQL_PATH`** (Standard: `/config/demo-reset.sql`): Pfad zu einem SQL-Dump, der beim Start und täglich um 03:00 Uhr zur Wiederherstellung der Demodaten eingespielt wird.

#### Externe API-Secrets & Schlüssel (Secrets)
* **`SECRET_UNPAYWALL`**: E-Mail-Adresse für Anfragen an die Unpaywall-Schnittstelle.
* **`SECRET_OAM`**: API-Key für den Open Access Monitor.
* **`SECRET_SCOPUS`**: API-Key für die Scopus-API (erfordert entsprechende Lizenzierung).

---

### Frontend (`output-ui`)
Das Frontend nutzt eine Kombination aus Build-Time-Konfiguration (`environment.ts`) und flexibler Runtime-Konfiguration (`environment.json`).

#### Build-Time-Konfiguration (`environment.ts` / `environment.prod.ts`)
Wird während des Build-Prozesses durch den Angular-Compiler eingebunden. Die Datei `environment.ts` verweist primär auf die externe JSON-Konfiguration:
* **`production`** (`true`/`false`): Legt fest, ob es sich um ein Produktions-Build handelt.
* **`runtimeConfig`** (z. B. `'assets/environment.json'`): Pfad zur JSON-Datei, aus der die Konfiguration zur Laufzeit dynamisch geladen wird.
* **`authorization_service`** (Standard: `CookieTokenService`): Die Angular-Serviceklasse, die für die Berechtigungsprüfung im UI genutzt wird.

#### Laufzeit-Konfiguration (`src/assets/environment.json`)
Ermöglicht es, Einstellungen nach dem Build (ohne erneutes Compilieren der Angular-App) anzupassen. Sie wird beim App-Start über den `RuntimeConfigService` geladen:
* **`authorization_service`** (z. B. `"cookie"` oder `"demo"`): Legt den Autorisierungsmodus fest.
* **`api`** (Standard: `"api/"`): Adresse des Backend-API-Endpunkts (mit abschließendem `/`).
* **`theme`** (z. B. `"azure"`): Setzt das visuelle Farbschema der Anwendung. Der geladene Wert wird als CSS-Klasse `theme-<theme>` an das `<html>`-Element angehängt. Unterstützt werden unter anderem:
  * `ovgu` (Standard), `azure`, `red`, `green`, `blue`, `yellow`, `cyan`, `magenta`, `orange`, `chartreuse`, `spring_green`, `violet`, `rose`.
* **`security`** (z. B. `false`): Aktiviert oder deaktiviert den LoginGuard (Routen-Schutz).
* **`self`** (z. B. `"127.0.0.1:4200/"`): Eigene Adresse des Frontends, nötig für Redirects beim `CookieTokenService`.
* **`auth_ui` / `auth_api`**: URLs zum Frontend bzw. Backend des Authentifizierungsservices für Login und Logout.

---

## 2. UI- und Laufzeitkonfiguration (Datenbankbasiert)

Im laufenden Betrieb kann die Anwendung über eine Konfigurationstabelle in der PostgreSQL-Datenbank gesteuert werden (über Entität `Config`). Administratoren und berechtigte Nutzer können diese Einstellungen direkt über das UI (Verwaltungsbereich) verändern.

Jeder Konfigurationseintrag besitzt einen Geltungsbereich (**Scope**):
* `public`: Für alle Benutzer lesbar.
* `user`: Einstellbar/Sichtbar für authentifizierte Nutzer / Editoren.
* `admin`: Exklusiv für Administratoren konfigurierbar.

### Konfigurationsoptionen und Standardwerte

#### Allgemeine Angaben & Mandant
* **`institution`** (*Scope: `public`*, Standard: `"Otto-von-Guericke-Universität Magdeburg"`): Der vollständige Name der wissenschaftlichen Einrichtung.
* **`institution_short_label`** (*Scope: `public`*, Standard: `"OVGU"`): Der kurze Anzeigename der Einrichtung (max. 10 Zeichen).
* **`reporting_year`** (*Scope: `public`*, Standard: `2025`): Das voreingestellte Standard-Berichtsjahr.

#### Affiliation & Matching
* **`search_tags`** (*Scope: `user`*, Standard: `["magdeburg", "ovgu", "guericke"]`): Suchbegriffe, die bei API-Abfragen im Affiliationsfeld übergeben werden.
* **`affiliation_tags`** (*Scope: `user`*): Liste von Textbausteinen (z.B. `"university magdeburg"`, `"uniklinik magdeburg"`). Stimmt einer dieser Begriffe mit der Affiliationsangabe einer importierten Publikation überein, wird diese der eigenen Einrichtung zugeordnet.
* **`ror_id`** (*Scope: `user`*): Liste der offiziellen ROR-IDs der Einrichtung (als vollständige Webadresse).
* **`openalex_id`** (*Scope: `user`*): Die OpenAlex-IDs der eigenen Einrichtung.

#### Timeouts & Locks
* **`lock_timeout`** (*Scope: `user`*, Standard: `5` Minuten): Zeitdauer, für die ein Datensatz gesperrt wird, sobald ein Benutzer ihn öffnet, um Bearbeitungskonflikte zu verhindern.
* **`workflow_import_watchdog_timeout`** (*Scope: `user`*, Standard: `60` Minuten): Zeitlimit in Minuten, nach dem ein blockierter Import-Workflow automatisch freigegeben wird.

#### Importe & Anreicherungen
* **`doi_import_service`** (*Scope: `user`*, Standard: `"openalex"`): Der Dienst, der standardmäßig für den Import per DOI verwendet wird.
* **`import_services`** (*Scope: `admin`*): Aktivierung der einzelnen Import-Dienste im System (Boolean-Flags für `base`, `bibliography_md`, `crossref`, `open_access_monitor`, `openalex`, `pubmed`, `scopus`, `jsonata`).
* **`enrich_services`** (*Scope: `admin`*): Aktivierung von Anreicherungsdiensten (Boolean-Flags für `crossref`, `doaj`, `open_access_monitor`, `openalex`, `openapc`, `scopus`, `unpaywall`).

#### Optionale Felder & Tabellendarstellung
* **`optional_fields`** (*Scope: `public`*): Bestimmt, welche optionalen Zitationsangaben importiert und im Formular/UI angezeigt werden.
  * `abstract` (Zusammenfassung)
  * `citation` (Zitate)
  * `page_count` (Seitenzahl)
  * `pub_date_submitted` (Einreichungsdatum)
  * `pub_date_print` (Druckdatum)
  * `peer_reviewed` (Peer-Reviewed-Status)
* **`pub_index_columns`** (*Scope: `public`*): Bestimmt, welche Spalten in der Tabellenübersicht der Publikationen standardmäßig sichtbar sind.
  * Aktivierbare Spalten: `title`, `doi`, `link`, `authors`, `authors_inst`, `corr_inst`, `greater_entity`, `oa_category`, `pub_type`, `contract`, `publisher`, `locked_status`, `status`, `pub_date`, `edit_date`, `import_date`, `data_source`.
