Two clients are provided in the development environment. These can be reached via ports 9004 and 9005. Each client operates in its own MariaDB / MySQL database. These databases are provided via docker image.

### Database Docker Image start
The Docker Image database can be started as follows:
```bash
$ cd docker/mariadb
$ docker build .
```
Ergibt als Resultat eine neue Docker ID
```bash
Step 15 : CMD /sbin/my_init -- /scripts/start.sh
 ---> Using cache
 ---> 483e9da2bb45
Successfully built 483e9da2bb45
```

With this ID, the Docker image can then be made available via the startup script:
```bash
$ ./run.sh 483e9da2bb45

*** Running /etc/rc.local...
*** Booting runit daemon...
*** Runit started as PID 7
*** Running /scripts/start.sh...
MARIADB_USER=super
MARIADB_PASS=openolitor
MARIADB_DATA_DIR=/data
Initializing MariaDB at /data
Starting MariaDB...
151203 08:12:42 mysqld_safe Logging to syslog.
151203 08:12:42 mysqld_safe Starting mysqld daemon with databases from /data
Initializing Mandant1...
Initializing Mandant2...
```

Afterwards, the databases are available locally via the following JDBC URL:

URL  | User | Password
------------- | -------------| -------------
[jdbc:mysql://localhost:3307/m1](jdbc:mysql://localhost:3307/m1)  | super | openolitor
[jdbc:mysql://localhost:3307/m2](jdbc:mysql://localhost:3307/m2)  | super | openolitor

### Server start
The server is started via the sbt build
```bash
openolitor-server$ sbt run
```

The REST API will then provide the following base URLs depending on the client:

Mandant1:
[http://localhost:9004/](http://localhost:9004/)

Mandant2:
[http://localhost:9005/](http://localhost:9005/)