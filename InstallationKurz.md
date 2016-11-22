Diese Anleitung beschriebt wie OpenOlitor auf einer Linux Instanz mittels einiger wenigen Schritten lokal installiert und gestartet werden kann. Dies ist keine Anleitung um OpenOlitor produktiv zu installieren. 

# Folgende Sotwarepakete müssen bereits installiert sein

* Java 8
* Scala >2.11.7
* Docker
* nodejs (npm)

# Server-Komponente

[Weitere Infos](https://github.com/OpenOlitor/openolitor-server/wiki/Entwicklungs-Setup) zum Setup der Server-Komponente.

1. [Auschecken - `git clone https://github.com/OpenOlitor/openolitor-server.git`](https://github.com/OpenOlitor/openolitor-server.git) 
  * `cd openolitor-server`
  * `sbt eclipse`

2. Start MariaDB (in einem separaten Terminal):
  * `cd <PATH_to_openolitor-server_dir>`
  * `cd docker/mariadb`
  * `docker build .` 
  * `./run.sh <dockerid>` 

3. Starten Fake3s (in einem separaten Terminal):
  * `cd <PATH_to_openolitor-server_dir>`
  * `cd docker/fake3s`
  * `docker build .`
  * `./run.sh <dockerid>`

4. Starten des Servers: 
  * `cd <PATH_to_openolitor-server_dir>`
  * `sbt run`

# Web-Komponenten

## Kundenportal

5. [Auschecken - `git clone https://github.com/OpenOlitor/openolitor-client-kundenportal.git`](https://github.com/OpenOlitor/openolitor-client-kundenportal.git) 
  * `cd openolitor-client-kundenportal`
  * `npm install`
  * `grunt serve`
6. Jetzt steht das OpenOlitor-Kundenportal auf [http://localhost:9000](http://localhost:9000) bereit. Fertig!

## Admin-Portal

6. [Auschecken - `git clone https://github.com/OpenOlitor/openolitor-client-admin.git`](https://github.com/OpenOlitor/openolitor-client-admin.git) 
  * `cd openolitor-client-admin`
  * `npm install`
  * `grunt serve`
7. Jetzt steht OpenOlitor-Admin-Portal auf [http://localhost:9000](http://localhost:9000) bereit. Fertig!

# Import von Demo-Daten (optional)

7. Nach dem Starten des Systems können optional demo-Daten importiert werden. Dazu steht im Projekt-Ordner der Server-Komponente ein Shell-Scripts zur verfügung:
```
$ cd openolitor-server
$ ./import_data.sh
```