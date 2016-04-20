# The Meteor Pi hardware platform

The cameras we use for Meteor Pi are similar to those used by amateur
astronomers who specialise in taking videos of shooting stars.

We feed the video footage into a Raspberry Pi 2 Model B, which analyses it in
real time. It takes long-exposure photographs every 30 seconds (by averaging a
large number of frames from the video camera), and is also motion sensitive. It
records video clips of moving objects, together with a log of their recorded
positions in the camera's field of view over time..

The image below shows what a Meteor Pi camera installation might look like:

![A Meteor Pi camera](images/IMG_20150316_160453.jpg)

The CCTV housing around the camera is essential to protect it from the
elements. We typically use a Genie TPH4000 housing, which is a bit larger than
necessary, but meets the IP67 rating of weather-proofing.

Weather-proofing is important, because our cameras point at an angle that most
CCTV cameras are not designed to do, angled above the horizontal. Cases that
are rated to lower IP65 or IP66 standards (i.e. most very cheap CCTV
enclosures) are designed to withstand jets of water coming from above, but
cannot stand complete immersion. A rating of IP67 means that the camera can be
fully immersed in water and remain dry inside. If they're installed properly,
this should mean they don't leak when pointed at unexpected angles.

## The electronics box

In the image shown above, we've chosen to mount the Raspberry Pi and supporting hardware
outdoors in a water-tight box.  However, we more typically keep it indoors and
run the cable to the camera through a wall or window.

Below is a block diagram of the electronic setup:

![Meteor Pi hardware design](images/system_diagram.png)

The key elements are as follows:

* A GPS dongle is required in any systems where the Raspberry Pi does not have
a permanent internet connection. It is optional otherwise. The system clocks in
Raspberry Pis reset when power is removed, and it is essential that our systems
know the time (otherwise they don't know when to observe). They can do this
automatically, either by accessing internet time servers, or using a GPS
dongle. Installing a GPS dongle also means that your observations are
guaranteed to have the correct latitude and longitude associated with them.

* A relay is used to disconnect the 12V power supply from the camera when it is
not observing. This is essential as the sensitive cameras we use can be damaged
if they're left pointing at the Sun for long periods. When power is
disconnected, their shutters close, protecting the sensor. It is unlikely to be
a problem if the camera is pointed at the Sun occasionally, but long term
exposure is likely to lead to poor images.

* A USB dongle is used to convert the analogue video signal from the CCTV
camera into a webcam-like device that the Raspberry Pi can capture images from.
We use "EasyCap" dongles, which are widely available from online retailers for
£5-£10.

Unfortunately, there are many Chinese manufacturers who sell these dongles,
with a wide variety of different chipsets. Some of these are
Raspberry-Pi-compatible, while others don't have Linux drivers. To add to the
annoyance, the dongles are completely indistinguishable until you plug them in,
and very few online retailers specify what version they are selling. They
probably don't know themselves. We've found that trial and error is the only
way to find a dongle that works, but luckily as they're cheap compared to other
parts of a Meteor Pi system, this is possible without breaking the bank.

You can find more information about the issue
[here](http://raspberry-at-home.com/video-grabber-for-raspberry-pi/).

* You will need some storage on your Raspberry Pi to keep your observations on.

We recommend against using a hard disk, as we've found these can fail very
quickly if exposed to large temperature changes out of doors. However large SD
cards are now available in 32 GB and 64 GB sizes very cheaply. Our cameras
typically generate around 250 MB of data each night, and so these cards can
hold many weeks of observations.
 
Our software includes an automated facility to export observations to a remote
server each day (or whenever an internet connection is available). We recommend
that you use this, and so it does not matter if the SD card in your camera
itself can only hold a few weeks of observations.


## Choice of camera

The cameras used in Meteor Pi observatories need to meet certain criteria:

* They need to have high frame rates, e.g. 25 frames per second.

* They need to be very light sensitive.

The reason we need a high frame rate is that shooting stars typically come and
go within 0.2 to 0.5 seconds. We cannot track their paths across the sky unless
they are recorded in multiple frames of video.

Most cameras can see very little in a 1/25th second exposure, and so a very
good sensor is required.

We follow the example of many amateur meteor-spotting groups in using the Watec
902H series of cameras.

Specifically, three models of camera work well, in increasing order of price:

* Watec 902H

* Watec 902H2 Supreme

* Watec 902H2 Ultimate

The principle advantage of the latter cameras is greater configurability. All
of these cameras have a gain control -- if this is set too low, the pictures
tend to come out black. If this is set too high, they can be extremely noisy.
Only the 902H2 Ultimate has a fully manual gain knob that allows a happy medium
to be found. The 902H and 902H2 Supreme have switches that allow the gain to be
set to "low" or "high". The high setting is best, but produces noisy images.

They are much better at picking up faint structures in the night sky than other
security cameras. We have found that even other brands of supposedly high
sensitivity cameras can perform disappointingly in dark conditions, owing to
internal noise-suppression which also suppresses faint stars.


## Choice of computer

We designed Meteor Pi around a Raspberry Pi, because this is a low-cost
low-power computer that it is easy to fit into a small waterproof box for
mounting outdoors. Because it runs off a 5V power supply, we didn't need to
worry about running mains electricity outdoors, and because of its low cost, we
were relaxed about the possibility of weather damage.

However, our software does demand that the computer analyse a video feed in
real time, and analogue CCTV cameras produce 25 frames per second. This means
that the Raspberry Pi is pushed very close to the limit of its computational
power. It is essential to use a quad-core Raspberry Pi 2 Model B or better.
Lesser Raspberry Pis don't have the computational power to run our code.

We believe our software should also run fine on a Raspberry Pi 3, but we have
not tested this.

You can alternatively compile and run our code on many other platforms --
either other small ARM machines such as a BeagleBone, or a full-sized PC. You
simply need to have some Linux-like environment in which you can run our Python
and C code.

