Dieser Ablauf beschreibt das Hinzufügen eines zusätzlichen Mandanten auf einer bestehenden Cloudfoundry Umgebung. Diese Dokumentation bezieht sich konkret auf die von Swisscom angebotene Plattform, kann aber problemlos auf andere Cloudfoundry Angebote übernommen werden.

### Infos

Folgende Informationen werden benötigt um den Ablauf erfolgreich abschliessen zu können:

* Die gewünschte Sub-Domain, auf welcher OpenOlitor schlussendlich bereitstehen soll. Bspw. projektX.openolitor.ch
* Die Angaben zum Mail-Account
  * Mail-Server bspw. mail.provider.cc
  * Zu nutzende Mail-Adresse bspw. oo@projektX.ch
  * Benutzername und Passwort
* Die Angaben der Bank zu den ESR-Zahlungen:
  * Identifikationsnummer
  * Referenznummer-Prefix (falls notwendig)

### Ablauf

Falls mehrere Umgebungen vorhanden sind (Prod, Test-Prod, ...) muss dieser Ablauf mehrmals durchgeführt werden! Die mit CF: versehenen Schitte beziehen sich auf die [Swisscom Dev-Console](https://console.developer.swisscom.com).

1. Zusätzlich bereitzustellende Komponenten auf der Cloundfoundry-Umgebung erstellen:
  1.1. CF: App: Staticfile für Web-Komponente (64MB RAM)
  1.2. CF: Service: MariaDB klein
2. Konfiguration der Web-Komponente
  2.1. CF: Name entsprechend des Patterns
  2.2. CF: Zusätzlicher Route einfügen bspw. projektX.openolitor.ch
  2.3. Subdomain als CNAME in DNS eintragen, bspw. projektX.openolitor.ch -> openolitor-client-projektX.scapp.io 
  2.4. CF: Zusätzlicher Route mit SSL-Zertifikat versehen
3. Konfiguration der DB
  3.1. CF: Name entsprechend des Patterns
  3.2. CF: Service-Key erstellen (Name entsprechend des Patterns)
  3.1. CF: OpenOlitor-Server Applikation an DB anbinden
4. OO-SERVICES Eintrag auf OpenOlitor-Server Konfiguration anpassen [1]
  4.1. Buchhaltung: Teilnehmernummer und Referenznummer-Prefix eintragen
  4.2. SMTP: E-Mail Einstellungen eintragen
  4.3. Security: Definieren ob Second-Factor grunsätzlich aktiv ist oder nicht
  4.4. CF: OO-SERVICES Eintrag auf OpenOlitor-Server anpassen
5. Server-Konfiguration anpassen (openolitor-server-[env].conf auf dem Server Projekt)
  5.1. Mandanten-Eintrag machen, bspw. projektx
  5.2. Neue Konfiguration-Abschnitt einfügen und ensprechend anpassen (Sub-Domain, mariadb-object, smtp-object)
  5.3. Konfiguration publizieren (git oder anders)
6. Client-Konfiguration anpassen (openolitor-server-[env].conf auf dem Server Projekt)
  6.1. Gruntfile.js auf openolitor-client-kundenportal anpassen: API_URL_CONFIG einfügen
  6.2. Gruntfile.js auf openolitor-client-admin anpassen: API_URL_CONFIG einfügen
  5.3. Konfigurationen publizieren (git oder anders)
7. Allfällige CI-Umgebungen anpassen (Spezifisch pro Betriebsumgebung) 
8. Server und Client neu installieren
  8.1 Server neu installieren (von Hand oder mit Hilfe der CI-Umgebung)
  8.1 Client(s) neu installieren (von Hand oder mit Hilfe der CI-Umgebung)

[1] Es ist sinnvoll diese Angaben zentral (versioniert) abzulegen.