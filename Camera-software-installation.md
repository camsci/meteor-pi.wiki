# Setting up a Raspbian image for a MeteorPi camera

These are the steps we follow to set up a Raspberry Pi 2 Model B to control a MeteorPi camera.

We start from the latest version of Raspbian (2015-05-05-raspbian-wheezy), which is available as a 3.2GB SD card image, e.g.:

```bash
wget http://downloads.raspberrypi.org/raspbian_latest
unzip 2015-05-05-raspbian-wheezy.zip
sudo dd bs=4M if=2015-05-05-raspbian-wheezy.img of=/dev/sdg
sudo sync
```

Just under 4GB of space is needed to install all the additional extra software which is needed, so the first thing I do is to plug the SD card into a Linux machine and use `gparted` to expand the Raspbian partition to 4GB. I don't make it any larger than this, because it's easier to duplicate onto other SD cards via `dd` if it's relatively small. But if you don't plan to duplicate this software image, you can expand the partition to fill the whole SD card.

Then I follow these steps:

* Boot up a Raspberry Pi into the SD card

* Set the user and root passwords:

```bash
passwd # Set user password
sudo su
passwd # Set root password
```

* Install required raspbian packages

```bash
apt-get update
apt-get dist-upgrade
apt-get install gpsd gpsd-clients libjpeg-dev libpng-dev libgsl0-dev vim git qiv screen mplayer libavutil-dev libavcodec-dev libavformat-dev libx264-dev scons firebird2.5-superclassic
dpkg-reconfigure firebird2.5-superclassic # automatically start firebird server
apt-get install libcairo2-dev libcfitsio3-dev libnetpbm10-dev netpbm python-pyfits python-scipy python-imaging python-dateutil python-pip swig ffmpeg python-setuptools python-virtualenv apache2 libapache2-mod-wsgi python-tornado python-flask avahi-daemon
insserv avahi-daemon
/etc/init.d/avahi-daemon restart
```

* Install all the dependencies of luvcview.

First it is necessary to pull source packages into the apt database. Do this by editing the file `/etc/apt/sources` and uncommenting the line which starts `apt-src`.

Then:

```bash
apt-get update
apt-get build-dep luvcview
```

* Set up network interface to Pi

Choose a hostname for your pi, e.g. `meteorpi64`.

This should be set in `/etc/hostname` and on one of the lines corresponding to 127.0.0.1 in `/etc/hosts`.

Once the Pi is rebooted, you should be able to log into it via the address `meteorpi64.local` or similar.

You now have two options. Either you can assign your Raspberry Pi a static IP address, or you can allow it to get its own address via DHCP.

1. DHCP

This should already be enabled by default. The file `/etc/network/interfaces` should contain the line:

```
iface eth0 inet dhcp
```

2. Static IP address

Edit the file `/etc/network/interfaces` and insert the lines:

```
iface eth0 inet static
address 192.168.1.62
netmask 255.255.255.0
gateway 192.168.1.1
```

* Pull code off github

```bash
cd
git clone https://github.com/camsci/meteor-pi.git
```

* Build code

```bash
cd meteor-pi
mkdir datadir
cd src/gnomonicStack/
./prettymake
cd ../videoProcess/
./prettymake openmax=1
```

* Set up rpi watchdog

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

* Install astrometry.net from source

```bash
cd
wget http://astrometry.net/downloads/astrometry.net-0.46.tar.bz2
tar xjf astrometry.net-0.46.tar.bz2
cd astrometry.net-0.46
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
* Set up firebird database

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
cd /home/pi/meteor-pi/
virtualenv virtual-env
source ./virtual-env/bin/activate
pip install fdb meteorpi_model meteorpi_fdb dateutil backports.functools_lru_cache
```

* Set up the firebird database

```bash
cd /home/pi/meteor-pi/src/sql
sudo ./rebuild.sh
```

* Set up nodejs (required by web interface)

Unfortunately nodejs is quite bleeding edge as software goes, and the packaged version in raspbian doesn't work too well. So it needs to be compiled from source:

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

* Set up web control interface for camera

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
cd /home/meteor-pi/www
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout meteorpi_cert.key -out meteorpi_cert.pem
```

Enable the website:

```bash
sudo su
a2ensite meteorpi64.local.conf
service apache2 restart
```

* Run the observing code on boot

Edit the file `/etc/rc.local`. Insert the following lines before `exit 0`:

```bash
# Run MeteorPi
/home/pi/meteor-pi/src/cameraControl/observe.sh &
```
* Configure your installation

Edit the file `/home/pi/meteor-pi/installation_info.py`. You should enter the longitude, latitude and name of your observing site. If you plan to upload your observations to the official MeteorPi servers, please contact us to be assigned a camera name.

We usually use names of the form `[town] - [surname]` for individuals, or `[town] - [institution]` for organisations.

Note that the latitude and longitude you enter should be accurate to within 100 metres or so, but may be publicly visible if you upload observations to public servers. We recommend that individuals may wish to choose the coordinates of a road junction or park close to their home, to avoid disclosing exactly where they live.

# Duplicating SD cards

Having following the steps above, I shut down the RPi, and take an image of the SD card using `dd`:

```bash
dd if=/dev/mmcblk0 bs=1M count=4096 | gzip -c > meteorpi.img.gz
```

This can then be duplicated onto other SD cards:

```bash
gunzip -c meteorpi.img.gz | dd of=/dev/mmcblk0 bs=1M
```

Before using in a RPi, use `gparted` to expand the 4GB partition to fill the whole SD card.

# Optional step: adding a hard disk to the setup

If you want to store your observations on an external hard disk, rather than on the SD card, these steps need to be followed.

* Add the external harddisk to file system table

Create a directory to mount the hard disk into:

```bash
mkdir -p /mnt/harddisk
```

Edit the file `/etc/fstab` and add this line:

```
/dev/sda1 /mnt/harddisk  ext4  defaults,noauto 0 0
```

The `noauto` setting is necessary to allow the Pi to boot up when the hard disk is not plugged in. However it does mean the software needs to check whether the hard disk is present. Possibly omit this setting in production systems.

* Link the external hark disk into the meteor-pi software installation

By default, the meteor pi software dumps its data files into a directory called `datadir` in the root of the git working copy. To get it to dump the data onto the hard disk rather than the SD card, create a symbolic link:

```bash
ln -s /mnt/harddisk/pi/ datadir
```

# Tom's Pi2

I've taken the latest Raspbian (2015-02-16-raspbian-wheezy) and built a custom kernel (now version 3.18.9-v7+) Note - on the pi2 the kernel image file is /boot/kernel7.img, so you need to either give your new kernel this name or, as I did, add a 'kernel=xxx' to the /boot/config.txt

I've removed a load of UI related packages:

````sh
# Remove LXDE desktop environment
sudo apt-get remove --purge desktop-base lightdm lxappearance lxde-common lxde-icon-theme lxinput lxpanel lxpolkit lxrandr lxsession-edit lxshortcut lxtask lxterminal
# Remove Wolfram engine, gets rid of 500mb of Mathematica
sudo apt-get remove --purge wolfram-engine
# Remove X - only do this if we don't want to install an alternative desktop
sudo apt-get remove --purge obconf openbox raspberrypi-artwork xarchiver xinit xserver-xorg xserver-xorg-video-fbdev x11-utils x11-common x11-session-utils 
````

I've installed Firebird 2.5 Super Server:
````sh
sudo apt-get install firebird2.5-super
# configure the server to actually run
sudo dpkg-reconfigure firebird2.5-super
````

...and the Python binding:
````sh
sudo apt-get install python-pip
pip install fdb
````

I've built node.js from source (version 0.12)
````sh
# Build dependencies
sudo apt-get install git-core git scons build-essential scons libpcre++-dev libboost-dev libboost-program-options-dev libboost-thread-dev libboost-filesystem-dev
# Check that this is the latest version of node!
wget http://nodejs.org/dist/v0.12.0/node-v0.12.0.tar.gz
tar -xzf node-v0.12.0.tar.gz
cd node-v0.12.0/
./configure
make
# Installs node and npm (the package manager)
sudo make install
````

Used NPM (Node Package Manager) to add a couple of dependencies, the `-g` flag is used to install a dependency globally rather than locally per project, node dependencies are versioned so this is safe.
````sh
# Firebird bridge
sudo npm install -g node-firebird
# Express web server libraries
sudo npm install -g express
````

## Note - images

It's easy to use the 'dd' command to pull an image from an SD card, but if you're anything like me and all your SD cards are at least 16Gb this gets a bit tedious as we're probably only using 3-4Gb of the space on them. Images can be shrunk, but it's a bit fiddly. There are some good instructions at http://softwarebakery.com/shrinking-images-on-linux (used for the truncate part, not sure about the loopback setup) and http://lnx.cx/docs/vdg/html/ch02s02.html (which I used to get gparted to talk to the file I'd dd'd from the card).