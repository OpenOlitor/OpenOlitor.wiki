Status: In Erarbeitung

Inhaltsverzeichnis:

[Neue Teilnehmerin/Kunde anlegen](https://github.com/OpenOlitor/OpenOlitor/wiki/Doku-nach-Abl%C3%A4ufen-und-Funktionen#ablauf-neuer-kunde-anlegen)

[Abotyp einem Teilnehmer/Kunden zuordnen](https://github.com/OpenOlitor/OpenOlitor/wiki/Doku-nach-Abl%C3%A4ufen-und-Funktionen#ablauf-abotyp-einem-kunden-zuordnen)

## Ablauf "neuer Kunde anlegen"

#### Welche Konfigurationen wirken sich hier wie aus?
* Wurde die Eingabe einer Emailadresse in den "Einstellungen Projekt" als obligatorisch erklärt?
* Wurde die Kundentypen in den "Einstellungen Projekt" bereits festgelegt?

#### Welche Daten müssen vorhanden sein, damit dieser Ablauf funktioniert?
Die Eingabe von Kundendaten ist möglich, sobald die Instanz aufgesetzt wurde. Die Zuordnung von Abonnements zu Kunden ist jedoch erst möglich, wenn Abotypen definiert wurden.

#### Beschreibung Ablauf
* Auf Feld "Kunde erstellen" klicken.
* Eingabe der Daten
* Sobald mehr als 1 Ansprechpartner erfasst wurde, wird das zusätzliche Feld Bezeichnung aufgeführt, dieses dann auch ausfüllen. Das Feld Bezeichnung wird in Serienbriefen als Anschrift verwendet, also muss es so formuliert sein, dass die Post an diese Anschrift zustellen kann (falls Briefe per Post verschickt werden).
* Lieferadresse nur ausfüllen, wenn Hauslieferung oder Postlieferung stattfindet.
* Kundentyp-Kategorie(n) auswählen
* Auf Feld "Kunde erstellen" klicken

#### Wirkung
* Kunde ist erstellt
* Es können Abonnements diesem Kunden zugeordnet werden
* Für diesen Kunden können Pendenzen erfasst werden 

#### nächste Schritte
* Abonnement zuordnen
* Email an diesen Teilnehmer/Kunden senden

#### Tipps und Tricks
* Bei Aufsetzen von OpenOlitor lohnt es sich, das LibreOffice-Worksheet zu verwenden und die Datenbereinigung vorher zu erledigen. Derzeit gibt es noch keine automatisierte Upload/Importfunktion. Mehr Infos dazu deshalb per Mail an info@openolitor.ch erfragen.


## Ablauf "Abotyp einem Kunden zuordnen"

#### Welche Konfigurationen wirken sich hier wie aus?
* ---

#### Welche Daten müssen vorhanden sein, damit dieser Ablauf funktioniert?
* Aktive Abotypen inkl. Vertriebe und Vertriebsarten
* Kundendaten

#### Beschreibung Ablauf
* Kundendetail-Ansicht öffnen
* Unter Abschnitt "Abos" den Knopf "Neues Abo" anklicken.
* Abotyp unter den vorhandenen Abotypen auswählen
* Vertrieb unter den für diesen Abotypen vorhanden Vetrieben auswählen
* Vertriebsart unter den für diesen Vertrieb vorhandenen Vertriebsarten auswählen
* Startdatum eingeben (Startdatum eines Abos = 1. Liefertag)
* Speichern-Knopf drücken
* Wenn das Datum in der Zukunft liegt, wird das Abo bis zur Starttag als inaktiv angezeigt, es wird aber auf dieses Startdatum hin in der Lieferplanung geplant.

#### Wirkung
* Das Abo wurde dem Kunden zugeordnet.
* Falls für dieses Datum eine Lieferplanung erstellt wird und auch das Mindestguthaben-Saldo für diesen Kunden erreicht wird, wird dieser Korb in die entsprechende Lieferplanung integriert.

#### nächste Schritte
* Lieferplanung erstellen
* manuelle Rechnung für das Abonnement erstellen
* batchweise Rechnungen für mehrere Abonnemente erstellen
* Abonnenent beenden
* Vertrieb ändern
* Abwesenheit eintragen
* Guthaben anpassen

#### Tipps und Tricks
* Abos können nur gelöscht werden, solange sie inaktiv sind. Ist ein Abonnement einmal gestartet, kann es nur noch beendet werden.
* Bestehende Abos können nicht in eine anderen Abotyp "mutiert" werden. Bei Abowechsel muss immer das alte Abo abgeschlossen und das neue Abo neu eröffnet werden.

## Ablauf "Muster"

#### Welche Konfigurationen wirken sich hier wie aus?
* XXX

#### Welche Daten müssen vorhanden sein, damit dieser Ablauf funktioniert?
XXX

#### Beschreibung Ablauf
* XXX

#### Wirkung
* XXX

#### nächste Schritte
* XXX

#### Tipps und Tricks
* XXX