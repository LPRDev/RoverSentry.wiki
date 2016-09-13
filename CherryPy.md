# Problem:
Dronekit vehicle connection takes about 15 seconds to establish communications with the APM module and needed a method of receiving calls from the RoveSentry web app.
One option was to look for simple Restful web server that could take care of the dronekit connection and provide an easy way to send messages to it.

# CherryPy
Enter [CherryPy](http://www.cherrypy.org/), which is a minimalist web server written in python. 
It can be used to provide a simple web page and also supports [Rest Calls](RESTAPI) 
for each of the methods exposed as a web service. The web page is very primitive so it does not replace the RoverSentry Web app. it compliments it.  

Since the Uv4L video streaming sevice uses port 8080 (which is also the default for CherryPy) the CherryPy port was relocated to port 9000. So to acess the page use:
```
http://RaspberryPyaddress:9000
```
# RoverySentry CherryPy Application
The RoverSentry CherryPy app starts when the Raspberry Pi powers up. If the APM module is not connected or fails to operate it will display an error message (see screenshots below). Once APM communication is established the main age is displayed with the following services available:

* ___Status___: Displays all available ArduPilot parameters and settings. These mimic the parameters found on Mission Planner and APM Mission Planner 2.
* ___Halt___: Stops the RoverySentry.
* ___Resume___: Starts or Resumes the RoverySentry after a powerdown or a Halt.
* ___Home___: Return to the Home Location (Warning Ardupilot sets this when the device is powered on)
* ___SetHome___:Sets Home to the current location.
* ___Set Next___: Sends the RoverSentry to the selected waypoint
* ___Waypoints___: Displays all current Waypoints in the mission.
* ___Exit___: Closes Down CherryPy. Warning you may have to restart the RaspberryPy to strtup the CherryPy service again.


# Screen Shots

![RoverSentry CherryPy page](https://github.com/LPRDev/RoverSentry/blob/master/images/Cherrypi/cherrypi_app1.png)
![RoverSentry CherryPy Connection Error](https://github.com/LPRDev/RoverSentry/blob/master/images/Cherrypi/cherrypi_app_error.png)
![RoverSentry CherryPy Status](https://github.com/LPRDev/RoverSentry/blob/master/images/Cherrypi/cherrypi_status.png)
![SRoverSentroy CherryPy Waypoints](https://github.com/LPRDev/RoverSentry/blob/master/images/Cherrypi/cherrypi_waypoints.png)

# Startup
Placing a call into the dronekit_init.py within /etc/rc.local was the easist method of getting the CherryPy server up on startup.
Note: That because the dronekit takes 15 seconds to get a veihicle connection, the web page is not avialble for 15 seconds or so after the RaspberryPy starts (wich takes about 30 seconds on a RaspberryPy2 booting to a command line).