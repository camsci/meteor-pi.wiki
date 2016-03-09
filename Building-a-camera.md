# Building your own Meteor Pi camera

This page outlines the steps required to set up a Meteor Pi camera.

* First you need to buy all the bits in our [bill of materials](Bill-of-materials).

* Our [hardware platform](Hardware-platform) page describes how they fit together.

* Our [software setup](Software-setup-rpi) page describes how to make an SD card image for your Raspberry Pi.

* Before you start observing, you will need to tune the focus and automatic gain of your camera. If you set the gain
too high, your images will be very noisy. If you set it too low, your images will be very dark.

* Using the tools in the `diagnostics` directory of our source tree, you can turn the camera on/off and see a live view
of what the camera can see.

* It is possible to focus your camera in the daytime, or at night time, providing you have a distant object that you
can use as a target.

* The gain control needs to be set on a dark clear night. If you turn it too low, you will find your pictures are
almost black. If you turn it too high, you will find your pictures are extremely noisy (like a badly tuned
analogue television set). When using a Watec 902H2 Ultimate, you should aim to set the gain so that you can see
a good number of stars. For maximum sensitivity to faint meteors, a significant amount of noise is tolerable, but it
should not be so great that the stars are disappearing into the noise. On the Watec 902H and 902H2 Supreme, only
two or three discrete gain settings are available. You should err on the side of higher gain rather than lower, but
you may suffer extremely noisy pictures.

* You should run the script `cmdLineAdmin/deployPi.py` to set up all the local configuration settings for your
camera. Alternatively, you may want to look at all the scripts that are called by this process and run then
manually yourself.

* Assuming everything has worked, you should now have a working Meteor Pi camera!