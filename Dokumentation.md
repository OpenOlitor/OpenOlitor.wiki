# Diese Dokumentation ist derzeit in Erarbeitung (keine definitive Version)

# Einleitung

### Prägendes Element: Das Abonnement

OpenOlitor ist eine Administrations-Plattform für Initiativen der regionalen Vertragslandwirtschaft, RVL, die in der Romandie agriculture contractuelle de proximité, ACP, genannt wird. OpenOlitor eignet sich auch für weitere Formen der Vermarktung von landwirtschaftlichen Produktion in Abonnements-Form. Das Abonnement für den Bezug von Nahrungsmitteln prägt die Software. OpenOlitor bildet zur Zeit keine Shop-Funktionen ab.

### Kein Modell-Charakter 

OpenOlitor ist nicht auf eine spezifische Form der regionalen Vertragslandwirtschaft ausgerichtet, sondern bildet verschiedene RVL-Formen administrativ ab:

* Verein oder andere Organisationform, der/die mit ProduzentInnen (bestehende Betriebe) und KonsumentInnen Verträge abschliesst.
* Verein oder andere Organisationsform, der /die selbst eine Produktion von Lebensmitteln betreibt und mit KonsumentInnen Verträge über den Bezug von Lebensmitteln in Abonnementsform abschliesst.
* Betrieb (bspw. Einzelunternehmen), der selbst eine Produktion von Lebensmitteln betreibt und mit KonsumentInnen Verträge über den Bezug von Lebensmitteln in Abonnementsform abschliesst.
* usw.

OpenOlitor kann für die verschiedenen Formen von Initiativen der regionalen Vertragslandwirtschaft (oder Direktvermarktung im Abonnementssystem) konfiguriert werden: Es kann mit oder ohne Abwesenheiten-Funktion gearbeitet werden, die Abotypen können frei gestaltet werden (Jahresabos, Abos pro Saison, etc.). Es kann zwischen Depotsystem und Liefertouren (Hauslieferungen) ausgewählt werden, diese beiden Lieferungsvarianten können auch kombiniert werden (bis auf Stufe Abotyp). Eine Initiative kann von OpenOlitor neben den Stammdaten auch nur einzelne Module verwenden.

### Soziales Leben rund um eine Initiative abbilden

Obwohl das Abonnement im Zentrum steht, kann mit OpenOlitor das ganze soziale Umfeld einer Initiative abgebildet werden (also nicht nur AbonnentInnen, sondern auch GönnerInnen, Genossenschaftsmitglieder, etc.).

# Projekteinstellungen, Stammdaten und Module

### Projekteinstellungen

Bei den Projekteinstellungen (unter "Einstellungen" in der Navigation links) werden einerseits **Stammdaten zum Projekt** bzw. zur Initiative, die das Tool benutzt, eingeben. Die Stammdaten zum Projekt umfassen Bezeichnung und Adresse ebenso wie Angaben zur verwendeten Währung und zu Start und Ende eines Geschäftsjahres (bspw. Geschäftsjahr des Vereins, der Genossenschaft, des Einzelunternehmens, welche das Tool führt). Bei den Stammdaten kann auch das Logo der Initiative hochgeladen werden.

Weiter sind in den Projekteinstellungen eine **Konfiguration** enthalten. Dort kann zum einen festgelegt werden, ob die Preise von Produkten im Tool eine Rolle spielen sollen oder nicht. Wenn mit Produktpreisen gearbeitet wird, kann zusätzlich festgelegt werden, ob diese Preise in der Produkteliste fix hinterlegt werden (und damit auch in der Korbplanung so übernommen werden) oder ob die Preise editierbar sein sollen. Fixe Preise sind in RVL-Initiativen verbreitet, es gibt aber auch Formen der Vertragslandwirtschaft oder der DIrektvermarktung im Abosystem, wo Tages-, Wochen- oder Monatspreise zum Einsatz kommen. Im Rahmen der weiteren Entwicklung von OpenOlitor besteht die Möglichkeit, veröffentlichte Preislisten zu importieren, damit wechselnde Preis nicht vollständig manuell eingegeben werden müssen. Ebenfalls in den Projekteinstellungen wird festgelegt, ob Email-Adressen von Teilnehmern (Kunden) obligatorische Felder sind oder nicht. In der Konfiguration können zusätzlich Eigenschaften (Flags) konfiguriert werden, die den einzelnen Teilnehmer zugeordnet werden können (einfache oder mehrfache Zuteilung). Hat eine Initiative beispielsweise die Flags "Abonnentin", "Gönnerin", "Interessierte" und "Genossenschafterin" definiert, können diese den einzelnen Teilnehmerinnen zugeordnet werden, was ein späteres Filtern, beispielsweise für die Erstellung von Serienbriefen oder Serienmails für einzelne der Gruppen, die durch Flags definiert wurden, aus OpenOlitor ermöglicht.

### Stammdaten

In den Stammdaten werden Depots und Touren, Abotypen, ProduzentInnen und Produkte erfasst. Nicht zu den Stammdaten gehören die TeilnehmerInnen (Kunden).

Bei den **Stammdaten Depot** können beliebig viele Depots eingerichtet werden. Die **Basisdaten** der einzelnen Depot enthalten die Anschrift (Bezeichnung, Adresse, PLZ und Ort) sowie ein Kurzzeichen (für Etiketten und andere Anwendungszwecke, bei denen nicht die volle Bezeichnung des Depots sichtbar gemacht werden soll) und die Information, ob das Depot überhaupt aktiv ist. Ein nicht aktives Depot kann bei der Einrichtung von Abotypen (und folglich auch bei der Erstellung von Abonnements) nicht oder nicht mehr angewählt werden. Depots, die nicht mehr verwendet werden, werden nicht gelöscht, sondern nur auf inaktiv gesetzt. Bei den **Zusatzdaten** der Depots kann festgelegt werden, ob eine Maximalzahl von Körben für das Depot besteht (falls ja, kann in diesem Feld eine Zahl eingegeben werden). Ebenso kann ein Farbcode pro Depot hinterlegt werden. Das bewährt sich bei der Verteilung: Mit Etiketten in unterschiedlichen Depot-Farben kann einfach visuell kontrolliert werden, ob nicht versehentlich ein Korb im falschen Depot ausgeladen wurde. Ebenfalls in den Zusatzinformationen können die Öffnungszeiten des Depots hinterlegt werden. In den **Kontodaten** wird die Bankverbindung des Depots hinterlegt, falls Zahlungen an Depots ausgeführt werden sollen. Weiter ist zu jedem Depot eine **Ansprechperson** erforderlich: Dies ist die Person, die seitens der Depotstelle den Kontakt zur Initiative pflegt. Die **verantwortliche Person** ist die Person, die sich seitens der Initiative um diese Depotstelle kümmert und mit der Ansprechperson der Depotstelle Kontakte pflegt.

Bei den **Stammdaten Touren** werden die einzelnen Liefertouren festgehalten. Weil bei der Hauslieferung die Wohnadresse und die Lieferadresse abweichen kann, kann bei der Erfassung von AbonnentInnen neben der Wohnadresse auch eine allenfalls abweichende Lieferadresse erfasst werden, siehe Beschreibung zu TeilnehmerInnen (Kunden).

Bei den **Stammdaten Abotypen** werden bei den **Basisdaten** die Bezeichnung des Abotyps festgelegt (bspw. Gross Vegi) und eine Beschreibung des jeweiligen Abotyps. Es wird zudem festgelegt, wann dieser Abotyp **zeitlich aktiv** ist. Ein Abotyp kann über längere Zeit verfügbar sein (bspw. Jahresabo Klein Vegi mit Aktivzeit über mehrere Jahre) oder auch nur kurz (Abonnement für frischen Most, verfügbar während 4 Wochen). Ist ein Abotyp aktiv, kann ein solches Abonnement einem Abonnenten (Teilnehmer, Kunde) zugeordnet werden. Zusätzlich wird der **Lieferrhythmus** festgelegt: Wöchentlich, monatlich, zweiwöchtentlich oder unregelmässig. Die regelmässigen Lieferrhytmen werden hier festgelegt, damit bei der Erstellung der Lieferdaten automatische Lieferdatenberechnungen vorgeschlagen werden können. Wird unregelmässig gewählt, müssen die Lieferdaten vollständig manuell angelegt werden. Der ebenfalls in den Stammdaten Abotypen festgehaltene **Preis** entspricht dem Verkaufspreis des jeweiligen Abotyps (inkl. eine allfällige MWST). Bei der **Laufzeit** geht es einerseits darum, die Abwesenheiten und andererseits die Erneuerung von Abo steuern zu können. In der Laufzeit unbeschränkte Abotypen erneuern sich automatisch, sofern sie nicht gekündigt werden. In der Laufzeit begrenzte Abotypen (begrenzt nach Anzahl Monate oder Anzahl Lieferungen) muss für die Vertragserneuerung aktiv erneuert werden. Bei der Begrenzung nach Anzahl Lieferungen, besteht die Möglichkeiten, Abwesenheiten einzugeben (also Lieferungen auszusetzen), und zwar so, dass die ausgesetzten Lieferungen das Abonnement jeweils um eine Lieferung verlängern. Mit dem **Saldo-Mindestbestand** kann den in den Stammdaten "Abotypen" festgelegt werden, um wieviel Lieferung der Abonnent im Vergleich zu den Zahlungen im Rückstand ist. Dies erlaubt einerseits eine Inkassokontrolle und automatische Einstellung von Lieferungen, wenn der Saldo-Minestbestand überschritten wird, andererseits können so auch Schlussabrechnungen für zuviel bezogene Körbe erstellt werden (bspw. wenn ein Jahresabo über 52 Kalenderwochen nur 48 Lieferungen enthält, und die vier Körbe abbestellt oder bezogen werden können).


***
# Glossar