# Architectural Overview
The RoverSentry software is comprised of open source and custom software running on both the APM2.6 and a Raspberry Pi 2. Whenever possible open source software was used to provide camera, sensor, or GUI services. Custom software was necessary to bridge the APM and Raspberry Pi boards and provide a command set to allow the RoverSentry web app to provide control over the ArduRover Firmware. The modules of code needed to provide the control is shown below:

![Rovery Sentry Architecture](https://github.com/rwreinert/RoverSentry/blob/master/images/RoverySentryArch.png)

# Raspberry Pi SW
The Raspberry Pi utilized the following open source packages:
* [Rapsbian Jesse Operating System](https://www.raspberrypi.org/) that provides wifi via a USB wifi adapter. 
* [Apache2](https://httpd.apache.org/docs/2.4/) to run the RoverSentry web application.
* [UV4l](http://www.linux-projects.org/modules/sections/index.php?op=viewarticle&artid=14) to provide live camera streaming and camera snapshots.
* [Dronekit](Dronekit) for RaspberryPi to APM communications
* Bootstrap


Custom SW developed for the Rover Sentry consists of the following modules:

* __Rover Web App__ : A custom web application written in php to provide a web interface for the RoverSentry. It provide a live video feed, picture snapshot control, and a gallery capability to view images taken by the RoverSentry. It also provides control over the ArduRover firmware (via the CherryPy web app) and provides a set of control buttons that send commands to the ArduRover Firmware (e.g. start, pause, continue, abort mission, interrogate, etc).
* __CherryPy Web App__ : A custom web application that provides a REST API for controlling the rover. It also manages Dronekit startup and usage. CherryPy only provides primitive GUI support so the Rover Web app handles the complex GUI aspects (Video, snapshots, etc). The CherryPy does provide a basic GUI found on port 9000. 
* __Sonar app__ : A modified c++ module that utilizes opensource libraries for interfacing to the HC-06 sonar sensor.
* __PIR app__ : A modified c++ module that utilizes open source libraries for interfacing to the PIR heat sensor.   

# AutoPilot Controller Module SW (APM 2.6)

* [__ArduRover firmware__](https://github.com/diydrones/ardupilot) Note that Ardupiot no longer support the APM2.6 module: This firmware was modified by RoverSentry (refer to the [ardupilotRS](https://github.com/LPRDev/ardupilotRS) project) to provide control via the APM 2.6 Controller. 

