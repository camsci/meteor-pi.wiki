# The Meteor Pi software platform

The Meteor Pi control software can be found in this GitHub repository, under the directory `src`. It is a mixture of C code and python, and is designed to run under Linux-like environments.

Instructions are available [elsewhere](Software-setup-rpi) for how to set it up.

When the software it activated, it works out the camera's location -- either using a GPS dongle, or using a pre-programmed location -- and the current time.

It calculated sunrise and sunset times for its current location, and plans when to switch on and switch off. It is designed to start observing 20 minutes after sunset, and finish observing
20 minutes before sunrise.

## Night-time operation

During the hours of darkness, a C program runs on the Raspberry Pi which analyses the video received from the camera. It takes still exposures every 30 seconds, and also monitors the video for moving objects of interest.

While the system is observing, system memory and CPU cycles are quite tight on a Raspberry Pi. A quad-core Raspberry Pi 2 Model B will typically run with 80% of its RAM being used, and a similar proportion of its CPU.

During this time, the data recorded by the camera is stored in a raw form, as there is not time to compress it.

## Day-time operation

At dawn, the camera switches into a different mode of operation.