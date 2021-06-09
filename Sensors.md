You can use any kind of sensor you want to be part of your Safety Printer System, but keep in mind that any sensor must be EFECTIVE to indicate a disturbance on printing. The system must be simple to develop its safety functions well and any added sensor will be a extra point of failure and possible spurius shutdown actions (when any defect in the sensor triggers the shutdown action even with a normal operation condition). Keep in mind also that any sensor or alarm can create a scenario that is more dangerous than the original one (i.e. there is no point using automatic CO2 fire extinguishers that will reduce O2  

***

**Warning:** Before start using commands be aware that no commands asks user for confirmation and any misconfiguration can shutdown your printer in the middle of a print or disable a safety function. So it's recommended to use commands only when printer is not printing and test the changes to validate it after it's done.

## Prevention Sensors:
These sensors are preferable because they detects any unnormal operation condition and shutdown the printer BEFORE any accident happens (like printer firing up). The most important thing about these kind of sensor is that they monitors a physical variable that changes over its normal operational condition. It means that it will trigger the alarm as a CONSEQUENCE of a problem, alerting the user that something is wrong. When this happens, is up to USER to investigate the CAUSE of the problem. There is no meaning on simply reset the trip and restart the printer when any prevention sensor alarm is triggered. You MUST find the root CAUSE of the problem first!

### Hot End temperature sensor
This will include a second (redundant) temperature sensor in your hot end. The sensor must resist and read accurately the temperature in a range over the maximum operation temperature. The Marlin (one of the most used 3D printer firmwares) default hotend max temp. is 275ºC. We selected a NTC 100K 3950 thermistor that can measure temperatures up to 300ºC and is vastly used in 3D printers Hot Ends. But if your printer has a greater maximum temperature another kind of sensor must be used. More information about these sensors and its use on 3D printers can be found at [RepRap Wiki](https://reprap.org/wiki/Thermistor).

## Mitigation Sensors:
The aim of these kind of sensors is REDUCE the impact of an accident, reducing the damage provoked by remove energy as soon as possible from the system. It means that when a mitigation sensor triggers the accident already HAPPENED and the USER must take some action IMMEDIATELY. 

