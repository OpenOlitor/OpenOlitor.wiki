Status: In Erarbeitung

Inhaltsverzeichnis:

[Mehrsprachigkeit](https://github.com/OpenOlitor/OpenOlitor/wiki/Doku-globale-Bedienungselemente#mehrsprachigkeit)

[Frontend und Mitgliederportal](https://github.com/OpenOlitor/OpenOlitor/wiki/Doku-globale-Bedienungselemente#benutzeroberfl%C3%A4che-der-abonnentinnen-und-benutzeroberfl%C3%A4che-der-administratoren)

#### Mehrsprachigkeit

Für OpenOlitor gibt es derzeit ein deutsches, zwei französische und ein englisches Sprachfile. Die Nutzerinnen können OpenOlitor weiter sprachlich konfigurieren (Anpassung an sozialen Kontext, bspw. "TeilnehmerIn" statt "Kunde"). Dazu werden die im Code bereits markierten Begriffe oder Forumlierungen manuell angepasst (mittels neuem PO-File, Übersetzung mittels [Poedit](https://poedit.net)). Übersetzungen können auch auf der Crowdin-Plattform erstellt werden: https://crowdin.com/project/openolitor

#### Benutzeroberfläche der AbonnentInnen und Benutzeroberfläche der Administratoren

Die AdministratorInnen haben Zugang zum Administratoren-Front-End (zu sehen unter http://wwwtest.openolitor.ch). Die AbonnentInnen haben Zugang (Username, Passwort) zum AbonnentInnen-Front-End, auf dem die Daten des/der Teilnehmerin (KundIn) zu sehen sind und gewisse Daten (Adresse, Telefonnummer, Lieferadresse) verändert werden können. Ebenfalls verändert werden können allfällige Abwesenheiten, sofern die Initiative Abwesenheiten vorsieht. Neue Abonnements und Kündigungen können nur von den AdministratorInnen eingetragen werden. Beide Zugang können mit einer 2-Faktor-Authentifizierung versehen werden (diese Einstellung ist auf dem Test-System deaktiviert).

#### Reports

OpenOlitor kann auf unterschiedliche Weise Berichte ausgeben