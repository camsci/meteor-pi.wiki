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

