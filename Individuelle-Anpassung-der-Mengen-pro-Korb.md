_Dieser Anforderungsbeschrieb wurde in einem Austausch mit einer Solawi erstellt._

Die Mitglieder der solawis haben die Möglichkeit die vorgesehenen Mengen für ihren Korb auf dem Kundenportal anzupassen. Sollte die Gesamtmenge schlussendlich nicht verfügbar sein, kann die Planerin die gewünschten Mengen wiederum reduzieren.

* Es kann nur die Menge verändert werden.
* Die Menge kann natürlich auch auf 0 gesetzt werden.
* Es sollte eine Durchschnittsmenge errechnet werden und sichtbar sein. Diese hilft beim Eintragen der Wünsche.
* Die Menge wird weder begrenzt noch werden andere Regeln eingesetzt.
* Es ist möglich die Menge auf den Ursprungswert zurück zu setzen.
* Die Packlisten werden entsprechend der gewählten Mengen berechnet. Dies geschieht aber erst beim Übergang zum Status abgeschlossen.
* Es ist nicht möglich dem Korb zusätzliche Produkte hinzuzufügen.
* Die gewählten Mengen werden nicht in die Verrechnung weiter gezogen.
* Ein komplett auf 0 gesetzter Korb gilt nicht als reguläre Abwesenheit. Diese müsste vor dem Statuswechsel bekannt gegeben werden. (Nicht relevant für solawis.)
* Ist `Preise relevant` aktiv, werden auf dem Kundenportal auch die Preise angezeigt und berechnet. Dies hat aber keine Konsequenzen auf die Verrechnung! Die Anzeige kann mittels CSS selektiv unterbunden werden.

### Technische Umsetzung

* Sammdaten
   1. Abotyp: `Mengen pro Korb editierbar`, `Maximum Multiplier`
* Lieferplanungs Workflow 
   1. Es wird ein zusätzlicher Status `Kundenwunsch` eingeführt (Zwischen erstellt und Abgeschlossen). 
   2. Solange dieser aktiv ist, können die Mitglieder auf dem Kundenportal Änderungen vornehmen. (Kein Input Feld sondern Dropdown.)
   3. Beim Abschluss der Planung werden wie bisher die Auslieferungen und die Bestellungen (Einkaufsrechnungen) generiert.
* Individuelle Mengen
   1. Als Standard werden die geplanten Mengen des Vertriebs gesetzt.
   2. Die Mengen werden in einer neu zu erstellenden Entität bspw. `KorbPosition` gespeichert (pro Korb und Bestellposition aka Produkt)
   3. Die Preise werden ebenfalls errechnet und nachgetragen. Dies ist aber nur für die Verrechnung von Zusatzprodukten relevant.
   4. `KorbPosition` Einträge werden beim Wechsel in den Status `Kundenwunsch` für alle Körbe erstellt (entsprechend er `Lieferpositionen`) und das Flag `Standartwert` aktiviert (true). 
   5. Wird ein Wert vom Kunden oder dem Administrator verändert, wird das Flag `Standartwert` deaktiviert (false) und die neue Menge eingetragen.
   6. Wird ein Wert auf den Standard zurück gestellt, wird das Flag `Standartwert` wiederum aktiviert (true) und die Menge wird auf `None` gesetzt (als der `Lieferposition` entsprechend).
   7. Sollte im Status `Kundenwunsch` oder `Abgeschlossen` die Lieferplanung noch verändert weden (auch heute möglich), so werden die `KorbPosition` Einträge neu berechnet. Insbesondere werden:
      * Neue `KorbPosition` Einträge werden für zusätzliche `Lieferposition` erstellt.
      * Alle `KorbPosition` Einträge werden bei gelöschten `Lieferposition` entfernt.
      * Veränderte `KorbPosition` Einträge werden nicht angepasst.

* Durchschnittswerte
   1. Neues Feld `Lieferposition.Durchschnitt`
   2. Ein Dienst berechnet dieses Feld neu beim Abspeichern der neuen Werte und bei der Modifikation der Bestellposition.

* Admin-Übersicht
   1. Im Status `Abgeschlossen` kann aus der Lieferplanung eine neue Übersicht aufgerufen werden. Diese enthält eine Matrix aus Abo und Bestellposition je Vertrieb.
   2. Nebst dem Produkt erscheint im Spaltentitel auch die Summe der zu liefernden Produkte und der `Lieferposition.Durchschnitt`.
   2. Die Anzeige kann gesteuert werden:
      * Standard: Nur abgeänderte Abos werden angezeigt (hier aber alle Bestellpositionen)
      * Es können alle Abos angezeigt und auch verändert werden.
      * Abwesende Abos sind dann auch sichtbar, aber die Zeile ist nicht editierbar.
   3. nice to have: Die Hintergrundfarbe zeigt an ob mehr (rosa) oder weniger (hellblau) gewählt wurde.
   4. Wird die Ansicht gespeichert, werden alle alle `KorbPosition` Einträge aktualisiert.

* Bestellungen resp. Einkaufsrechnungen
   1. Beim Generieren der Einkaufsrechnungen und derer Positionen müssen die verfügbaren `KorbPosition` Einträge mit eingerechnet werden.
* Berichte
   1. Pro Depot muss eine Matrix aus Abo und Bestellposition generierbar sein.

#### Aufwandschätzung:

Diese beinhaltet jeweils die Arbeiten im UI und im Backend

| Arbeitspaket | Zeit (Tage) |
| ------ | ------ |
| Stammdaten: Konfiguration Abotypen | 0.5 |
| Datenmodell: Korbposition (CRUD), Durchschnitt auf Lieferposition nachführen | 2 |
| Lieferplanung: Zusätzliche Übersicht mit Matrix aller Körbe | 2 |
| Kundenportal: Möglichkeit zur Änderung des Korbinhalts | 1 |
| Workflow: Neuer Status einführen, Einkaufsrechnungen berechnen | 2 |
| Reports: Etiketten ergänzen, neuer Report für Matrix-Ansicht | 1 |
| Kommunikation, Organisation von Tests, Anpassungen | 1.5 |
| **TOTAL** | **10** |