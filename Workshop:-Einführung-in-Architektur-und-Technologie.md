# Ziel
Ziel des Workshops ist es einen Einblick in die technische Umsetzung von _OpenOlitor_ zu geben. Wir erklären die genutzten Werkzeuge, die vorhandenen Komponenten, die verwendete Technologie und zeigen anhand einiger Beispiele, wie OpenOlitor funktioniert.
Zudem wollen wir vermitteln, wo die einfachsten Anknüpfpunkte zur aktiven Mitarbeit an OpenOlitor bestehen und wie die Abläufe zur Qualitätssicherung aussehen.

# Ablauf
Folgender Ablauf ist geplant. Unten stehen einige Details zu den Inhalten der einzelnen Programmpunkte.

1. Begrüssung / Vorstellungsrunde
2. Kurzpräsentation von _sunu_ und _OpenOlitor_: Motivation, was bisher geschah, aktueller Stand, geplante Aktivitäten
3. Einführung zu OpenOlitor: Wie präsentiert sich die Web-Applikation? (Kurzer Einblick auf Demo-Seite)
4. Werkzeuge und Komponenten: Was befindet sich wo?
5. Plattform: PaaS - Cloud Foundry
6. Web-Technologie: AngularJS und Co.
7. Backend-Technologie: Scala, Events
8. 
9. Projektbeteiligung, Qualitätssicherung

## 3. Einführung zu OpenOlitor

OpenOlitor kann auf einer Demo-Installation getestet werden [wwwdemo.openolitor.ch](https://wwwdemo.openolitor.ch).

## 4. Werkzeuge & Komponenten

Sämtlicher Code steht auf Github zur Verfügung. Die Applikation haben wir in verschiedene Komponenten unterteilt:

| Komponente | Technologien | Link |
|----|----|----|
| Admin-Portal | AngularJS, CSS, HTML | [/OpenOlitor/openolitor-client-admin](https://github.com/OpenOlitor/openolitor-client-admin) |
| Kundenportal-Portal | AngularJS, CSS, HTML | [/OpenOlitor/openolitor-client-kundenportal](https://github.com/OpenOlitor/openolitor-client-kundenportal) |
| Fronted Core | AngularJS, CSS, HTML | [/OpenOlitor/openolitor-client-core](https://github.com/OpenOlitor/openolitor-client-core) |
| Server | Scala: Akka, Spray | [/OpenOlitor/openolitor-server](https://github.com/OpenOlitor/openolitor-server) |

Zudem setzen wir einige Dienste und Werkzeuge ein, welche uns das Leben erleichtern:

| Dienst | Aufgabe | Link |
|----|----|----|
| Crowdin | Übersetzungen (kann auch mit [Poedit](https://poedit.net/) gemacht werden) | [translate.openolitor.org](http://translate.openolitor.org/project/openolitor/) |
| Travis | Continuous Integration | [travis-ci.org/OpenOlitor/](https://travis-ci.org/OpenOlitor/) |
| Jenkins | Continuous Integration (Wenn gewünscht: (Continuous) Deployment | Tegonal intern |

## 5. Plattform

OpenOlitor wird für die Schweizer Vertragslandwirtschafts-Initiativen auf der Cloud-Plattform der Swisscom ausgeführt. Diese nutzt die OpenSource Technologie-Plattform [Cloud Foundry](https://www.cloudfoundry.org/).
Alle Komponenten sind demnach vorbereitet bei Swisscom oder jedem anderen Cloud Foundry Anbieter mit nur wenigen Schritten Installiert zu werden.

Grundsätzlich kann OpenOlitor aber auch auf anderen Cloud-Plattformen installiert werden. Auch eine unabhängige Installation auf einer selber unterhaltenen Server-Infrastruktur ist möglich. Folgende Server-Komponenten sind notwendig:

| Komponenten | Mögliche Produkte | 
|----|----|----|
| Web-Server | Apache Server, nginx |
| Java-VM | Laufzeitumgebung für Java von Oracle oder OpenJDK |
| SQL-Datenbank | MariaDB und MySQL sind unterstützt. Grundsätzlich aber jede SQL-Datenbank mit funktionierendem Java-Treiber möglich |
| S3-Storage | Swisscom und Andere bieten S3 kompatible Speicher an. Es gibt verschiedene OpenSource Implementationen, bspw. [/scality/S3](https://github.com/scality/S3) |

## 6. Web-Technologie

Das Web-Frontend basiert auf dem [AngularJS](https://angularjs.org) Framework (Version 1.5.x). Da im Frontend-Bereich das grösste Bedürfnis nach individuellen Anpassungen liegt, haben wir hier eine Technologie gewählt, welche viele schon kennen und einfach zu erlernen ist.

Die Applikation wird mit grunt gebaut und bower hilft die Abhängigkeiten zu verwalten. 



## 7. Backend-Technologie


## 8. 


## 9. Projektbeteiligung, Qualitätssicherung

