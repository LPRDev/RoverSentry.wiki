# Welcome to the RoverSentry wiki!
<a href="https://github.com/LPRDev/RoverSentry/blob/master/images/RoverSentry_1.png">
<img src="https://github.com/LPRDev/RoverSentry/blob/master/images/RoverSentry_small.png" align="right"></a>


# Project Setup
* [Parts list](partsList)
* [Software](Software)

# Architecture
* [Rover Mechanical Layout] (RoverLayout)
* [Rover Sentry SW Architecture](Architecture)
* [Rover Sensors](sensors)

##APM Specific Designs 
* [APM to Pi Communication](Ports)
* [APM Wiring](APM_Wiring)

# Project Development
* [Raspberry Pi Webapp](webapp)
* [Ardupilot software hack](APMSW)
* [UART Communications](UART_Communications)

# Rest API
* Status: <raspberrypi-ip>:9000/status
* Halt:  <raspberrypi-ip>:9000/halt
* Resume:  <raspberrypi-ip>:9000/resume
* Home:  <raspberrypi-ip>:9000/home
* Waypoints:  <raspberrypi-ip>:9000/waypoints


Example:
* curl 192.168.1.22:9000/status