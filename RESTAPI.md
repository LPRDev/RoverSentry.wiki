CherryPy supports a REST. Rover Sentry uses this rest API for access y the [RoverSentry WebApp](webapp). The following URLs are used to make REST calls to the RoverSentry CherryPy app:

# Rest API
* Status: <raspberrypi-ip>:9000/status
* Halt:  <raspberrypi-ip>:9000/halt
* Resume:  <raspberrypi-ip>:9000/resume
* Home:  <raspberrypi-ip>:9000/home
* Waypoints:  <raspberrypi-ip>:9000/waypoints


Example:
* curl 192.168.1.22:9000/status