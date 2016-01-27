# Overview
The raspberry pi will communicate with the Ardupilot (or equivalent module) using serial_request.py. The program will send commands 'Pause' and 'Resume' across to the navigation module using the UART.

Once prompted, serial_request.py will continuously send out a command until it receives an acknowledge statement back through the UART. If it receives no acknowledgement within the time limit specified by timeout_limit, it will exit.

On the other end, the receiving module will receive the command (one character, 0 for halt or 1 for resume). ****It must write back some string for serial_request to acknowledge.****
# Use
Run the program using:

python serial_request.py < option >

where valid options are:
* __pause__ : Stop the Rover immediately.
* __resume__ : Resume operation after a pause.

# Serial settings
ser = serial.Serial(

        port='/dev/ttyAMA0',
        baudrate = 115200,
        parity=serial.PARITY_NONE,
        stopbits=serial.STOPBITS_ONE,
        bytesize=serial.EIGHTBITS,
        timeout=5
)
# Return on Exit

| Response Value |     Meaning               |
|----------------|---------------------------| 
|    1           | Command successfully sent |
|    2           | Waited to long for a response|