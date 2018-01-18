# Admin
## Kunden
### Overview
- [ ] Alle Kunden sind in der Overview sichtbar (All the customers are visible in the Overview screen)
- [ ] Suche funktioniert ("Search" functionality works)
- [ ] Export funktioniert ("Export" functionality works )
- [ ] Kunde erstellen (customer creation)
- [ ] Report Kundenbrief erstellen (Customer report creation)
- [ ] Email versenden (Send email)
- [ ] Detail aufrufen (Detail overview)
### Detail
- [ ] Update funktioniert (update works)
- [ ] Ansprechpersonen hinzufügen, entfernen (Add a contact person)
- [ ] Lieferadresse abweichend -> Effekt in Heimlieferung, Postlieferung (delivery address deviation -> effect in home delivery and post delivery)
- [ ] Pendenzen erfassen, erledigen, löschen (save, complete, delete issues)
- [ ] Abo für Kunden erstellen, Vertriebe korrekt (Create subscriptions for customers)
- [ ] Liste der Rechnungen korrekt (Correct list of invoices) 
- [ ] Link für manuelle Rechnung erstellen funktioniert (Link for manual invoice creation works)
- [ ] Abo Vertrieb wechseln, -> Körbe für offene Lieferplanungen bzw. Lieferungen, existierende offene Körbe werden gelöscht

## Personen
### Overview
- [ ] Alle Personen sind in der Overview sichtbar (All persons are visible in the overview)
- [ ] Suche funktioniert ("Search" functionality works)
- [ ] Export funktioniert ("Export" functionality works)
- [ ] Email versenden (Send email)

## Abos
### Overview
- [ ] Alle Abos sind in der Overview sichtbar (all the abos are visible)
- [ ] Suche funktioniert ("Search" functionality works)
- [ ] Export funktioniert ("Export" functionality works )
- [ ] Rechnung (Anzahl Lieferungen/Bis Guthaben) für selektierte Abos erstellen (Invoice (number of deliveries / Up credit) for selected subscriptions)
- [ ] Email versenden (Send E-Mail)
- [ ] Detail aufrufen (View detail)
### Detail
- [ ] Update funktioniert, Laufzeit -> Effekt auf Lieferung (Update works, runtime -> effect on delivery)
- [ ] Löschen (delete)
- [ ] Guthaben anpassen -> Effekt auf Lieferung (Adjust credit -> Effect on delivery)
- [ ] Vertriebsart anpassen -> Effekt auf Lieferung (Change sales type -> Effect on delivery)
- [ ] Manuelle Rechnung erstellen Link funktioniert (Manual invoice creation link works)
- [ ] Abwesenheiten eintragen (Enter absences)
- [ ] Abwesenheiten löschen (Delete absences)

## Pendenzen
### Overview
- [ ] Alle Pendenzen sind in der Overview sichtbar
- [ ] Suche funktioniert ("Search" functionality works)

## Lieferplanung
### Overview
- [ ] Alle Lieferplanungen sind in der Overview sichtbar
- [ ] Suche funktioniert ("Search" functionality works)
- [ ] Export funktioniert ("Export" functionality works )
- [ ] Neue Lieferplanung generieren, Lieferungen, Counts, Körbe überprüfen
- [ ] Lieferplanungsbericht
- [ ] Detail aufrufen
### Detail
- [ ] Abotyp hinzufügen
- [ ] Abotyp entfernen
- [ ] Planung speichern
- [ ] Produzentenübersicht korrekt
- [ ] Lieferplanung löschen
- [ ] Lieferplanung abschliessen
- [ ] Lieferplanung editieren
- [ ] Bestellung an einzelne Lieferanten aus Produzentenübersicht
- [ ] Bestellung an alle Lieferanten
- [ ] Lieferplanung verrechnen
- [ ] Abrechnungen anzeigen
- [ ] Produkte und Abotyp Drag and Drop
- [ ] Depot/Tour/Post Auslieferungen anzeigen

If lieferplanung open:
- [x] If a subscription is created and it is active for the dates of the lieferplanung, the lieferplanung must plan this subscription
- [ ] If a subscription is deleted and it is active for the dates of the lieferplanung, the lieferplanung must delete this subscription
- [x] If a subscription that was inactive (out of lieferplanung dates) for the lieferplanung is modified to be active (in the lieferplanung dates), the lieferplanung must plan this subscription
- [x] If a subscription that was active (in the lieferplanung dates) for the lieferplanung is modified to be inactive (out of lieferplanung dates), the lieferplanung must delete this subscription
- [ ] If a new subscription type is created and a new subscription is created for the dates of the lieferplanung, the lieferplanung must plan this subscription
- [x] If an additional subscription is created and it is active for the dates of the lieferplanung, the lieferplanung must plan this additional subscription
- [x] If an additional subscription is deleted and it is was active for the dates of the lieferplanung, the lieferplanung must delete this additional subscription
- [x] If an additional subscription that was inactive(out of lieferplanung dates) for the lieferplanung is modified to be active(in the lieferplanung dates), the lieferplanung must plan this additional subscription
- [x] If an additional subscription that was active(in the lieferplanung dates) for the lieferplanung is modified to be inactive(out of lieferplanung dates), the lieferplanung must delete this additional subscription

## Abrechnungen
### Overview
- [ ] Alle Abrechnungen sind in der Overview sichtbar
- [ ] Suche funktioniert ("Search" functionality works)
- [ ] Export funktioniert ("Export" functionality works )
- [ ] Abrechnen
- [ ] Lieferantenbericht
### Detail
- [ ] Daten korrekt (data is correct)

## Depotauslieferungen
### Overview
- [ ] Alle Auslieferungen sind in der Overview sichtbar
- [ ] Suche funktioniert ("Search" functionality works)
- [ ] Export funktioniert ("Export" functionality works )
- [ ] Lieferschein drucken
- [ ] Lieferetiketten drucken
- [ ] Korbübersicht drucken
- [ ] Als Ausgelifert markieren -> Effekt auf Guthaben der betroffenen Abos, Korbstatus
### Detail
- [ ] Daten korrekt ()
- [ ] Lieferschein drucken
- [ ] Lieferetiketten drucken
- [ ] Korbübersicht drucken
- [ ] Als Ausgelifert markieren -> Effekt auf Guthaben der betroffenen Abos, Korbstatus

## Tourauslieferungen 
### Overview
- [ ] Alle Auslieferungen sind in der Overview sichtbar ( All deliveries are visible in the overview)
- [ ] Suche funktioniert ("Search" functionality works)
- [ ] Export funktioniert ("Export" functionality works)
- [ ] Lieferschein drucken (Print delivery note)
- [ ] Lieferetiketten drucken (Print delivery labels)
- [ ] Korbübersicht drucken (Print basket overview)
- [ ] Als Ausgelifert markieren -> Effekt auf Guthaben der betroffenen Abos, Korbstatus (Mark as Ausgelifert -> Effect on Credits of affected subscriptions, Korbstatus) 
### Detail
- [ ] Daten korrekt (Data is correct )
- [ ] Lieferschein drucken (Print delivery note)
- [ ] Lieferetiketten drucken (Print delivery labels)
- [ ] Korbübersicht drucken (Print basket overview)
- [ ] Als Ausgelifert markieren -> Effekt auf Guthaben der betroffenen Abos, Korbstatus (Mark as Ausgelifert -> Effect on Credits of affected subscriptions, Korbstatus)
- [ ] Position mittels Drag and Drop verändern (Tour delivery: Change position using drag and drop)

## Postauslieferungen
### Overview
- [ ] Alle Auslieferungen sind in der Overview sichtbar ( All deliveries are visible in the overview)
- [ ] Suche funktioniert ("Search" functionality works)
- [ ] Export funktioniert ("Export" functionality works)
- [ ] Lieferschein drucken (Print delivery note) Remark: if more than 1, it never finishes
- [ ] Lieferetiketten drucken (Print delivery labels)
- [ ] Korbübersicht drucken (Print basket overview)
- [ ] Als Ausgelifert markieren -> Effekt auf Guthaben der betroffenen Abos, Korbstatus (Mark as Ausgelifert -> Effect on Credits of affected subscriptions, Korbstatus) 
### Detail
- [ ] Daten korrekt (Data is correct )
- [ ] Lieferschein drucken (Print delivery note)
- [ ] Lieferetiketten drucken (Print delivery labels)
- [ ] Korbübersicht drucken (Print basket overview)
- [ ] Als Ausgelifert markieren -> Effekt auf Guthaben der betroffenen Abos, Korbstatus (Mark as Ausgelifert -> Effect on Credits of affected subscriptions, Korbstatus)

## Rechnungen
### Overview
- [ ] Alle Rechnungen sind in der Overview sichtbar
- [ ] Suche funktioniert ("Search" functionality works)
- [ ] Export funktioniert
- [ ] Rechnung erstellen
- [ ] Rechnungsdokumente erstellen
- [ ] Mahnungsdokumente erstellen
- [ ] Rechnungsdokumente herunterladen
- [ ] Mahnungsdokumente herunterladen
- [ ] Rechnung verschickt markieren
- [ ] Kundenliste anzeigen
- [ ] Rechnungen löschen
### Detail
- [ ] Daten korrekt (data is correct )
- [ ] Update funktioniert (update works)
- [ ] Statusdiagramm durchgehen und überprüfen -> Einfluss auf Guthaben der Abos
- [ ] Rechnungsdokument erstellen
- [ ] Mahnungsdokument erstellen

## Zahlungs-Imports
### Overview
- [ ] Alle Zahlungs-Imports sind in der Overview sichtbar
- [ ] Suche funktioniert ("Search" functionality works)
- [ ] Export funktioniert ("Export" functionality works )
- [ ] Datei importieren (ESR/camt.054)
### Detail
- [ ] Überprüfen der importierten Zahlungseingänge
- [ ] Automatisches erledigen von Eingängen überprüfen
- [ ] Manuelles erledigen von Eingängen überprüfen
- [ ] Bemerkung hinterlegen

## Depots
### Overview
- [ ] Alle Depots sind in der Overview sichtbar
- [ ] Suche funktioniert ("Search" functionality works)
- [ ] Depotbrief erstellen funktioniert
- [ ] Email an Kunden versenden funktioniert
### Detail
- [ ] Daten korrekt (data is correct)
- [ ] Update funktioniert -> Einfluss auf DepotlieferungAbo.depotName (update works)

## Touren
### Overview
- [ ] Alle Touren sind in der Overview sichtbar
- [ ] Suche funktioniert ("Search" functionality works)
- [ ] Email an Kunden versenden funktioniert
### Detail
- [ ] Daten korrekt (data is correct)
- [ ] Update funktioniert -> Einfluss auf Tourlieferung.tourName, HeimlieferungAbo.tourName (update works)
- [ ] Tourlieferungen lassen sich mittels Drag & Drop verändern -> Einfluss auf Tourlieferung.sort

## Abotypen
### Overview
- [ ] Alle Abotypen sind in der Overview sichtbar
- [ ] Suche funktioniert (Abotypen "Search" functionality works)
- [ ] fur abotypen Email an Kunden versenden funktioniert 
- [ ] Alle Zusatzabotypen sind in der Overview sichtbar
- [ ] Suche funktioniert (zusatzabotypen "Search" functionality works)
- [ ] fur zusatzabotypen Email an Kunden versenden funktioniert

### Detail abotypen
- [ ] Daten korrekt (data is correct)
- [ ] Update funktioniert -> Einfluss auf Ungeplante Lieferungen abotypBeschrieb, DepotlieferungAbo.abotypName, HeimlieferungAbo.abotypName, PostlieferungAbo.abotypName

### Detail zusatzabotypen
- [ ] Daten korrekt (data is correct)
- [ ] Update funktioniert 

#### Vertrieb
- [ ] Letzte Lieferung korrekt
- [ ] Update funktioniert -> Einfluss auf Lieferung(Offen, Ungeplant).vertriebBeschrieb, DepotlieferungAbo.vertriebBeschrieb, HeimlieferungAbo.vertriebBeschrieb, PostlieferungAbo.vertriebBeschrieb
- [ ] Lieferdaten erfassen, löschen -> Einfluss auf Lieferung create, delete

## Produzenten
### Overview
- [ ] Alle Produzenten sind in der Overview sichtbar
- [ ] Suche funktioniert ("Search" functionality works)
- [ ] Export funktioniert ("Export" functionality works )
- [ ] Produzent erstellen (customer creation)
- [ ] Report Produzentenbrief funktioniert

### Detail
- [ ] Daten korrekt (data is correct)
- [ ] Update funktioniert

## Produkte
### Overview
- [ ] Alle Produkte sind in der Overview sichtbar
- [ ] Suche funktioniert ("Search" functionality works)
- [ ] Export funktioniert ("Export" functionality works )
- [ ] Produkte können in-line erstellt werden
- [ ] Produkte können in-line editiert werden
- [ ] Produkte können in-line gelöscht werden

## Projekt
### Detail
- [ ] Daten korrekt (data is correct)
- [ ] Update funktioniert
#### Dateien
- [ ] Logo und Styles können hoch- und runtergeladen werden
#### Unterhalt
- [ ] Erfasste Nachrichten werden vor dem Login oder nach dem Login angezeigt
- [ ] Unterhaltsmodus blockiert das Login auf Kundenportal
#### Kontodaten
- [ ] Haben Einfluss auf neu erstellte Rechnungen und Rechnungsdokumente
#### Kundentypen
- [ ] Daten sind korrekt, inkl. Anzahl
- [ ] Neue Kundentypen können erfasst werden
- [ ] Updates haben Einfluss auf Kunde.kundenTypen
#### Produktekategorien
- [ ] Produktekategorien könenn erfasst werden
- [ ] Update funktioniert

## Vorlagen
- [ ] Definierte Vorlagen können überschrieben bzw. verändert werden
- [ ] Vorlagen können heruntergeladen werden
