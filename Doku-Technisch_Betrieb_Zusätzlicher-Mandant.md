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
  * CF: App: Staticfile für Web-Komponente (64MB RAM)
  * CF: Service: MariaDB klein
2. Konfiguration der Web-Komponente
  * CF: Name entsprechend des Patterns
  * CF: Zusätzlicher Route einfügen bspw. projektX.openolitor.ch
  * Subdomain als CNAME in DNS eintragen, bspw. projektX.openolitor.ch -> openolitor-client-projektX.scapp.io 
  * CF: Zusätzlicher Route mit SSL-Zertifikat versehen
3. Konfiguration der DB
  * CF: Name entsprechend des Patterns
  * CF: Service-Key erstellen (Name entsprechend des Patterns)
  * CF: OpenOlitor-Server Applikation an DB anbinden
4. OO-SERVICES Eintrag auf OpenOlitor-Server Konfiguration anpassen <sup>1</sup>
  * Buchhaltung: Teilnehmernummer und Referenznummer-Prefix eintragen
  * SMTP: E-Mail Einstellungen eintragen
  * Security: Definieren ob Second-Factor grunsätzlich aktiv ist oder nicht
  * CF: OO-SERVICES Eintrag auf OpenOlitor-Server anpassen
5. Server-Konfiguration anpassen (openolitor-server-[env].conf auf dem Server Projekt)
  * Mandanten-Eintrag machen, bspw. projektx
  * Neue Konfiguration-Abschnitt einfügen und ensprechend anpassen (Sub-Domain, mariadb-object, smtp-object)
  * Konfiguration publizieren (git oder anders)
6. Client-Konfiguration anpassen (openolitor-server-[env].conf auf dem Server Projekt)
  * [Gruntfile.js](https://github.com/OpenOlitor/openolitor-client-kundenportal/blob/prod/Gruntfile.js) auf openolitor-client-kundenportal anpassen: API_URL_CONFIG einfügen
  * [Gruntfile.js](https://github.com/OpenOlitor/openolitor-client-admin/blob/prod/Gruntfile.js) auf openolitor-client-admin anpassen: API_URL_CONFIG einfügen
  * Konfigurationen publizieren (git oder anders)
7. Manifests anpassen
  * Manifest für Client: Eintrag hinzufügen (je nach Build zu installierendes Artifakt angeben)
  * Manifest für Server: Services-Verbindung mit neuer DB ergänzen
8. Allfällige CI-Umgebungen anpassen (Automatische Builds, Deployments, Backups) (Spezifisch pro Betriebsumgebung) 
9. Server und Client neu installieren
  * Server neu installieren (von Hand oder mit Hilfe der CI-Umgebung)
  * Client(s) neu installieren (von Hand oder mit Hilfe der CI-Umgebung)

<sup>1</sup> Es ist sinnvoll diese Angaben privat, zentral und versioniert pro Betriebs-Organisation abzulegen.