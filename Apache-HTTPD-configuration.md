# Installation on Apache2 HTTPD

Install Apache, Mod_SSL, Mod_WSGI and Mod_Rewrite. Exact mechanism will depend on your OS.

To run over HTTPS, which is essential as we use basic authorization headers which would otherwise result in passwords being transmitted in cleartext you'll need a certificate. Either do it properly and pay up for one, or generate a horrible self-signed certificate, placing the files in `/home/meteorpi`:

```
> openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout meteorpi_cert.key -out meteorpi_cert.pem
```

## Virtual Host Configuration

Add the following file into `/etc/apache2/sites-available/` called `meteorpi.cambridgesciencecentre.org.conf` (match to your actual host name). Once you've created it activate it using `sudo a2ensite meteorpi.cambridgesciencecentre.org.conf`.

````xml
<VirtualHost *:80>
        ServerName meteorpi.cambridgesciencecentre.org
        RewriteEngine on
        ReWriteCond %{SERVER_PORT} !^443$
        RewriteRule ^/(.*) https://%{HTTP_HOST}/$1 [NC,R,L]
</VirtualHost>
<VirtualHost *:443>
        DocumentRoot /home/meteorpi/git/meteor-pi/src/cameraWebsite/src
        ServerName meteorpi.cambridgesciencecentre.org
        SSLEngine On
        SSLCertificateFile    /home/meteorpi/meteorpi_cert.pem
        SSLCertificateKeyFile /home/meteorpi/meteorpi_cert.key
        WSGIPassAuthorization On
        WSGIDaemonProcess meteorapplication user=meteorpi group=meteorpi threads=5
        WSGIScriptAlias /api /home/meteorpi/meteorapplication.wsgi
        <Directory /home/meteorpi/www>
                WSGIProcessGroup meteorapplication
                WSGIApplicationGroup %{GLOBAL}
                Order deny,allow
                Allow from all
        </Directory>
</VirtualHost>
````

Set up a virtual environment and install the Meteor Pi server code into it:

```
> virtualenv /home/meteorpi/meteor-env
> source /home/meteorpi/meteor-env/bin/active
> pip install meteorpi_server
```

Configure the database (described elsewhere) and create the file store at `/home/meteorpi/meteorpi_files` - you might need to do this because, depending on the user running Apache, it may just ignore any requests to change user when accessing WSGI scripts. If you do, make the file directory writable for whatever user that is (could be WWWData etc).

## WSGI Application

Create a WSGI script to run the application, save it as `/home/meteorpi/meteorapplication.wsgi`:

````python
activate_this = '/home/meteorpi/meteor-env/bin/activate_this.py'
execfile(activate_this, dict(__file__=activate_this))

from meteorpi_fdb import MeteorDatabase
from meteorpi_server import MeteorApp, admin_api, importer_api, query_api

# Configure and create database and server objects
db_path = 'localhost:/var/lib/firebird/2.5/data/meteorpi.fdb'
file_store_path = '/home/meteorpi/meteorpi_files'
db = MeteorDatabase(db_path=db_path, file_store_path=file_store_path)
meteor_app = MeteorApp(db=db)

# Add routes
admin_api.add_routes(meteor_app=meteor_app)
importer_api.add_routes(meteor_app=meteor_app)
query_api.add_routes(meteor_app=meteor_app)

# Expose WSGI application as 'application'
application = meteor_app.app
````

Check out the Meteor Pi project from git to get the camera website, or build it locally. You'll need to install node and bower at least, then run `bower install` from within `src/cameraWebsite` to get the various dependencies and libraries. Edit `src/cameraWebsite/src/app/meteorpi-client.js` to set its base URL to `/api/` rather than `http://localhost:12345`. Ensure that the `src/cameraWebsite/src` is readable by whatever user is running the web server, and either move or link it to an appropriate place. You want this directory to be the wwwdir for your virtual host.

Once all this is done restart apache with `sudo apachectl restart` and hopefully everything should be running.
