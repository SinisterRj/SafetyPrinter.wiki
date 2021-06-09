There are several commands to controll and receive status updates from your Safety Printer MCU. These commands can be sent via "terminal" on Octoprint plug-in or directly via serial connection. The protocol is very simple, being the computer the Master and the Safety Printer MCU a slave. The Safety Printer MCU (slave) just answers computer's (master) requests.

**Warning:** If you are programming a new interface for Safety Printer, avoid to make many requests with a small period of time in between them. Remember that the Safety Printer MCU is a modest CPU and can do only one thing at the time. Every time that you request an updated status its stops printer monitoring to answer. One request per second is a good number.

The are two type of commands:
* "Commands" that make changes in the Safety Printer MCU, all started by "C" letter;
* "Requests" that asks for updated information about the Safety Printer MCU and its sensord, all started by "R" letter.

All commands must start with "&lt;" and finish with "&gt;", can have up to 4 argumments and they aren't case sensitive. The basic syntax is:

`<argument1 argument2 argument3 argument4>`

***

**Warning:** Before start using commands be aware that no commands asks user for confirmation and any misconfiguration can shutdown your printer in the middle of a print or disable a safety function. So it's recommended to use commands only when printer is not printing and test the changes to validate it after it's done.

## Available Commands:
### C1: Reset trip (shutdown) condition.
Syntax: `<C1>`

### C2: Serial TRIP.
Syntax: `<C2>`

### C3: Enable or disable sensor(s)
Syntax: `<C3 A1 A2>`\
... where:\
A1: the sensor index number or "all" to change all sensor enable status at once;\
A2: "on" or "off" to enable os disable A1 sensor.\
\
Example:\
&lt;C3 1 off&gt;\
Disables sensor 1.\

### C4: Change sensor alarm set point
Syntax: `<C4 A1 A2>`\
... where:\
A1: the sensor index number;\
A2: new alarm Set point.\
\
Example:\
&lt;C4 0 290&gt;\
Changes sensor 1 alarm set point to 290ºC\
\
&lt;C4 1 0&gt;\
Changes sensor 1 alarm set point to 0 (digital off signal)\

### C5: Save changes to EEPROM
Syntax: `<C5>`

### C6: Turn printer on/off.
Syntax: `<C6 A1>`\
... where:\
A1: "on" or "off" to respectively turns printer ON or OFF.\
\
Example:\
&lt;C6 off&gt;\
Turns printer off.\

### C7: Change sensor shutdown timer (time delay between an alarm status is detected and the shutdown action)
Syntax: `<C7 A1 A2>`\
... where:\
A1: the sensor index number;\
A2: new shutdown timer in miliseconds.\
\
Example:\
&lt;C7 0 500&gt;\
Changes sensor 1 shutdown timer to 500 ms.\
\

### C8: Return sensor(s) enabled status and alarm set point and timer to standard values (defined when firmware was compiled).
Syntax: `<C8 A1>`\
... where:\
A1: the sensor index number or "all" to change all sensor at once;\
\
Example:\
&lt;C3 1 off&gt;\
Disables sensor 1.\
***

## Available Requests:
### R1: Return sensor updated status.
Syntax: `<R1>`\
Answer format: "R1:[Interlock Status]{#[Index Number],[Enabled],[Alarm Active],[Actual Value],[Alarm Set Point],[Spare1],[Spare3]}"\
PS: Part between braces {} will be repeated for each sensor registered in the firmware.

### R2: Return sensor labels an types.
Syntax: `<R2>`\
Answer format: "R2:{#[Index Number],[Label],[Type],[Spare2],[Spare4]}"\
PS: Part between braces {} will be repeated for each sensor registered in the firmware.

### R3: Return sensor information for humans.
Syntax: `<R3>`

### R4: Return firmware version and release date.
Syntax: `<R4>`