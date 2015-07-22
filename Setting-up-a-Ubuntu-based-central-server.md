# Setting up a central server

These instructions cover setting up a server to act as a central database for cameras in a network to upload their observations to.

I start from a base install of Ubuntu 12.04 Server.

First, install the required packages:

```bash
sudo apt-get install apache2 libapache2-mod-wsgi nodejs npm python-pip python-virtualenv git firebird2.5-super
sudo npm install -g bower
cd /usr/bin
sudo ln -s nodejs node
```

Then, check out the MeteorPi code:

```bash
git clone https://github.com/camsci/meteor-pi.git
```

* Set up the required user accounts in the Firebird database:

```bash
sudo su
source /etc/firebird/*/SYSDBA.password
gsec -user sysdba -password $ISC_PASSWORD
```

Type this into the firebird commandline:

```
add meteorpi -pw meteorpi
```

* Create a virtual python environment to run the camera control scripts in

```bash
cd ~/meteor-pi/
virtualenv virtual-env
source ./virtual-env/bin/activate
pip install meteorpi_model meteorpi_fdb python-dateutil backports.functools_lru_cache
```

* Set up the firebird database

```bash
cd ~/meteor-pi/src/sql
sudo ./rebuild.sh
```

* Enable required apache modules

```bash
sudo su
cd /etc/apache2/mods-enabled
ln -s ../mods-available/rewrite.load
ln -s ../mods-available/ssl.conf 
ln -s ../mods-available/ssl.load
ln -s ../mods-available/socache_shmcb.load 
```

* Set up virtual host for meteorpi server

```bash
sudo su
cd /etc/apache2/sites-available
vim meteorpi2.britastro.org.conf
```

Note that the filename in the last line should match the hostname of your server.

The contents of the file should be as follows:

````xml
<VirtualHost *:80>
        ServerName meteorpi2.britastro.org
        RewriteEngine on
        ReWriteCond %{SERVER_PORT} !^443$
        RewriteRule ^/(.*) https://%{HTTP_HOST}/$1 [NC,R,L]
</VirtualHost>
<VirtualHost *:443>
        DocumentRoot /home/ubuntu/meteor-pi/src/cameraWebsite/src
        ServerName meteorpi2.britastro.org
        SSLEngine On
        SSLCertificateFile    /home/ubuntu/meteorpi_cert.pem
        SSLCertificateKeyFile /home/ubuntu/meteorpi_cert.key
        WSGIPassAuthorization On
        WSGIDaemonProcess meteorapplication user=ubuntu group=ubuntu threads=5
        WSGIScriptAlias /api /home/ubuntu/meteorapplication.wsgi
        <Directory /home/meteorpi/www>
                WSGIProcessGroup meteorapplication
                WSGIApplicationGroup %{GLOBAL}
                Order deny,allow
                Allow from all
        </Directory>
</VirtualHost>
```

* Create an SSH key

```bash
cd
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout meteorpi_cert.key -out meteorpi_cert.pem
```

* WSGI Application

Create a file `/home/ubuntu/meteorapplication.wsgi` as follows:

````python
activate_this = '/home/ubuntu/meteor-pi/virtual-env/bin/activate_this.py'
execfile(activate_this, dict(__file__=activate_this))

from meteorpi_fdb import MeteorDatabase
from meteorpi_server import MeteorApp, admin_api, importer_api, query_api

# Configure and create database and server objects
db_path = 'localhost:/var/lib/firebird/2.5/data/meteorpi.fdb'
file_store_path = '/home/ubuntu/meteor-pi/datadir/firebird_files'
db = MeteorDatabase(db_path=db_path, file_store_path=file_store_path)
meteor_app = MeteorApp(db=db)

# Add routes
admin_api.add_routes(meteor_app=meteor_app)
importer_api.add_routes(meteor_app=meteor_app)
query_api.add_routes(meteor_app=meteor_app)

# Expose WSGI application as 'application'
application = meteor_app.app
````

* Install website dependencies

```bash
cd ~/meteor-pi/src/cameraWebsite
bower install
```

Edit `src/cameraWebsite/src/app/meteorpi-client.js` to set its base URL to `/api/` rather than `http://localhost:12345`. Ensure that the `src/cameraWebsite/src` is readable by whatever user is running the web server.

* Restart the web server

```bash
a2ensite meteorpi2.britastro.org
sudo apachectl restart
```

