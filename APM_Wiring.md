# Overview
The Raspberry Pi interfaces with the PIR (infrared) and Ultrasonic sensors. It will poll the sensors and send commands to the Autopilot module. The sensors use 4 pin connectors and the corresponding connectors on the pi will use the proto board with cables to interface with the sensor. The cabling and board connections are as follows:

<img src="https://github.com/LPRDev/RoverSentry/blob/master/images/RoverSentryCables.png" width="70%"  height="70%" >


# Cabling
|      Cable          | From        |  To               |        Cable image       |
|---------------------|-------------|-------------------|--------------------------|
| 4-Pin/I2C Connector | Proto Board | HC-SR501 PIR (heat sensor) | <img src=http://ecx.images-amazon.com/images/I/31t%2BNrrz%2BjL.jpg width="20%"  height="20%" > |
| 4-Pin/I2C Connector | Proto Board | HC-SR04 (distance sensor) | <img src=http://ecx.images-amazon.com/images/I/31t%2BNrrz%2BjL.jpg width="20%"  height="20%" > |
| 3 pin Servo Extension Lead Wire Cable | Radio Control Receiver | APM | <img src=http://ecx.images-amazon.com/images/I/71FDRnDVzgL._SY355_.jpg width="20%"  height="20%" >|
| 2 pin Dupont cable | Proto Board | APM | <img src=http://g03.a.alicdn.com/kf/HTB1167FIpXXXXbBXFXXq6xXFXXX4/50pcs-lot-200mm-Female-to-Female-2-Pin-Jumper-Wire-Dupont-Cable-20cm-Dual-female-2pin.jpg_640x640.jpg width="20%"  height="20%" > |
| Power breakout cable | Lipo Battery | APM, RC Motor |  <img src=http://copter.ardupilot.com/wp-content/uploads/sites/2/2012/12/3DR-current-sensor-top.jpg width="20%"  height="20%" > |
| 15 pin FFC cable  | Arducam |  Raspberry Pi ||

# RC Car Cable connections

Follow the Rover [APM2.x Wiring and Quick Start](http://rover.ardupilot.com/wiki/rover-apm2-setup/) at rover.ardupilot.com. It outlines how to connect the ASC (RC motor), Rc reciever, and APM module using the 3 pin Servo Extension Lead Wire Cables:
<img src=http://rover.ardupilot.com/wp-content/uploads/sites/4/2013/02/rcsetup.jpg width="70%"  height="70%" >
  
Its useful to keep in mind that ground (the black wire) is always on the outside when connecting the cables to the APM: 

<img src=http://api.ning.com/files/7gJ8RTmrnX0RQ0QYtDZg5U4zzX4Thg2B-Fj-e6jzBlnDNR8U8pOpbF*iHcnrDd9XnS*QtONEwoBV5TOJN5AnStV*xXiTBD6q/POwerRails.png width="30%"  height="30%" >

# Proto board
The [Raspberry pi proto board](http://www.tinyosshop.com/image/cache/data/Raspberry%20PI/B+prototyping%20shield-2-600x600.jpg) was used to mount connectors for the Raspberry pi cabling. This drawing depicts the connection between the raspberry pi and the proto type board connectors:  

<table width="100%" border="0" cellspacing="0" cellpadding="0">
  <tr>
    <td width="50%" align="left">
<img src="https://github.com/LPRDev/RoverSentry/blob/master/images/Pi_Proto_Front.png" width="50%"  height="50%" >

</td>
    <td align="right">
<img src="https://github.com/LPRDev/RoverSentry/blob/master/images/PI_Proto_Back.png" width="50%"  height="50%" >
</td>
  </tr>
</table>

# APM UART mod

The APM 2.6 did not expose the UART needed for Pi to APM communications. This required a hole to be cut in the APM casing above the UART pins. A two pin header needed to be soldered into the holes for the UART as shown in the picture below:

<img src="https://github.com/LPRDev/RoverSentry/blob/master/images/APM_26_UART_Connector_mod.jpg" width="50%"  height="50%" >
