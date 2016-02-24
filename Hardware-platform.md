# The Meteor Pi hardware platform

![Meteor Pi hardware design](images/hardware_diagram.png){:style="float:right;margin:8px;}
Most Meteor Pi observatories consist of a Watec 902H CCTV camera, connected to a Raspberry Pi 2 Mobel B, which analyses the video images in real time.

It is possible to use other CCTV cameras, or other models of computer, however our control software is optimised to work well of the above combination.

Many additional peripherals can be added to this basic set up, such as GPS receivers (to make sure the internal clock used to time stamp observations is very accurate), and USB hard disks to allow for large number of observations to be stored.

## Choice of camera

The Watec 902H is an ideal choice of camera for Meteor Pi because they are exceptionally sensitive in low-light conditions. Compared, to other security cameras, they are much better at picking up faint structures in the night sky. We have found that even other brands of supposedly high sensitivity cameras can perform disappointingly in dark conditions, owing to internal noise-suppression which also suppresses faint stars.

Specifically, three models of camera work well, in increasing order of price:

* Watec 902H

* Watec 902H2 Supreme

* Watec 902H2 Ultimate

The principle advantage of the latter cameras is greater configurability. These cameras have a gain control -- if this is set too low, the pictures tend to come out black. If this is set too high, they can be extremely noisy. Only the 902H2 Ultimate has a fully manual gain knob that allows a happy medium to be found. The 902H and 902H2 Supreme have switches that allow the gain to be set to "low" or "high". The high setting is best, but produces noisy images.

## Choice of computer

We designed Meteor Pi around a Raspberry Pi, because this is a low-cost low-power computer that it is quite easy to fit into a small waterproof box for mounting outdoors. Because it runs off a 5V power supply, we didn't need to worry about running mains electricity outdoors, and because of its low cost, we were relaxed about the possibility of weather damage.

However, our software does demand that the computer analyse a video feed in real time, and analogue CCTV cameras produce 25 frames per second. This means that the Raspberry Pi is pushed very close to the limit of its computational power. It is essential to use a quad-core Raspberry Pi 2 Model B -- currently the most powerful model available. Lesser Raspberry Pis don't have the computational power to run our code.

You can alternatively compile and run our code on many other platforms -- either other small ARM machines such as a BeagleBone, or a full-sized PC. You simply need to have some Linux-like environment in which you can run our Python and C code.

## Feeding the video signal into the computer

To feed the analogue video signal from the CCTV camera into the computer, we use an EasyCap USB video capture dongle. This appears to the computer as a webcam-like device,
albeit with a fixed frame rate of 25 frames per second, as dictated by the analogue video signal.

EasyCap dongles are readily available from many online retailers for £5-15. However, there is a complexity that these dongles come in many different versions, with entirely different electronics inside them. There are at least three different types, of which only one (Update: possibly two) are known to work well with a Raspberry Pi. See [this page](http://raspberry-at-home.com/video-grabber-for-raspberry-pi/) for more information (though it is a little out of date).

Specifically, the UTV007 variant works well. I have heard reports of people getting the STK1160 variant to work. Insofar as I know, nobody has managed to get the Somagic variant to work under Linux.

Unfortunately most online retailers don't advertise which version of the EasyCap dongle they are selling, so there can be a bit of pot luck in getting one that works. Luckily they're cheap enough that it's not too great a loss if the first one you buy doesn't work.

## Optional accessories

A USB GPS dongle can be a very useful addition. Meteor Pi observatories need to know where they are in order to make useful observations. This can be set up manually in the software's configuration files, but a GPS receiver ensures this is always set accurately, even when a camera is relocated.

Each observatory also needs to have an accurate clock, so that when they see a meteor they can record the time they saw it. However, the internal clocks of Raspberry Pis reset themselves when the computer is turned off. If they have an internet connection, they automatically use this on start-up to find out what the time is, but this may not be an option out of doors.

A GPS receiver ensures that the Raspberry Pi always has an accurate source of the current time, even when no internet connection is available.

In short, it's possible to survive without a GPS dongle attached to your system, but it makes life a lot easier.