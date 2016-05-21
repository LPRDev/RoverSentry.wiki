[Dronekit](http://python.dronekit.io/) will be used to handle the communications between the raspberrypi and the APM 2.0 module. It provides the provides an API that allows the raspberry pi (referred to as a "Companion Computer") to use the mav-link protocol to communicate with the ardupilot software running on the APM 2.0.  

Dronekit installation on the Raspberry Pi: (from [droneapi-tutorial](http://ardupilot.org/dev/docs/droneapi-tutorial.html))
```
sudo apt-get update 
sudo apt-get install python-numpy python-opencv python-serial python-pyparsing python-wxgtk2.8 python-dev
pip install droneapi
```
# Useful references
* [Mavlink overview](MAVLink Micro Air Vehicle Communication Protocol)
* [Dronekit API reference](http://android.dronekit.io/javadoc/index.html?overview-summary.html)
* [Mavlink Commands](https://pixhawk.ethz.ch/mavlink/)
* [MavLink Tutorial for Absolute Dummies](http://dev.ardupilot.com/wp-content/uploads/sites/6/2015/05/MAVLINK_FOR_DUMMIESPart1_v.1.1.pdf)
