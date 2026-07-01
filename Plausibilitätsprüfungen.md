# Plausibilitätsprüfungen (Validation)

Plausibilitätsprüfungen in Output dienen der automatisierten Qualitätssicherung der erfassten Datenbestände. Über deklarative Validierungs-Workflows (`ValidationWorkflow`-Entität) können semantische Konsistenzregeln definiert werden. Das System prüft ausgewählte Datensätze gegen diese Regeln und meldet Abweichungen in einem Workflow-Protokoll (Report).

---

## 1. Zielgruppe und Filterung (`target` / `target_filter`)

* **`target`** (Standard: `"publication"`): Legt fest, welcher Entitätstyp validiert wird. Aktuell unterstützt das System die Validierung von Publikationen (`Publication`).
* **`target_filter`** (optional): Ermöglicht die Einschränkung der zu prüfenden Datensätze über einen standardisierten Suchfilter (z. B. um nur gesperrte Publikationen, bestimmte Berichtsjahre oder Verträge zu prüfen).

---

## 2. Ergebnisstufen / Schweregrade (`result`)

Wenn eine Regel verletzt wird, generiert das System eine Meldung im Workflow-Bericht. Jede Regel definiert einen Schweregrad:
* **`info`**: Reine Informationsmeldung über Datenbesonderheiten (kein Handlungsbedarf).
* **`warning`**: Warnung über potenziell unvollständige oder unplausible Daten (Prüfung empfohlen).
* **`error`**: Kritischer Fehler (Datenverletzung, z. B. fehlende Abrechnungsinformationen bei kostenpflichtigen Verträgen). Handlungsbedarf ist zwingend erforderlich.

---

## 3. Regeltypen und Definitionen (`type`)

Ein Validierungs-Workflow enthält ein Array von Regeln (`rules`). Es stehen drei Regeltypen zur Verfügung:

### 1. Pflichtfeld-Regel (`type: "required"`)
Prüft, ob an einem bestimmten Pfad ein Wert existiert.
* **Parameter**:
  * `path`: Der Pfad zum Feld (in Punkt-Notation, siehe unten).
  * `result`: Schweregrad bei Fehlen des Wertes (`info` | `warning` | `error`).
* **Erfolgsbedingung**: Der Pfad darf nicht `null` oder `undefined` sein, keine leere Zeichenkette (`""`) und kein leeres Array darstellen.

### 2. Vergleichs-Regel (`type: "compare"`)
Prüft den Wert an einem Pfad gegen einen definierten Vergleichswert.
* **Parameter**:
  * `path`: Der Pfad zum Feld.
  * `comp`: Vergleichsoperator (`CompareOperation`).
  * `value`: Der erwartete Wert (String, Zahl, Boolean, Array, Null).
  * `negate` (optional, Boolean): Wenn `true`, wird das Ergebnis des Vergleichs umgekehrt (Ungleichheit).
  * `result`: Schweregrad bei Regelverletzung.

#### Verfügbare Vergleichsoperatoren (`comp`)
* **`EQUALS`**: Exakte Übereinstimmung mit dem Wert (oder einem Element eines übergebenen Arrays).
* **`INCLUDES`**: Textsuche (case-insensitive), ob der Wert den Suchbegriff enthält.
* **`STARTS_WITH`**: Textsuche, ob der Wert mit dem Suchbegriff beginnt.
* **`GREATER_THAN`**: Prüft, ob der Wert größer als der Vergleichswert ist (unterstützt Zahlen, Datumsangaben und Datums-Strings).
* **`SMALLER_THAN`**: Prüft, ob der Wert kleiner als der Vergleichswert ist.
* **`IN`**: Prüft, ob der Wert in einem Array von erlaubten Werten enthalten ist.

### 3. Bedingte Regel (`type: "conditional"`)
Realisierte eine logische Implikation (**WENN** Bedingung A erfüllt ist, **DANN** muss auch Bedingung B erfüllt sein).
* **Parameter**:
  * `if`: Eine Bedingung oder ein Array von Bedingungen (vom Typ `required` oder `compare`).
  * `then`: Eine Bedingung oder ein Array von Bedingungen, die erfüllt sein müssen, wenn der `if`-Teil zutrifft.
  * `result`: Schweregrad bei Regelverletzung (wenn `if` wahr ist, aber `then` falsch).
* **Beispiel**: *Wenn* der Publikationstyp "Journalartikel" ist und der OA-Status "gold" ist, *dann* muss das Feld `invoices` (Rechnungen) gefüllt sein.

---

## 4. Pfad-Auflösung (Punkt-Notation)

Felder innerhalb des Objekts werden mithilfe einer Punkt-Notation (`path`) adressiert (z. B. `publisher.label` oder `invoices.cost_items.euro_value`).

### Array-Unpacking
Besitzt ein Pfad ein Array (z. B. mehrere Autoren unter `authors_inst` oder Rechnungen unter `invoices`), verhält sich die Auflösung wie folgt:
* **Automatische Iteration**: Wird ein Pfad wie `authors_inst.last_name` angegeben, prüft das System die Bedingung für **alle** Autoren im Array.
* **Index-Zugriff**: Über numerische Indizes kann gezielt auf ein bestimmtes Element im Array zugegriffen werden (z. B. `authors_inst.0.last_name` prüft nur den erstgenannten Autor der Institution).
