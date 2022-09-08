You can use any kind of sensor you want to be part of your Safety Printer System, but keep in mind that any sensor must be EFECTIVE to indicate a disturbance on printing. The system must be simple to develop its safety functions well and any added sensor will be a extra point of failure and possible spurius shutdown actions (when any defect in the sensor triggers the shutdown action even with a normal operation condition). Keep in mind also that any sensor or alarm can create a scenario that is more dangerous than the original one (i.e. there is no point using automatic CO2 fire extinguishers that will reduce O2  

## Prevention Sensors:
These sensors are preferable because they detects any abnormal operation condition and shutdown the printer BEFORE any accident happens (like printer firing up). The most important thing about these kind of sensor is that they monitors a physical variable that changes over its normal operational condition. It means that it will trigger the alarm as a CONSEQUENCE of a problem, alerting the user that something is wrong. When this happens, is up to USER to investigate the CAUSE of the problem. There is no meaning on simply reset the trip and restart the printer when any prevention sensor alarm is triggered. You MUST find the root CAUSE of the problem first!

### Hot End temperature sensor
This will include a second (redundant) temperature sensor in your hot end. The sensor must resist and read accurately the temperature in a range over the maximum operation temperature. The Marlin (one of the most used 3D printer firmwares) default hotend max temp. is 275ºC. We selected a NTC 100K 3950 thermistor that can measure temperatures up to 300ºC and is vastly used in 3D printers Hot Ends. But if your printer has a greater maximum temperature another kind of sensor must be used. More information about these sensors and its use on 3D printers can be found at [RepRap Wiki](https://reprap.org/wiki/Thermistor).

<img src="https://user-images.githubusercontent.com/81830673/121414597-2ff97e00-c93d-11eb-82b8-e94c081104e1.png" alt="3950 NTC" width="400">

_NTC 100K 3950 thermistor_

To be able to install a second temperature sensor on your hot end you probably will need to drill a new hole in it. 

<img src="https://user-images.githubusercontent.com/81830673/121417413-3fc69180-c940-11eb-8741-f4edac2425a9.jpg" alt="Drilled Creality MK8 hot end" width="400">\
_Drilled Creality MK8 hot end._

<img src="https://user-images.githubusercontent.com/81830673/121417427-42c18200-c940-11eb-8618-6fe87789af70.jpg" alt="Partial Hot End assembly" width="400">\
_Partial Hot End assembly with 2 redundant thermistors installed._

<img src="https://user-images.githubusercontent.com/81830673/121417438-46550900-c940-11eb-96dc-c5b07dc1a51e.jpg" alt="Hot End Full assembly" width="400">\
_Hot End Full assembly_

### Bed temperature sensor
Like the hot tip, you can install a redundant temperature sensor if you have a heated bed. This process is easier than the hot end one, but you probably need some high-temperature tape ("kapton") to attach it.

<img src="https://user-images.githubusercontent.com/81830673/127789309-2f286f33-f8ea-48b7-ad9c-b25e2b6e70dc.jpg" width="400" alt="Bed redudant NTC assembly">\
_Bed redudant NTC assembly_

## Mitigation Sensors:
The aim of these kind of sensors is REDUCE the impact of an accident, reducing the damage provoked by remove energy as soon as possible from the system. It means that when a mitigation sensor triggers the accident already HAPPENED and the USER must take some action IMMEDIATELY.

### Smoke Detector

There are two types of smoke alarms in general use for home smoke alarms: photoelectric and ionization. These smoke alarms sense the presence of smoke differently and you can find more information at [NFPA (National Fire Protection Association)](https://www.nfpa.org/Public-Education/Staying-safe/Safety-equipment/Smoke-alarms/Ionization-vs-photoelectric).

On electronics side, all we need is a detector powered by 12 or 24 Vdc (so we don't need to worry about batteries) and with "normaly open dry contact" output with its signal. These are usualy the simpler detectors available.

Acquire your smoke detector from a reliable manufacturer. Don't use cheap "arduino modules" as a smoke detector.

You must find a good place to install it aswell. As closest the smoke detector stays from the printer, soon it will alarm. If your printer has an enclousure it's a good ideia to put the smoke detector inside of it. And remember: hot smoke always go up, so the smoke detector must be placed in a higher place than the printer itself.

### Emergency Button

It's a good ideia to have an emergency button a few meters from the printer to turn it OFF remotely in a case of fire. A emergency mushroom retentive push button with a normaly open dry contact will do the job.


