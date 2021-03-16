Dieser Ablauf beschreibt das Hinzufügen eines zusätzlichen Mandanten auf einer bestehenden Docker-Compose Umgebung. Die Docker-Compose Konfiguration befindet sich in [diesem Repo](https://github.com/OpenOlitor/openolitor-docker-compose) und kann für die eigene Umgebung geklont/kopiert werden.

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