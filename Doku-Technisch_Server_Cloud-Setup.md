# Cloud-Foundry
Das Projekt ist für das Deployment in eine [Cloud Foundry](https://www.cloudfoundry.org/) (CF) Umgebung vorbereitet. Die Konfiguration bezieht sich auf die [CF Umgebung der Swisscom](https://developer.swisscom.com).

Alle notwendigen Konfigurationen finden sich in der Datei [manifest.yml](https://github.com/OpenOlitor/openolitor-client/blob/master/manifest.yml). Es handelt sich um:
* host*
* domain*
* name*
* memory
* \# instanzen
* Pfad der zu installierenden Datei

(*) müssen beim Deployment auf andere Umgebungen geändert werden

Folgende Schritte müssen durchgeführt werden, um ein Deployment von der Konsole aus durchzuführen:
* Installation von node.js, grunt, etc. (an anderer Stelle noch zu beschreiben)
* Installation der [Cloud Foundry CLI](https://github.com/cloudfoundry/cli#downloads)
* Applikation auf der Konsole builden: `grunt build`
* Applikation in CF pushen: `cf push`
* Fertig :)


In Zukunft können hier Anleitungen weiterer Cloud-Plattformen hinzu kommen.