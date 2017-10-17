Die Release Notes werden hier zentral über alle OpenOlitor Projekt hinweg geführt.
Die Versionsnummer von OpenOlitor setzt sich folgendermassen zusammen:

`[Hauptversion].[Ausbaustufe].[Fix]`

Hauptversion und Ausbaustufe sind jeweils über alle Haupt-Projekte hinweg die selben. Es sind dies die folgenden:
* [OpenOlitor-Server](https://github.com/OpenOlitor/openolitor-server)
* [OpenOlitor-Client-Adminportal](https://github.com/OpenOlitor/openolitor-client-admin)
* [OpenOlitor-Client-Kundenportal](https://github.com/OpenOlitor/openolitor-client-kundenportal)

Fixes können auch nur auf einem Projekt nachgereicht werden. Die aktuelle Version von Frontend und Backend kann in der unteren rechten Ecke der Applikation eingesehen werden.

![Version Info at the bottom right](https://raw.githubusercontent.com/OpenOlitor/OpenOlitor/prod/images/release-notes/v2.0.x/version-info.png)

# Version 2.0.x (Oktober 2017)
Die erste Ausbaustufe der zweiten Hauptversion beinhaltet folgende Erweiterungen und Anpassungen:

## Rechnungspositionen
Damit komplexere Angebote optimal abgerechnet werden können, haben wir Rechnungspositionen eingefügt. Erstellte Rechnungspositionen können per Kunde zusammen gefasst und Rechnungen generiert werden.

![Wizard zum Erstellen von Rechnungspositionen für Abos](https://raw.githubusercontent.com/OpenOlitor/OpenOlitor/prod/images/release-notes/v2.0.x/rechnungspositionen.png)

## Zusatzabos
Neu können an ein bestehendes Abo Zusatzabos angehängt werden. Die Lieferdaten werden vom Hauptabo übernommen und in der Auslieferung erscheinen diese als Zusatz zum Hauptabo.

![Zusatzabo in der LIeferplanung](https://raw.githubusercontent.com/OpenOlitor/OpenOlitor/prod/images/release-notes/v2.0.x/zusatzabo.png)

## Auswertungen
Da jede Initiative andere Anforderungen an die notwendigen Datenauswertungen hat, wurde eine generische Auswertungsmöglichkeit geschaffen. Die Erfassung von Auswertungen bedingt Datenbank-Wissen. Die einmal erfassten SQL-Abfragen können dann anschliessend einfach ausgeführt und die zusammen getragenen Daten exportiert werden.

![Praktisch beliebige Auswertungen können erstellt werden](https://raw.githubusercontent.com/OpenOlitor/OpenOlitor/prod/images/release-notes/v2.0.x/auswertungen.png)

## UX Überarbeitung
Aufgrund der gesammelten Erfahrungen der letzten Monate wurde das Backend hinsichtlich einer optimalen Nutzung angepasst. Dabei wurde die Menüstruktur überarbeitet, die Anzeige der Detail- und Wizard-Elemente verändert sowie viele weitere Detailanpassungen vorgenommen.
Zudem wurde ein Dashboard eingefügt, welches einige wichtige Informationen zusammenfasst und den Admins als erste Seite zur Verfügung steht.

![Ein Teil der neuen Menüstruktur](https://raw.githubusercontent.com/OpenOlitor/OpenOlitor/prod/images/release-notes/v2.0.x/restructured-menu.png)

## Architektur
Die Software-Architektur wurde insbesondere auf Seiten der Datenhaltung etwas überarbeitet und einige eingesetzte Bibliotheken aktualisiert.

# Version 1.0.x (Herbst 2016)
Die erste Version von OpenOlitor wurde im Herbst 2016 veröffentlicht und bis Sommer 2017 ergänzt und verbessert. Folgende Module sind darin enthalten:

* Kunden und Personenverwaltung
* Abotypen, Depot, Touren, Produkte und weitere Stammdatenerfassung
* Lieferplanung mit Korbzusammenstellung und Generierung der Lieferanten-Bestellungen
* Auslieferungs-Management
* Rechnungsstellung und Kontierung
* Generierung verschiedener Briefe und Etiketten