_Dieser Anforderungsbeschrieb wurde in einem Austausch mit einer Solawi erstellt._

Wir hatten bereits früher überlegt, wie Zusatzbestellungen abgedeckt werden könnten. Viele der Elemente sind sehr ähnlich. Kurz zusammengefasst, könnte eine Zusatzbestellung mit dem [vorliegenden Konzept](https://github.com/OpenOlitor/OpenOlitor/wiki/Anforderung:-Individuelle-Anpassung-der-Mengen-pro-Korb) wie folgt abgedeckt werden:

1. Es wird ein (Zusatz-)Abotyp `Zusatzbestellung` erstellt.
2. Dieser wird allen Kunden resp. Abos hinzugefügt.
3. In einer beliebigen Lieferplanung können nun zur Verfügung stehende Produkte hinzugefügt werden; Menge 0
4. Die Mitglieder können nun, falls gewünscht, die Mengen verändern.
5. Die bestellten Produkte erscheinen auf den Packlisten und den Einkaufsrechnungen.

Folgendes fehlt hier aber weiterhin, könnte aber wie folgt einfach umgesetzt werden:

Variante 1:

* Verrechnung der bezogenen Produkte, Vorauskasse, etc.
  1. Verrechnung über die Auswertungen (Erstellen von Rechnungspositionen allerdings auch noch nicht möglich)

Variante 2:

  1. Flags auf `Abotyp.postpay` / `KorbPosition.verrechnet` 
  2. Overview über alle (veränderten) KorbPositionen mit einer entsprechenden Aktion zur Erstellung von Rechnungspositionen aller ausgelieferter Produkte.
  2. `Rechnungsposition.KorbpositionId` hinzufügen und mitführen.
  3. Wenn eine Rechnungsposition gelöscht wird, setzen wir `KorbPosition.verrechnet` auf `false`.

Die zweite Variante ist klar zu bevorzugen.

#### Aufwandschätzung:

Diese beinhaltet jeweils die Arbeiten im UI und im Backend für die zweite Variante.

| Arbeitspaket | Zeit (Tage) |
| ------ | ------ |
| Datenmodell | 0.5 |
| Zusatzbestellungs-Übersicht mit Möglichkeit des Erstellens von Rechnungspositionen | 1 |
| Kommunikation, Organisation von Tests, Anpassungen | 0.5 |
| **TOTAL** | **2** |

Nicht Teil der Aufwandschätzungen ist folgende Funktionalität:

* Begrenzung anhand von maximal zur Verfügung stehenden Mengen
  1. Zusätzliches Feld in der Lieferplanung (Platzproblem lösen mittels angepasster UI)
* Pre-Pay: Geld-Saldo pro Kunde (im Gegensatz zu Liefer-Saldo pro Abo)
  1. Mittels einem Saldo könnten Zusatzbestellungen direkt abgerechnet werden
  2. Abgrenzung von Jahres-Abos müssten genauer durchdacht werden
