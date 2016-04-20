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

Note that once this is done, you need to run Meteor Pi scripts in your virtual
environment. In most cases, they are already executable, and the first line
tells your shell to use your virtual python environment. This means that you
should run them like this:

```bash
./myPythonScript.py
```

and not like this:

```bash
python myPythonScript.py
```

unless you have run the activation script `virtual-env/bin/activate` beforehand. If that isn't possible, the following incantation also usually works:

```bash
/home/pi/meteor-pi/virtual-env/bin/python myPythonScript.py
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
cd build
python build.py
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

### Create an HTTPS certificate

We require that the web interface be accessed over secure HTTP rather than normal HTTP. This is good practice, because you'll set up usernames and passwords which will be used to log into the web interface and import observations and/or change settings. It would be a bad idea to transmit these credentials over an unencrypted connection.

However, secure HTTP requires a certificate, and buying one of these costs money that you probably don't want to (or need to) spend. HTTPS certificates normally serve two purposes: to encrypt web traffic, and to verify that a site is run by the organisation it claims to be run by. The reason certificates cost money is because issuing them involves doing background checks, so that if you claim to be running a site for ABC Bank, you actually are acting on behalf of that bank.

We're not worried about verifying who we are: we just want to encrypt our network traffic. This being so, you can create your own https key pair for the web interface as follows:

```bash
sudo pi
cd /home/pi/meteor-pi/www
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout meteorpi_cert.key -out meteorpi_cert.pem
```

You'll be asked a series of questions such as your two-letter country code and organisation name. These aren't terribly important and you can make up whatever answers you like.

When you point a web browser at the web interface, you should expect to receive a dire warning that the site uses a certificate that isn't trusted. This alarm is a valid: you created the certificate yourself, and it's not created by some trustworthy organisation who did background checks to make sure you are who you say you are. If this was your bank website, you wouldn't want to proceed any further, because you wouldn't know who was running that website.

However, since this isn't your bank, you can proceed past this warning. Usually, filed under "Advanced options" there's a button to add a security exception and allow the browser to accept your dodgy home-made certificate.

### Enable the website

```bash
sudo su
a2ensite meteorpi-clean.local.conf
service apache2 restart
```

#### Configure your installation

You now need to provide some details about your Meteor Pi installation.

The file `/home/pi/meteor-pi/installation_info.py` contains a list of settings
which describe your set up. It is important that you go through and set all of
these. More information about these settings can be found
[here](Software-configuration).

If you plan to use this Meteor Pi installation to make observations, you **must** configure your
installation's latitude and longitude, your installation's name and unique ID,
the model of camera and lens that you are using. More details about this can be
found on our [software configuration](Software-configuration) page.

If you are only planning to use this installation as a repository, you can leave these settings unconfigured. You may
still want to set your repository to export observations to an external server.

#### Additional set up

Once you have correctly configured your `installation-info.py` file, you may need to run a couple of scripts to propagate this into the database.

1. Add your observatory's details to the database

If you plan to make observations with this installation, you need to run the script

```bash
/home/dcf21/camsci/meteor-pi/src/cmdLineAdmin/updateObservatoryStatus.py
```

You will be asked a series of questions allowing you to manually enter the latitude, longitude, lens name, etc. If these are correctly set in your `installation-info.py` file, you can simply press enter each time to accept the defaults.

2. Set up a web interface user account

You will probably want to create user logins for the observatory's web interface:

```bash
/home/dcf21/camsci/meteor-pi/src/cmdLineAdmin/updateUser.py
```

You should leave the `roles` option as its default value of `user voter obstory_admin import` to give the account you create full administrative privileges. Run the script multiple times to create multiple logins. Note that you can create more account later through the web interface if required.

3. Configure your observatory to upload its data to an external server

If you want this system to export observations to an external server, you need to have added your log in details to the remote server to the file `installation_info.py` (see our [software configuration](Software-configuration) page). Then, run the script:

```bash
/home/dcf21/camsci/meteor-pi/src/cmdLineAdmin/defaultExports.py
```

This will configure your camera to upload all events and images to the remote server. If you don't run this, the installation will not upload its data to any external location.
