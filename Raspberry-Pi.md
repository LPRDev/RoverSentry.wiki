# Setup

## Raspberry Pi Setup
1. Install [Raspian Jesse](https://www.raspberrypi.org/downloads/raspbian/) on the Raspberry Pi 2 (one should work but the video will be slower)
1. Install Apache 2 (sudo apt-get Apache2)
1. Install the [UV4l user space PiCam driver and streamer](http://www.linux-projects.org/modules/sections/index.php?op=viewarticle&artid=14)
1. Install Samba (see [samba](Samba) page). Useful for transferring files to/from the Roversentry.
1. Install [Dronekit](Dronekit). 


## Power 
Power can be supplied to the Raspberry Pi via the micro USB port. Any portable 5v charging battery that at least 6000 mah will probably suffice. These are cheap and widely available for charging iPods and other portable devices. Use of Velcro to secure the battery to the RoverSentry is recommended.  

Note that the Raspberry Pi (by default) only supplies 600 milliamps to the USB ports. You can change the current supplied to the Pi's USB ports to 1.2 amps by editing the file /boot/config.txt and adding the line max_usb_current=1 to the end of the file.
