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

Install `sbt` and the java 8 runtime.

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

You can also simply use the following script to automate the update procedure.

### Update with script
Don't forget to adjust the variables.
```
#!/bin/bash

##### Adjust these #####
# Set the versions to install
server_version="2.4.16"
client_version="2.4.8"
# Where to put the backend and the frontend
put_server_in="/opt"
put_client_in="/srv"
# The URL to your OpenOlitor instance (should be the same as in nginx)
client_url="http://openolitor.example.com"
# The system user running the backend (should be the same as in the systemd unit)
user=openolitor
# The user your webserver runs with
webserver_user=http


# Check for correct nodejs version
if [[ $(node -v) != "v12.21.0" ]]; then
	echo "Please install nodejs 12.21.0"
	exit 1
fi


# Ask for confirmation
echo "This will download and install backend $server_version and frontend $client_version."
printf "Continue? [y/N]: "
read -r confirmation
if [[ ! $confirmation == "y" ]]; then
	echo "Aborting."
	exit 0
fi


# Check if the versions to install are already present
echo "Checking for installed versions"
if [[ -d $put_server_in/openolitor-$server_version || -d $put_client_in/openolitor-$client_version ]]; then
	echo "Version to be downloaded is already installed. Aborting."
	exit 1
fi


# Download the releases
echo "Download the releases"
curl -L https://github.com/OpenOlitor/openolitor-server/archive/refs/tags/$server_version.tar.gz --output openolitor-server.tar.gz || { echo 'Download failed' ; exit 1; }
curl -L https://github.com/OpenOlitor/openolitor-client-kundenportal/archive/refs/tags/$client_version.tar.gz --output openolitor-client-kundenportal.tar.gz || { echo 'Download failed' ; exit 1; }
curl -L https://github.com/OpenOlitor/openolitor-client-admin/archive/refs/tags/$client_version.tar.gz --output openolitor-client-admin.tar.gz || { echo 'Download failed' ; exit 1; }

# Unpack and remove the archives
echo "Unpack and remove the archives"
tar -xf openolitor-server.tar.gz || { echo 'Failed to unpack' ; exit 1; }
rm openolitor-server.tar.gz
tar -xf openolitor-client-kundenportal.tar.gz || { echo 'Failed to unpack' ; exit 1; }
rm openolitor-client-kundenportal.tar.gz
tar -xf openolitor-client-admin.tar.gz || { echo 'Failed to unpack' ; exit 1; }
rm openolitor-client-admin.tar.gz


# Backend Server
echo "Backend server"

# Move the server in place
echo "Move the server to $put_server_in/openolitor-server-$server_version"
sudo mv openolitor-server-$server_version $put_server_in/

# Set the server to be owned by the openolitor system user
echo "Set the server to be owned by $user"
sudo chown -R $user:$user $put_server_in/openolitor-server-$server_version


# Frontend client kundenportal
echo "Frontend client kundenportal"
cd openolitor-client-kundenportal-$client_version || exit

# Install dependencies
echo "Install dependencies"
rm package-lock.json
npm install || { echo 'Failed to install dependencies' ; exit 1; }

# Configure server URL in client and set ENV to prod
echo "Set $client_url in the config.js"
sed -i "s|http://localhost:8080|$client_url|g" app/environments/config.js
echo "Set ENV to prod"
sed -i 's|"dev"|"prod"|g' app/environments/config.js

# Build the frontend
echo "Build the kundenportal frontend"
./node_modules/grunt/bin/grunt build || { echo 'Failed to build frontend' ; exit 1; }

cd ..


# Frontend client admin
echo "Frontend client admin"
cd openolitor-client-admin-$client_version || exit

# Install dependencies
echo "Install dependencies"
rm package-lock.json
npm install || { echo 'Failed to install dependencies' ; exit 1; }

# Configure server URL in client and set ENV to prod
echo "Set $client_url in the config.js"
sed -i "s|http://localhost:8080|$client_url|g" app/environments/config.js
echo "Set ENV to prod"
sed -i 's|"dev"|"prod"|g' app/environments/config.js

# Build the frontend
echo "Build the admin frontend"
./node_modules/grunt/bin/grunt build || { echo 'Failed to build frontend' ; exit 1; }

cd ..


# Move the built frontends to the webserver root
echo "Move the built frontends to $put_client_in/openolitor-$client_version"
sudo mv openolitor-client-kundenportal-$client_version/dist $put_client_in/openolitor-$client_version
sudo mv openolitor-client-admin-$client_version/dist $put_client_in/openolitor-$client_version/admin

# Clean up
echo "Clean up openolitor-client-kundenportal-$client_version"
rm -r openolitor-client-kundenportal-$client_version
echo "Clean up openolitor-client-admin-$client_version"
rm -r openolitor-client-admin-$client_version

# Set the client frontends to be owned by the webserver user
echo "Set the frontends to be owned by the webserver user $webserver_user"
sudo chown -R $webserver_user:$webserver_user $put_client_in/openolitor-$client_version


# Display a diff between the old and the new backend configuration file
# and remind to merge differences if need be
if [[ -f /etc/openolitor.conf ]]; then
        echo "You might want to merge differences with the new backend config file:"
        diff -u /etc/openolitor.conf $put_server_in/openolitor-server-$server_version/src/main/resources/application.conf
fi


# Ask if the symlinks should be updated to point to the new version
printf "Update symlinks to point to the newer version? [y/N]: "
read -r update_symlinks
if [[ $update_symlinks == "y" ]]; then
	# Backend
	echo "Update backend symlink"
	sudo unlink $put_server_in/openolitor
	sudo ln -s $put_server_in/openolitor-server-$server_version $put_server_in/openolitor
	# Frontend
	echo "Update frontend symlink"
	sudo unlink $put_client_in/openolitor
	sudo ln -s $put_client_in/openolitor-$client_version $put_client_in/openolitor
fi


# Ask if the backend systemd service should be restarted
printf "Restart the systemd openolitor.service? [y/N]: "
read -r restart_backend
if [[ $restart_backend == "y" ]]; then
	echo "Restart systemd openolitor.service"
	sudo systemctl restart openolitor.service
fi
```