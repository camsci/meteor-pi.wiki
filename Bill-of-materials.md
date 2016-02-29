
This page lists the parts needed to build a Meteor Pi installation.

The total cost of the bits below is currently £470.

* Watec 902H2 ultimate camera
  - Widely available on eBay for around £270 each or £250 each for 10

* Lens
  - We recommend using a wide-field lens so that your camera can see as much of the sky as possible.
  - We usually use VF-DCD-AI-3.5-18-C-2MP from stock optics
  - £55.90 each

* CCTV camera housing
  - You will need a weather-proof housing to mount your camera inside.
  - Many cheap CCTV enclosures are only rated to IP66, rather than IP67. This means that the enclosure is splash-proof,
  but not completely water-tight. These enclosures may begin to leak if pointed upwards, which they are not designed to
  do.
  - We recommend using a Genie TPH4000. These cost around £40 new, but are often available on eBay for significantly
  less.

* Raspberry Pi 2
  - Widely available for a little under £30 each.

* Local storage: SD card
  - Large capacity SD cards are now available very cheaply. However, beware of very cheap sellers who may be selling
  dubious hardware.
  - We typically use 64GB SD cards, which can comfortably hold a few months of observations. These can be bought for
  around £15.
  - You may want to buy a spare or two, as we have found they often wear out through repeated use.

* Relay board for turning camera on/off
  - These can be bought from eBay for around £5. They can be controlled from the GPIO lines of the Raspberry Pi.

* Easycap USB frame grabber
  - This is needed to convert the analogue video signal from the Watec CCTV camera into a digital signal that the
  Raspberry Pi sees as a webcam-like device.
  - Widely available for £5-15
  - A bit random as only some of these work, and you can't tell until you have one
  - http://www.ebay.co.uk/itm/New-Easy-Cap-VHS-To-DVD-Audio-Video-Converter-Capture-Card-Adapter-USB-UK-Stock-/301558215736?pt=LH_DefaultDomain_3&hash=item4636453438

* Power supply
  - Any 12 volt power supply will do. Note that the camera requires a 12V supply, while the Raspberry Pi requires a 5V supply.
  - These are widely available for £15

* DCDC converter
  - This is needed to generate a 5V supply for the Raspberry Pi from a 12V input (assuming you want to power both the
  computer and the camera from a single 12V supply)
  - These are readily available for £5
  - http://www.ebay.co.uk/itm/Dual-Double-2-USB-DC-DC-Car-Converter-Module-12V-To-5V-3A-15W-Power-Adapter-/391095264619?pt=LH_DefaultDomain_3&hash=item5b0f18256b

* Cables
  - If the camera is to be mounted separately from the Raspberry Pi, you will need a high quality coax cable to run the
  analogue video signal (and power) between the two. Note that the camera produces an analogue video signal, and long
  lengths of cable will be prone to radio pick-up (generating a wavy-line pattern across the video) if they are not
  well-shielded high-quality cables.

* USB GPS receiver
  - This is strictly optional, but does mean that your Meteor Pi camera will always have a good time signal, and know
  exactly where it is.
  - Widely available for around £35
  - For example: http://www.amazon.co.uk/GlobalSat-BU-353S4-Receiver-PORTABLE-RECEIVER/dp/B00F437ALU/ref=sr_1_2?ie=UTF8&qid=1434668661&sr=8-2&keywords=usb+gps

