# Self-hosting OpenOlitor on local hardware without docker

## client-admin and client-kundenportal:

Do the following for both client-admin and client-kundenportal

### clone the repo

In a working directory, clone both repos

```
git clone https://github.com/OpenOlitor/openolitor-client-kundenportal.git
git clone https://github.com/OpenOlitor/openolitor-client-admin.git
```

(Alternatively, you can also download the latest release tarball from each repo and unpack it.)

### install dependencies

For everything to compile correctly, you need to use nodejs 12.21. You can use NVM for that:

```
nvm install 12.21
```

`cd` into each client frontend directory and install the dependencies:

```
rm package-lock.json
npm install
```

### configure backend API URLs in your frontend

Modify `app/environments/config.js`: replace `server:8080` with the base URL to your frontend.
Also replace "dev" with "prod" for the ENV value to get rid of the notice with login credentials for testing purposes.

### build the frontends

```
./node_modules/grunt/bin/grunt build
```

or just `grunt build` if you installed grunt globally.

### move the built frontends to your server root path

If you will serve the frontend from the path `/srv/openolitor`, then move your frontends there:

```
sudo mv openolitor-client-kundenportal-2.4.8/dist /srv/openolitor
sudo mv openolitor-client-admin-2.4.8/dist /srv/openolitor/admin
sudo chown http:http -R /srv/openolitor   # don't forget to set the owner of the frontend root path to the user of your nginx server
```

## MariaDB database

Setup your MariaDB instance. Open a MariaDB shell with `mysql -u root -p`. Create a database and a user for OpenOlitor: (don't forget to set a good password)

```
CREATE DATABASE openolitor;
GRANT ALL PRIVILEGES ON openolitor.* TO 'openolitor'@'localhost' IDENTIFIED BY 'ThisIsTheDbPassword';
FLUSH PRIVILEGES;
\q
```

Open a new MariaDB shell, but with the new openolitor user (`mysql -u openolitor -p`) and use the created openolitor database:

```
USE openolitor;
```

Pre-create the database schema by running the commands from [here](https://github.com/OpenOlitor/openolitor-server/blob/prod/docker/mariadb/scripts/sql/db_schema.sql). You can simply copy and paste it into the MariaDB shell. Exit the MariaDB shell with `\q`.

## backend server

Note: Your will need around 6GB of RAM and some patience to compile the server.

### clone the repo

In a directory for the backend server, clone the repo

```
git clone https://github.com/OpenOlitor/openolitor-server.git
```

(or, again, use the latest release tarball)

### copy the configuration file

Copy the configuration file outside of the directory of the cloned repo so your modifications won't be lost after an update. You could for example copy it to `/etc/openolitor.conf`

### configure the database connection

Edit your copy `/etc/openolitor.conf` of the configuration file and configure the JDBC connection:

```
	# Project specific akka persistence configuration
	akka-persistence-sql-async {
	  url = "jdbc:mysql://localhost:3306/openolitor"
	  user = "openolitor"
	  password = "ThisIsTheDbPassword"
	}

	# Mandant specific db settings
	db: {
	  default: {
		url = "jdbc:mysql://localhost:3306/openolitor"
		user = "openolitor"
		password = "ThisIsTheDbPassword"
	  }
	}
```

### configure a fake s3 server for local storage

For example, install, configure and run minio. Set the port, the ID and the secret in `/etc/minio/minio.conf`\` according to the values in the server configuration.

### SMTP

You might also want to adjust the SMTP settings for sending emails. These settings are below the database connection settings in your `openolitor.conf`

### launch the backend server

`cd` into the base directory of the backend server and launch it with your modified configuration file:

```
sbt run -Dconfig.file=/etc/openolitor.conf
```

or use the systemd service file below to launch OpenOlitor as a service and on boot if you like.

Note that the server will compile before it will actually be launched. This will take some time and use a lot of RAM.

## Nginx

Use the [nginx config](https://github.com/OpenOlitor/openolitor-docker-compose/blob/master/config/nginx/nginx.conf) from the docker compose repo as a starting point. Comment out what you don't need.

## Systemd

Use the following systemd service file to start OpenOlitor as a service. Change the User and the WorkingDirectory directives to the paths you use.

```
[Unit]
Description=OpenOlitor
After=network.target

[Service]
User=openolitor
WorkingDirectory=/opt/openolitor
ExecStart=sbt run -Dconfig.file=/etc/openolitor.conf
Restart=on-failure
Nice=10

[Install]
WantedBy=multi-user.target
```

Note that the server will compile before it will actually be launched. This will take some time and use a lot of RAM.

## Updating

Simply repeat the steps above if you wish to update to a newer version.

Frontends: You will need to apply the modifications from your prior `config.js` to the `config.js` from the new release.

Backend: Check for changes in the configuration file and merge them to your `/etc/openolitor.conf` if need be.

You might want to use symlinks pointing to the currently active version, e. g. `/opt/openolitor -> /opt/openolitor-server-2.4.16` and simply update the symlink to the directory of the new release before restarting the backend server or systemd service. Of course, you can do the same for the frontends.