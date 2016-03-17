# Setting up the Meteor Pi software on a Linux PC

This page lists the steps we follow to set up the Meteor Pi software on a desktop PC or laptop.

There are two reasons why you might want to do this:

* You might be planning to plug your Meteor Pi camera into your PC, and use your PC to analyse the video stream (instead
of a Raspberry Pi).

* You might be planning to use your PC as a central repository for your observations. In this case, you will have a
Raspberry Pi controlling your camera, but you will set this to upload its observations to your PC each day, where
you will find the web interface is a lot more responsive.

In both cases, the set up installations are very similar.

#### Getting started

The steps below assume that you are running Ubuntu 14.04 LTS. The steps will be almost identical on any other version
of Ubuntu or Debian, though some package names will be slightly different.

We don't currently have instructions available for other Linux distributions, though you simply need to translate the
names of Ubuntu packages into corresponding packages in your package manager.

#### Install required Ubuntu packages

```bash
sudo apt-get install gpsd gpsd-clients libjpeg-dev libpng-dev libgsl0-dev git qiv mplayer libavutil-dev libavcodec-dev libavformat-dev libx264-dev scons libcairo2-dev libcfitsio3-dev libnetpbm10-dev netpbm python-pyfits python-numpy python-scipy python-imaging python-dateutil python-pip swig libav-tools python-setuptools python-virtualenv apache2 libapache2-mod-wsgi python-tornado python-flask build-essential libpcre++-dev libboost-dev libboost-program-options-dev libboost-thread-dev libboost-filesystem-dev libblas-dev liblapack-dev libblas3gf liblapack3gf gfortran libffi-dev libssl-dev imagemagick gphoto2 libbz2-dev php-db php5-mysql php-pear libapache2-mod-php5
sudo apt-get install mysql-server mysql-client libmysqlclient-dev
```

#### Install all the dependencies of luvcview.

First it is necessary to pull source packages into the apt database. If you have not already done this, edit the file
`/etc/apt/sources.list` and uncommenting the final line, which starts `apt-src`.

Then:

```bash
sudo apt-get update
sudo apt-get build-dep luvcview
```

#### Configure gpsd

If you plan to use a USB GPS dongle to set the latitude and longitude of your observations accurately, you need
to make sure the GPS listener daemon is correctly configured.
Open the file `/etc/default/gpsd`, and check that the the line which starts `DEVICES=` reads as follows:


```
DEVICES="/dev/ttyUSB0"
```

This is normally set up correctly on newer Ubuntu versions, but has been problematic in the past.

#### Pull an image of the Meteor Pi control software from github

```bash
git clone https://github.com/camsci/meteor-pi.git
```

#### Build code, and make directories for data storgae

```bash
cd meteor-pi
mkdir -p datadir/db_filestore
mkdir -p datadir/thumbnails
sudo chgrp www-data datadir/db_filestore
sudo chgrp www-data datadir/thumbnails
cd src/imageProjection
./prettymake
cd ../observatoryControl/videoAnalysis
./prettymake
```

#### Install astrometry.net from source

Astrometry.net is used to automatically determine the direction in which the camera is pointing. Although it is
packaged in the Ubuntu repository, I've found newer versions work substantially better than the older packaged
versions.

```bash
cd
wget http://astrometry.net/downloads/astrometry.net-0.67.tar.gz
tar xfz astrometry.net-0.67.tar.gz
cd astrometry.net-0.67
make
make py
make extra
sudo make install
cd /usr/local/astrometry/data
wget http://broiler.astrometry.net/~dstn/4100/index-4113.fits
wget http://broiler.astrometry.net/~dstn/4100/index-4114.fits
wget http://broiler.astrometry.net/~dstn/4100/index-4115.fits
wget http://broiler.astrometry.net/~dstn/4100/index-4116.fits
wget http://broiler.astrometry.net/~dstn/4100/index-4117.fits
wget http://broiler.astrometry.net/~dstn/4100/index-4118.fits
wget http://broiler.astrometry.net/~dstn/4100/index-4119.fits
```

#### Create a virtual python environment to run the camera control scripts in

A virtual python environment allows us to install the python modules we need without interfering with your system-wide
python installation. Some of the packages we need are not available in Ubuntu's own packaging system, so we need to
install them using Python's installer, pip. You probably don't want this messing with your system-wide setup!

```bash
cd /home/pi/meteor-pi/
virtualenv virtual-env
source ./virtual-env/bin/activate
```

Various python packages now need to be installed within the virtual environment. This may take 2-3 hours.

```bash
export LC_ALL=C
pip install pyyaml MySQL-python numpy scipy pyfits pyopenssl ndg-httpsclient pyasn1 requests[security] pillow python-dateutil flask bcrypt
cd /home/pi/meteor-pi/src/pythonModules/meteorpi_model
python setup.py install
cd ../meteorpi_db
python setup.py install
cd ../meteorpi_server
python setup.py install
```

#### Set up the MySQL database

```bash
cd /home/pi/meteor-pi/src/sql
./rebuild.sh # Note that this will require you to enter your MySQL root password
```

#### Set up nodejs (required by web interface)

Unfortunately nodejs is quite bleeding edge as software goes, and the packaged version in Ubuntu is very old. So it
needs to be compiled from source. That said, it's very easy to do!

```bash
cd
wget https://nodejs.org/dist/v4.2.6/node-v4.2.6.tar.gz
tar xvfz node-v4.2.6.tar.gz
cd node-v4.2.6
./configure
make
sudo make install
sudo npm update
sudo npm install npm -g
sudo npm install bower -g
sudo npm install less -g
sudo npm install uglifyjs -g
```

Now you need to you back to your Meteor Pi installation and run bower to install lots of Javascript libraries
we depend on:

```
cd meteor-pi/src/observatoryWebsite
bower install
```

#### Set up web control interface for observatory

This involves setting up Apache to serve the web interface:

```bash
sudo su
cd /etc/apache2/mods-enabled/
ln -s ../mods-available/rewrite.load
ln -s ../mods-available/ssl.conf
ln -s ../mods-available/ssl.load
ln -s ../mods-available/socache_shmcb.load
```

Install the following file as `/etc/apache2/sites-available/meteorpi-clean.local.conf`, replacing all references
to `meteorpi-clean` whatever hostname you want your Meteor Pi web interface to respond to:

```
<VirtualHost *:80>
        ServerName meteorpi-clean.local
        RewriteEngine on
        ReWriteCond %{SERVER_PORT} !^443$
        RewriteRule ^/(.*) https://%{HTTP_HOST}/$1 [NC,R,L]
</VirtualHost>
<VirtualHost *:443>
        DocumentRoot /home/pi/meteor-pi/src/observatoryWebsite/dist
        ServerName meteorpi-clean.local
        SSLEngine On
        SSLCertificateFile    /home/pi/meteor-pi/www/meteorpi_cert.pem
        SSLCertificateKeyFile /home/pi/meteor-pi/www/meteorpi_cert.key
        WSGIPassAuthorization On
        WSGIDaemonProcess meteorapplication user=www-data group=www-data threads=5
        WSGIScriptAlias /api /home/pi/meteor-pi/www/meteorapplication.wsgi
        <Directory /home/pi/meteor-pi>
                WSGIProcessGroup meteorapplication
                WSGIApplicationGroup %{GLOBAL}
                Require all granted
        </Directory>
</VirtualHost>
```

Create an https key pair for the web interface:

```bash
sudo pi
cd /home/pi/meteor-pi/www
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout meteorpi_cert.key -out meteorpi_cert.pem
```

Enable the website:

```bash
sudo su
a2ensite meteorpi-clean.local.conf
service apache2 restart
```


#### Set up a user account and export configuration

There are two python scripts you should run at this stage.

The first is to create user logins for the camera web interface:

```bash
python /home/dcf21/camsci/meteor-pi/src/cmdLineAdmin/updateUser.py
```

You should leave the `roles` option as its default value of `user voter obstory_admin import` to give the account you
create full administrative privileges. Run the script multiple times to create multiple logins. Note that you can
create more account later through the web interface if required.

If you plan to have an external camera upload its observations automatically to this server, you will need to create
an account for it to use to do this, and ensure the role `import` is set.
