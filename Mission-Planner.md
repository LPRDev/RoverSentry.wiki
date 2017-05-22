[Mission Planner](http://ardupilot.org/planner/index.html) is a full-featured ground station application for the ArduPilot open source autopilot project. Mission Planner can be used to load the waypoints (GPS coordinates) for RoverSentry to take when its mission is started.

# The Mission
Find the location of the property you want RoverSentry to patrol  and enter the gps coodinates on the coordinates the Action Pane (right hand column) of the Flight Plan page (hint use [google maps](http://www.gps-coordinates.net/) and enter the address to find the coordinates). Zoom in to find the property (Mission Planner uses Google Maps to display a satellite image of the property.  Then Click individual points on the path you want to take (each point becomes a "waypoint" on the mission.). When you're done it should look something like this:

<img src="https://github.com/LPRDev/RoverSentry/blob/master/images/Mission%20Planner/MissionPlanner_1.jpg" width="60%"  height="60%" >

The radius of the waypoint is in meters. If you have to navigate through narrow obstacles it is important to set the radius to 1 or 2.
<img src="https://github.com/LPRDev/RoverSentry/blob/master/images/Mission%20Planner/MissionPlanner_WPRadius.png" width="75%"  height="75%" >

Once you are done mapping out your mission connect your RoverSentry to your PC running the Mission Planner and click on the "Write Wapypoints" Button on the menu on the right hand of the Flight Plan page.

# RoverSentry specific settings 
The mounting of the APM module on the RoverSetry required the reverse checkbox when calibrating the RC controller with the APM Module:
<img src="https://github.com/LPRDev/RoverSentry/blob/master/images/Mission%20Planner/MissionPlanner_RadioCalibration2.png" width="60%"  height="60%" >
##Parameters
Rear centered weight distribution coupled with a very high acceleration causes the rover to tip backward when it starts. Modifying the following acceleration, speed, and slew parameters will prevent this from happening:

<img src="https://github.com/LPRDev/RoverSentry/blob/master/images/Mission%20Planner/MissionPlanner_parametermod2.png" width="40%"  height="40%" >
<img src="https://github.com/LPRDev/RoverSentry/blob/master/images/Mission%20Planner/MissionPlanner_parametermod1.png" width="40%"  height="40%" >
<img src="https://github.com/LPRDev/RoverSentry/blob/master/images/Mission%20Planner/MissionPlanner_parametermod4.png" width="40%"  height="40%" >
<img src="https://github.com/LPRDev/RoverSentry/blob/master/images/Mission%20Planner/MissionPlanner_parametermod3.png" width="40%"  height="40%" >
