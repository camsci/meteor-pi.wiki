# Meteor Pi software setup (Raspberry Pi)

This page lists the steps we follow to set up a Raspberry Pi 2 Model B to control a Meteor Pi camera. [Separately](Software-setup-pc), you can find the steps we follow to set up a desktop PC or laptop to take the place of the Raspberry Pi.

The steps below including building a number of pieces of software from source, and although this is simply a case of pasting commands into a terminal, it can take 4-6 hours to complete.

We start from the latest version of Raspbian (2015-05-05-raspbian-wheezy), which is available as a 3.2GB SD card image. You can copy it onto an SD card as follows, being careful to replace `/dev/sdg` with the Linux device corresponding to your SD card (getting this wrong may corrupt your hard disk!). More information is available on the Raspberry Pi website.

```bash
wget http://downloads.raspberrypi.org/raspbian_latest
unzip 2015-05-05-raspbian-wheezy.zip
sudo dd bs=4M if=2015-05-05-raspbian-wheezy.img of=/dev/sdg
sudo sync
```

Just under 4GB of space is needed to install all the additional extra software which is needed, so the first thing I do is to plug the SD card into a Linux machine and use `gparted` to expand the Raspbian partition to 4GB. I don't make it any larger than this (at this stage), because it's easier to duplicate onto other SD cards via `dd` if it's relatively small.

If you don't plan to duplicate this software image, you can expand the partition to fill the whole SD card at this stage.

Having booted a Raspberry Pi into the SD card, I follow these steps:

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
sudo apt-get install openssh-server vim avahi-daemon
sudo insserv avahi-daemon
sudo /etc/init.d/avahi-daemon restart
```

#### Set up network interface to Pi

Choose a hostname for your pi, e.g. `meteorpi64`.

This should be set in `/etc/hostname` and on one of the lines corresponding to 127.0.0.1 in `/etc/hosts`.

Once the Pi is rebooted, you should be able to log into it via the address `meteorpi64.local` or similar.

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

#### Install required raspbian packages

```bash
sudo apt-get install gpsd gpsd-clients libjpeg-dev libpng-dev libgsl0-dev git qiv screen mplayer libavutil-dev libavcodec-dev libavformat-dev libx264-dev scons firebird2.5-superclassic
dpkg-reconfigure firebird2.5-superclassic # automatically start firebird server
sudo apt-get install libcairo2-dev libcfitsio3-dev libnetpbm10-dev netpbm python-pyfits python-numpy python-scipy python-imaging python-dateutil python-pip swig ffmpeg python-setuptools python-virtualenv apache2 libapache2-mod-wsgi python-tornado python-flask build-essential libpcre++-dev libboost-dev libboost-program-options-dev libboost-thread-dev libboost-filesystem-dev libblas-dev liblapack-dev libblas3gf liblapack3gf gfortran libffi-dev libssl-dev imagemagick gphoto2 libbz2-dev
```

#### Install all the dependencies of luvcview.

First it is necessary to pull source packages into the apt database. Do this by editing the file `/etc/apt/sources.list` and uncommenting the final line, which starts `apt-src`.

Then:

```bash
sudo apt-get update
sudo apt-get build-dep luvcview
```

#### Pull an image of the Meteor Pi control software from github

```bash
cd
git clone https://github.com/camsci/meteor-pi.git
```

#### Build code

```bash
cd meteor-pi
mkdir -p datadir/firebird_files
sudo chgrp www-data datadir/firebird_files
cd src/gnomonicStack/
./prettymake
cd ../videoProcess/
./prettymake openmax=1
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
wget http://astrometry.net/downloads/astrometry.net-0.50.tar.bz2
tar xjf astrometry.net-0.50.tar.bz2
cd astrometry.net-0.50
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
#### Set up firebird database

```bash
sudo su
source /etc/firebird/*/SYSDBA.password
gsec -user sysdba -password $ISC_PASSWORD
```

Type this into the firebird commandline:

```
add meteorpi -pw meteorpi
```

#### Create a virtual python environment to run the camera control scripts in

```bash
cd /home/pi/meteor-pi/
virtualenv virtual-env
source ./virtual-env/bin/activate
```

Various python packages now need to be installed within the virtual environment. This may take 2-3 hours.

```bash
pip install RPi.GPIO fdb numpy scipy pyfits pyopenssl ndg-httpsclient pyasn1 requests[security] pillow python-dateutil backports.functools_lru_cache
cd /home/pi/meteor-pi/src/pythonModules/meteorpi_model
python setup.py install
cd ../meteorpi_fdb
python setup.py install
cd ../meteorpi_server
python setup.py install
```

#### Set up the firebird database

```bash
cd /home/pi/meteor-pi/src/sql
sudo ./rebuild.sh
```

#### Set up nodejs (required by web interface)

Unfortunately nodejs is quite bleeding edge as software goes, and the packaged version in raspbian doesn't work too well. So it needs to be compiled from source. This may take 1-2 hours.

```bash
cd
wget https://nodejs.org/dist/v0.12.7/node-v0.12.7.tar.gz
tar xvfz node-v0.12.7.tar.gz
cd node-v0.12.7/
./configure
make
sudo make install
sudo npm update
sudo npm install npm -g
sudo npm install bower -g
cd /home/pi/meteor-pi/src/cameraWebsite
bower install
```

#### Set up web control interface for camera

```bash
sudo su
cd /etc/apache2/mods-enabled/
ln -s ../mods-available/rewrite.load
ln -s ../mods-available/ssl.conf
ln -s ../mods-available/ssl.load
```

Install the following file as `/etc/apache2/sites-available/meteorpi64.local.conf`, replacing all references to `meteorpi64` with the chosen hostname of your raspberry pi:

```
<VirtualHost *:80>
        ServerName meteorpi64.local
        RewriteEngine on
        ReWriteCond %{SERVER_PORT} !^443$
        RewriteRule ^/(.*) https://%{HTTP_HOST}/$1 [NC,R,L]
</VirtualHost>
<VirtualHost *:443>
        DocumentRoot /home/pi/meteor-pi/src/cameraWebsite/src
        ServerName meteorpi64.local
        SSLEngine On
        SSLCertificateFile    /home/pi/meteor-pi/www/meteorpi_cert.pem
        SSLCertificateKeyFile /home/pi/meteor-pi/www/meteorpi_cert.key
        WSGIPassAuthorization On
        WSGIDaemonProcess meteorapplication user=www-data group=www-data threads=5
        WSGIScriptAlias /api /home/pi/meteor-pi/www/meteorapplication.wsgi
        <Directory /home/pi/meteor-pi>
                WSGIProcessGroup meteorapplication
                WSGIApplicationGroup %{GLOBAL}
                Order allow,deny
                allow from all
        </Directory>
</VirtualHost>
```

Create an https for the web interface:

```bash
sudo pi
cd /home/pi/meteor-pi/www
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout meteorpi_cert.key -out meteorpi_cert.pem
```

Enable the website:

```bash
sudo su
a2ensite meteorpi64.local.conf
service apache2 restart
```

#### Run the observing code on boot

Edit the file `/etc/rc.local`. Insert the following lines before `exit 0`:

```bash
# Run Meteor Pi
/home/pi/meteor-pi/src/cameraControl/observe.sh &
```
#### Configure your installation

Edit the file `/home/pi/meteor-pi/installation_info.py`. You should enter the longitude, latitude and a name to use for your camera installation.

Note that every camera MUST have a unique name. Names for camera installations MUST NOT CONTAIN SPACES OR ACCENTED CHARACTERS.

If you plan to upload your observations to the official Meteor Pi servers, please contact us to be assigned a unique installation name. We usually separate words with dashes, and use names of the form `[town]-[surname]` for individuals, or `[town]-[institution]` for organisations. If somebody has multiple cameras we append "-2", "-3", etc, to the camera names.

The latitude and longitude you enter should be accurate to within 100 metres or so, but may be publicly visible if you upload observations to public servers. Individuals may wish to choose the coordinates of a road junction or park close to their home to avoid disclosing exactly where they live.

#### Set up a user account and export configuration

There are two python scripts you probably want to run at this stage.

The first is to create user logins for the camera web interface:

```bash
python /home/dcf21/camsci/meteor-pi/src/cmdLineAdmin/updateUser.py
```

You should leave the `roles` option as its default value of `user import admin` to give the account you create full administrative privileges. Run the script multiple times to create multiple logins. Note that you can create more account later through the web interface if required.

The second task is to configure your camera to upload its data to an external server, if required. Before you do this, you need to have added your log in details to the remote server to the file `installation_info.py` (see the previous step):

```bash
python /home/dcf21/camsci/meteor-pi/src/cmdLineAdmin/defaultExports.py
```

This will configure your camera to upload all events and images to the remote server. If you don't run this, the camera will simply not upload its data to any external location.

### Duplicating SD cards

Having following the steps above, if you want to make multiple copies of the setup, you should shut down the RPi and take an image of the SD card using `dd`:

```bash
dd if=/dev/mmcblk0 bs=1M count=4200 | gzip -c > meteorpi.img.gz
```

This can then be duplicated onto other SD cards:

```bash
gunzip -c meteorpi.img.gz | dd of=/dev/mmcblk0 bs=1M
```

Before using each image in a RPi, use `gparted` to expand the 4GB partition to fill the whole SD card.

Remember that you also need to edit the file `/home/pi/meteor-pi/installation-info.py` to give each camera a unique name.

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