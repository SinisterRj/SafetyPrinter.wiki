You can use any kind of sensor you want to be part of your Safety Printer System, but keep in mind that any sensor must be EFECTIVE to indicate a disturbance on printing. The system must be simple to develop its safety functions well and any added sensor will be a extra point of failure and possible spurius shutdown actions (when any defect in the sensor triggers the shutdown action even with a normal operation condition). Keep in mind also that any sensor or alarm can create a scenario that is more dangerous than the original one (i.e. there is no point using automatic CO2 fire extinguishers that will reduce O2  

## Prevention Sensors:
These sensors are preferable because they detects any unnormal operation condition and shutdown the printer BEFORE any accident happens (like printer firing up). The most important thing about these kind of sensor is that they monitors a physical variable that changes over its normal operational condition. It means that it will trigger the alarm as a CONSEQUENCE of a problem, alerting the user that something is wrong. When this happens, is up to USER to investigate the CAUSE of the problem. There is no meaning on simply reset the trip and restart the printer when any prevention sensor alarm is triggered. You MUST find the root CAUSE of the problem first!

### Hot End temperature sensor
This will include a second (redundant) temperature sensor in your hot end. The sensor must resist and read accurately the temperature in a range over the maximum operation temperature. The Marlin (one of the most used 3D printer firmwares) default hotend max temp. is 275ºC. We selected a NTC 100K 3950 thermistor that can measure temperatures up to 300ºC and is vastly used in 3D printers Hot Ends. But if your printer has a greater maximum temperature another kind of sensor must be used. More information about these sensors and its use on 3D printers can be found at [RepRap Wiki](https://reprap.org/wiki/Thermistor).

![3950 NTC ](https://user-images.githubusercontent.com/81830673/121414597-2ff97e00-c93d-11eb-82b8-e94c081104e1.png)

_NTC 100K 3950 thermistor_

To be able to install a second temperature sensor on your hot end you probably will need to drill a new hole in it. 
![Drilled Creality MK8 hot end](https://user-images.githubusercontent.com/81830673/121417413-3fc69180-c940-11eb-8741-f4edac2425a9.jpg)
_Drilled Creality MK8 hot end._
![Partial Hot End assembly](https://user-images.githubusercontent.com/81830673/121417427-42c18200-c940-11eb-8618-6fe87789af70.jpg)
_Partial Hot End assembly._
![Hot End Full assembly](https://user-images.githubusercontent.com/81830673/121417438-46550900-c940-11eb-96dc-c5b07dc1a51e.jpg)
_Hot End Full assembly_

## Mitigation Sensors:
The aim of these kind of sensors is REDUCE the impact of an accident, reducing the damage provoked by remove energy as soon as possible from the system. It means that when a mitigation sensor triggers the accident already HAPPENED and the USER must take some action IMMEDIATELY. 

