# Übersichtsseite
Die Übersichtsseite bietet eine visuelle Zusammenfassung des gesamten Publikationsdatenbestands über alle erfassten Jahre hinweg.

## Visualisierungen [1]
Es werden drei verschiedene eCharts-Diagramme untereinander dargestellt:
1. **Anzahl Publikationen nach Jahr**: Ein Säulendiagramm, das das absolute Publikationsvolumen pro Erscheinungsjahr zeigt. Falls Hervorhebungen (Highlights) aktiv sind, werden diese als dunkle Teilsegmente innerhalb der Säulen dargestellt [1].
2. **Anteil Publikationen nach Jahr und OA-Kategorie**: Ein gestapeltes Säulendiagramm (Prozent/Absolutwert), das die Verteilung der Open-Access-Kategorien (Green, Gold, Diamond, Bronze, Hybrid, Closed bzw. Unbekannt) über die Jahre veranschaulicht.
3. **Anteil Publikationen nach Jahr und Publikationsart**: Ein gestapeltes Säulendiagramm, das die Zusammensetzung der Publikationsarten (z. B. Zeitschriftenartikel, Bücher, etc.) über die Jahre hinweg zeigt.

![image](https://github.com/ovgu-ubit/output/assets/106057750/48a8b59d-311f-4da4-b5b6-5cbb805d545d)

## Bedienung & Interaktion
* **Jahresansicht öffnen**: Ein Klick auf eine Säule oder ein Säulensegment eines bestimmten Jahres in einem der Diagramme öffnet direkt die detaillierte Jahresansicht für dieses Publikationsjahr.
* **Tooltips**: Beim Bewegen des Mauszeigers über die Segmente der Diagramme werden Tooltips mit genauen Fallzahlen und Prozentanteilen eingeblendet.
* **Als Bild speichern**: Jedes Diagramm besitzt oben rechts in der Toolbox ein Kamera-Symbol, mit dem das Diagramm als PNG-Bild exportiert und heruntergeladen werden kann.

## Filter und Highlights
Die Berechnungen können über zwei einklappbare Panels im oberen Bereich angepasst werden:

### Filter [2]
Filter schränken die Datenbasis ein. Es werden nur Publikationen berücksichtigt, die alle ausgewählten Bedingungen erfüllen:
* **corresponding?** (Checkbox)
* **nur gesperrte Publikationen anzeigen?** (Checkbox)
* **Institut** (Texteingabe mit Autovervollständigung)
* **Verlag** (Texteingabe mit Autovervollständigung)
* **Vertrag** (Texteingabe mit Autovervollständigung)
* **OA-Kategorie** (Dropdown-Auswahl)
* **Publikationstyp** (Dropdown-Auswahl)

### Highlight [3]
Hervorhebungen heben eine Teilmenge der gefilterten Daten farblich (dunkelgrau) in den Säulen der Publikationsanzahl hervor, ohne die Gesamtzahl zu reduzieren:
* Die Einstellungsoptionen entsprechen exakt denen des Filters (corresponding?, locked?, Institut, Verlag, Vertrag, OA-Kategorie, Publikationstyp). [1]

![image](https://github.com/ovgu-ubit/output/assets/106057750/23bfa716-e86c-45d2-9a43-ec64fe937312)

* **Aktualisieren**: Wendet die gewählten Filter-/Highlight-Optionen auf alle Diagramme an. [2]
* **Zurücksetzen**: Setzt alle Formularfelder des jeweiligen Panels zurück. (Ein anschließender Klick auf "Aktualisieren" lädt wieder die ungefilterten Daten). [3]

---

# Jahresansicht
Die Jahresansicht schlüsselt die Publikationsdaten eines spezifischen Jahres anhand verschiedener Kriterien auf.

## Metrik und Visualisierungsmodus
* **Metrik-Wechsel (Anzahl vs. Kosten)**: Oben links kann über einen Button zwischen der **Anzahl** der Publikationen und den **Kosten** gewechselt werden ("Zu Kosten wechseln" bzw. "Zu Anzahl wechseln").
  * Bei Aktivierung der Kostenmetrik werden die Diagramme auf Basis der Netto-Rechnungsbeträge berechnet. Werte werden mit der Einheit **€** versehen.
* **Visualisierungsmodus (Pie vs. Treemap)**: Oben rechts lässt sich die Darstellung für alle strukturierenden Diagramme zwischen einem **Kreisdiagramm (Pie)** und einer Kachelkarte (**Treemap**) umschalten.

![image](https://github.com/ovgu-ubit/output/assets/106057750/33ba8f55-efe4-4b8a-a9f0-7dd170816c83)

## Dargestellte Diagramme
Die Jahresansicht rendert standardmäßig 8 Diagramme parallel:
1. **Anteil gesperrt**: Verteilung gesperrter vs. nicht gesperrter Publikationen.
2. **Anteil Corresponding**: Anteil der corresponding Publikationen (finanzielle Verantwortung der Einrichtung).
3. **Anteil Institute (corresponding)**: Aufteilung der Publikationen auf die Institute der corresponding Autor*innen.
4. **Anteil OA-Kategorien**: Farbkodierte Verteilung der Open-Access-Status (z. B. Gold, Green, Hybrid, etc.).
5. **Anteil Verlage**: Verteilung über die beteiligten Verlage.
6. **Anteil Publikationsarten**: Verteilung nach Publikationsart (z. B. Journal-Artikel, Konferenzband, etc.).
7. **Anteil Verträge**: Zuordnung der Publikationen zu den jeweiligen Verlagsverträgen.
8. **Anteil Kostenstellen**: Zuordnung zu den internen Kostenstellen (nur bei Kosten-Ansicht relevant).

## Interaktives Filtern im Diagramm
Diagramme können direkt als interaktive Filter genutzt werden, um tiefergehende Analysen durchzuführen (Drill-Down):
* **Positiv-Filter (Einschluss)**: Ein normaler **Links-Klick** auf ein Tortenstück (Pie-Modus) oder eine Kachel (Treemap-Modus) filtert die gesamte Jahresansicht auf diese Entität herunter.
* **Negativ-Filter (Ausschluss)**: 
  * Ein **Rechts-Klick** (Kontextmenü) auf ein Tortenstück oder eine Kachel schließt diese Entität aus den gesamten Jahresstatistiken aus.
  * Im Pie-Modus führt auch ein **Klick auf einen Eintrag in der Legende** (wodurch das Segment ausgeblendet wird) zum Ausschluss dieser Entität.

## Aktive Filter verwalten
* Die aktiven Filter werden in einer Box ("Filter aktiv") im oberen Bereich als Chips angezeigt.
* Negativ-Filter (Ausschlüsse) werden durch ein vorangestelltes Ausrufezeichen gekennzeichnet (z. B. `Verlag: !Springer`).
* Jeder Filter-Chip besitzt ein Lösch-Symbol (`x`), über das er einzeln entfernt werden kann.
* Mit dem Button **"Alle Filter zurücksetzen"** können alle angewendeten Filter der Jahresansicht mit einem Klick gelöscht werden.

![image](https://github.com/ovgu-ubit/output/assets/106057750/6a7a3194-25d9-41f7-b28b-c1428d15d4bb)
