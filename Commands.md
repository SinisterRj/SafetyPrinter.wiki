There are several commands to controll and receive status updates from your Safety Printer MCU. These commands can be sent via "terminal" on Octoprint plug-in or directly via serial connection. The protocol is very simple, being the computer the Master and the Safety Printer MCU a slave. The Safety Printer MCU (slave) just answers computer's (master) requests.

Warning: If you are programming a new interface for Safety Printer, avoid to make many requests with a small period of time in between them. Remember that the Safety Printer MCU is a modest CPU and can do only one thing at the time. Every time that you request an updated status its stops printer monitoring to answer. One request per second is a good number.

The are two type of commands:
* "Commands" that make changes in the Safety Printer MCU, all started by "C" letter;
* "Requests" that asks for updated information about the Safety Printer MCU and its sensord, all started by "R" letter.

All commands must start with "&lt;" and finish with "&gt;", can have up to 4 argumments and they are case insensitive. The basic syntax is:

_&lt;argument1 argument2 argument3 argument4&gt;_

## Available Commands:
### C1: Reset trip (shutdown) condition.
Syntax: &lt;C1&gt;

### C2: Serial TRIP.
Syntax: &lt;C2&gt;

### C3: Enable or disable sensor(s)
Syntax: &lt;C3 A1 A2&gt;`</br>`
where:`</br>`
A1: the sensor index number or "all" to change all sensor enable status at once;`</br>`
A2: "on" or "off" to enable os disable A1 sensor.`</br>`
Example:`</br>`
&lt;C3 1 off&gt;`</br>`
Disables sensor 1.

### C4: Change sensor alarm set point
Syntax: &lt;C4 A1 A2&gt;
where:
A1: the sensor index number;
A2: new alarm Set point.
Example:
&lt;C4 0 290&gt;
Changes sensor 1 alarm set point to 290ºC
&lt;C4 1 0&gt;
Changes sensor 1 alarm set point to 0 (digital off signal)

### C5: Save changes to EEPROM
Syntax: &lt;C5&gt;

### C6: Turn printer on/off.
Syntax: &lt;C6 A1&gt;
where:
A1: "on" or "off" to respectively turns printer ON or OFF.
Example:
&lt;C6 off&gt;
Turns printer off.


## Available Requests:
### R1: Return sensor updated status.
Syntax: &lt;R1&gt;
Answer format: "R1:[Interlock Status]{#[Index Number],[Enabled],[Alarm Active],[Actual Value],[Alarm Set Point],[Spare1],[Spare3]}
PS: Part between brackets ({}) will be repeated for each sensor registered in the firmware.

### R2: Return sensor labels an types.
Syntax: &lt;R2&gt;
Answer format: "R2:{#[Index Number],[Label],[Type],[Spare2],[Spare4]}
PS: Part between brackets ({}) will be repeated for each sensor registered in the firmware.

### R3: Return sensor information for humans.
Syntax: &lt;R3&gt;

### R4: Return firmware version and release date.
Syntax: &lt;R4&gt;