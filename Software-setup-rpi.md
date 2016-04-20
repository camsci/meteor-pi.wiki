# Meteor Pi software setup (Raspberry Pi)

This page lists the steps we follow to set up a Raspberry Pi 2 Model B to control a Meteor Pi camera.
[Separately](Software-setup-pc), you can find the steps we follow to set up a desktop PC or laptop to take the place
of the Raspberry Pi.

As described elsewhere on this Wiki, you may well want to set up the Meteor Pi software on a PC, even if you are using
a Raspberry Pi to control your camera. To browse the data recorded by your camera, you will need to set up a web
interface (described below). Given the limited CPU cycles available on a Raspberry Pi, you may find this runs very
sluggishly if you use it while your camera is observing. The solution to this problem is to set your Raspberry Pi
to export its observations to a PC (which also has the Meteor Pi software and web interface installed). For more
information, see the [PC set-up instructions](Software-setup-pc).

#### Getting started

The steps below including building a number of pieces of software from source, and although this is simply a case of
pasting commands into a terminal, it can take 4-6 hours to complete.

We start from the latest version of Raspbian, which is available as a 4GB SD
card image.  You can copy it onto an SD card as follows, being careful to
replace `/dev/sdg` with the Linux device corresponding to your SD card (getting
this wrong may corrupt your hard disk!). More information is available on the
Raspberry Pi website.

For example, to download the 2015 November release of Raspbian (the latest one
we've tested), you would type:

```bash
wget http://downloads.raspberrypi.org/raspbian_latest -O 2015-11-21-raspbian-jessie.zip
unzip 2015-11-21-raspbian-jessie.zip
sudo dd bs=4M if=2015-11-21-raspbian-jessie.img of=/dev/sdg
sudo sync
```

Just under 6GB of space is needed to install all the additional extra software which is needed, so the first thing I do is to plug the SD card into a Linux machine and use `gparted` to expand the Raspbian partition to 6GB. I don't make it any larger than this (at this stage), because it's easier to duplicate onto other SD cards via `dd` if it's relatively small.

If you don't plan to duplicate this software image, you can expand the partition to fill the whole SD card at this stage.

Boot a Mk II Model B Raspberry Pi using your new operating system image.

#### Setting the Pi not to boot into a graphical environment

By default, Raspbian Jessie boots into a graphical environment. You want it to only boot into a textual environment, because the Pi doesn't have adequate resources to run both graphical terminal and the Meteor Pi software.

Open a terminal window and enter:

```bash
sudo raspi-config
```

Select option 3 (boot options) and select option B1 to boot into a text terminal. Then close raspi-config.

You don't need to reboot at this stage; you can continue configuring the Pi in your graphical terminal window.

#### Set the user and root passwords

```bash
passwd # Set user password
sudo su
passwd # Set root password
```

#### Install packages required to make the Pi headless

```bash
sudo apt-get update
sudo apt-get dist-upgrade
sudo apt-get install openssh-server vim screen avahi-daemon
sudo insserv avahi-daemon
sudo /etc/init.d/avahi-daemon restart
```

#### Set up network interface to Pi

Choose a hostname for your pi, e.g. `meteorpi-clean`.

This should be set in `/etc/hostname` and on one of the lines corresponding to 127.0.0.1 in `/etc/hosts`.

You now have two options. Either you can assign your Raspberry Pi a static IP address, or you can allow it to get its own address via DHCP.

##### Option 1: DHCP

This should already be enabled by default. The file `/etc/network/interfaces` should contain the line:

```
iface eth0 inet dhcp
```

##### Option 2: Static IP address

Edit the file `/etc/network/interfaces` and insert the lines:

```
iface eth0 inet static
address 192.168.1.62
netmask 255.255.255.0
gateway 192.168.1.1
```

#### Reboot the Pi (optional)

At this point, you can reboot the Pi if you wish.

Once the Pi is rebooted, you should be able to log into it from other machines on the same network via the address `meteorpi-clean.local` or similar. This may make it easier to continue with the following steps while working on other things.

#### Install required raspbian packages

```bash
sudo apt-get install gpsd gpsd-clients libjpeg-dev libpng-dev libgsl0-dev git qiv mplayer libavutil-dev libavcodec-dev libavformat-dev libx264-dev scons libcairo2-dev libcfitsio3-dev libnetpbm10-dev netpbm python-pyfits python-numpy python-scipy python-imaging python-dateutil python-pip swig libav-tools python-setuptools python-virtualenv apache2 libapache2-mod-wsgi python-tornado python-flask build-essential libpcre++-dev libboost-dev libboost-program-options-dev libboost-thread-dev libboost-filesystem-dev libblas-dev liblapack-dev libblas3gf liblapack3gf gfortran libffi-dev libssl-dev imagemagick gphoto2 libbz2-dev php-db php5-mysql php-pear libapache2-mod-php5
sudo apt-get install mysql-server mysql-client libmysqlclient-dev
```

#### Install all the dependencies of luvcview.

First it is necessary to pull source packages into the apt database. Do this by editing the file `/etc/apt/sources.list` and uncommenting the final line, which starts `apt-src`.

Then:

```bash
sudo apt-get update
sudo apt-get build-dep luvcview
```

#### Configure gpsd

The GPS listener daemon needs to be configured to know where to find the GPS device it should get data from. Open the file `/etc/default/gpsd`, and change the line

```
DEVICES=""
```

to read

```
DEVICES="/dev/ttyUSB0"
```

#### Pull an image of the Meteor Pi control software from github

```bash
cd
git clone https://github.com/camsci/meteor-pi.git
```

#### Build code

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

#### Set up rpi watchdog

Raspberry Pis are sometimes not very stable. This step sets up a watchdog timer to reboot the Pi if the Linux kernel stops running. In practice this doesn't actually seem very effective, but there's no reason not to have the watchdog turned on...

```bash
echo "bcm2708_wdog" | sudo tee -a /etc/modules
sudo apt-get install watchdog
sudo update-rc.d watchdog defaults
```
Then edit the file `/etc/watchdog.conf` as root, and uncomment these lines:

```
#max-load-1             = 24
#watchdog-device        = /dev/watchdog
```

#### Install astrometry.net from source

Astrometry.net is used to automatically determine the direction in which the camera is pointing.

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

A large fraction of the Meteor Pi control software is written in Python, and it
depends on a number of software libraries which may not be available in your
package manager. For this reason we strongly recommend that you set up a
virtual python environment to install these packages in. This is quite easy to
do:

```bash
cd /home/pi/meteor-pi/
virtualenv virtual-env
source ./virtual-env/bin/activate
```

Various python packages now need to be installed within the virtual environment. This may take 2-3 hours.

```bash
export LC_ALL=C
pip install RPi.GPIO pyyaml MySQL-python numpy scipy pyfits pyopenssl ndg-httpsclient pyasn1 requests[security] pillow python-dateutil flask bcrypt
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

Unfortunately nodejs is quite bleeding edge as software goes, and the packaged version in raspbian doesn't work too well. So it needs to be compiled from source. This may take 1-2 hours.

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
cd /home/pi/meteor-pi/src/observatoryWebsite
bower install
cd build
python build.py
```

#### Set up the web interface

```bash
sudo su
cd /etc/apache2/mods-enabled/
ln -s ../mods-available/rewrite.load
ln -s ../mods-available/ssl.conf
ln -s ../mods-available/ssl.load
ln -s ../mods-available/socache_shmcb.load
```

Install the following file as `/etc/apache2/sites-available/meteorpi-clean.local.conf`, replacing all references to `meteorpi-clean` with the chosen hostname of your raspberry pi:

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

### Duplicating SD cards (optional)

If you wish to make multiple SD cards for multiple cameras, this is a good point to stop setting the Pi up and duplicate the SD card. You will want to perform the remaining set-up tasks separately for each camera.

First, shut the Pi down, and REMOVE THE POWER SUPPLY. If you remove the SD card from a Pi while it is powered up, you may destroy the SD card.

Unplug the SD card, and plug it into a PC. You can take an image of the SD card's contents using the `dd` command:

```bash
dd if=/dev/sdg bs=4M count=1600 of=meteorpi-clean.img
```

or

```bash
dd if=/dev/sdg bs=4M count=1600 | gzip -c > meteorpi-clean.img.gz
```

Note that you need to replace `/dev/sdg` with the device corresponding to the SD card. Make sure that the SD card is not mounted before you start taking the image, otherwise your image may be corrupted.

The image can subsequently be duplicated onto other SD cards as follows:

```bash
gunzip -c meteorpi.img.gz | dd of=/dev/sdg bs=4M
```

Note that it is VERY IMPORTANT to replace `/dev/sdg` with the device corresponding to the SD card. If you get the wrong device, you may wipe your hard disk instead of the SD card!

Once you have made each copy, use `gparted` to expand the 6GB partition to fill the whole SD card.

You should also do this with your master copy before using it to observe.

#### Set each SD card to run the observing code immediately on boot

Edit the file `/etc/rc.local`. Insert the following lines before `exit 0`:

```bash
# Run Meteor Pi
/home/pi/meteor-pi/src/observatoryControl/observe.sh &
```

#### Configure your installation

You now need to provide some details about your Meteor Pi installation. If you
produce multiple SD cards for multiple cameras, you will need to configure each
one separately.

The file `/home/pi/meteor-pi/installation_info.py` contains a list of settings
which describe your set up. It is important that you go through and set all of
these. More information about these settings can be found
[here](Software-configuration).

In particular, the settings that you **must** configure are: your
installation's latitude and longitude, your installation's name and unique ID,
the model of camera and lens that you are using. More details about this can be
found on our [software configuration](Software-configuration) page.

#### Additional set up

Once you have correctly configured your `installation-info.py` file, you need to run a couple of scripts to propagate this into the database.

This process is automated by the Python script `meteor-pi/src/cmdLineAdmin/deployPi.py`, which is what we use to do this quickly. However, we recommend that you read the source code of this script carefully before running it. If you don't understand what this script does, it's much safer to do things manually be following the steps below.

1. Add your observatory's details to the database

You need to run the script

```bash
/home/dcf21/camsci/meteor-pi/src/cmdLineAdmin/updateObservatoryStatus.py
```

You will be asked a series of questions allowing you to manually enter the latitude, longitude, lens name, etc. If these are correctly set in your `installation-info.py` file, you can simply press enter each time to accept the defaults.

2. Set up a web interface user account

You need to create user logins for the observatory's web interface:

```bash
/home/dcf21/camsci/meteor-pi/src/cmdLineAdmin/updateUser.py
```

You should leave the `roles` option as its default value of `user voter obstory_admin import` to give the account you create full administrative privileges. Run the script multiple times to create multiple logins. Note that you can create more account later through the web interface if required.

3. Configure your observatory to upload its data to an external server (optional)

If this is required, you need to have added your log in details to the remote server to the file `installation_info.py` (see our [software configuration](Software-configuration) page). Then, run the script:

```bash
/home/dcf21/camsci/meteor-pi/src/cmdLineAdmin/defaultExports.py
```

This will configure your camera to upload all events and images to the remote server. If you don't run this, the installation will not upload its data to any external location.

### Optional step: adding a hard disk to the setup

Meteor Pi cameras typically generate around 250-350MB of data each night. We prefer to use large SD cards, as 64GB SD cards are now available for a reasonable price and hard disks can a susceptible to failure when exposed to large temperature changes in an outdoor environment.

However, if you want to store your observations on an external hard disk, rather than on the SD card, the steps below can be followed.

#### Add the external harddisk to file system table

Create a directory to mount the hard disk into:

```bash
mkdir -p /mnt/harddisk
```

Edit the file `/etc/fstab` and add this line:

```
/dev/sda1 /mnt/harddisk  ext4  defaults,noauto 0 0
```

The `noauto` setting is necessary to allow the Pi to boot up when the hard disk is not plugged in. However it does mean the software needs to check whether the hard disk is present. Possibly omit this setting in production systems.

#### Link the external hark disk into the meteor-pi software installation

By default, the meteor pi software dumps its data files into a directory called `datadir` in the root of the git working copy. To get it to dump the data onto the hard disk rather than the SD card, create a symbolic link:

```bash
ln -s /mnt/harddisk/pi/ datadir
```
