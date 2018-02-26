# Zugang zur Datenbank auf CloudFoundry

Die Datenbank innerhalb der CloudFoundry Infrastruktur ist nicht direkt zugänglich. Das CF-CLI ermöglicht es aber sehr einfach einen Tunnel zu öffnen:

```cf ssh -L 13000:galera-service.service.consul:3306 [server-app-name]```

# Zugang per SSH

Der Zugang zu den CF-Instanzen per ssh ist möglich. Damit dies gelingt, müssen folgende Schritte durchgeführt werden:

1. Bei alten Applikationen, die schon lange auf CF laufen:
* CF App stoppen (per Web oder CLI)
* (Einmalig) Diego-Enabler installieren: ```cf install-plugin Diego-Enabler -r CF-Community```
* ```cf enable-diego [application_name]```
* ```cf enable-ssh [application_name]```
2. Die Verbindung kann dann wie folgt aufgebaut werden:
* ```cf ssh [application_name]```

Teilweise auch in der [Dokumentation der Swisscom](https://docs.developer.swisscom.com/devguide/deploy-apps/ssh-apps.html#ssh-command) beschrieben.