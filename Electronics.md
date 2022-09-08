Unfortunately there is no place where you can buy a assembled Safety Printer MCU, so you must assemble it your own. You will need some basic electronics skills to do it (like soldering). At the end, you will have something like this:

<img src="https://user-images.githubusercontent.com/81830673/121432010-88864680-c950-11eb-83a0-9adb8b8b4f0b.jpg" alt="Complete electronics assembly" width="400">\
_Complete electronics assembly on Stripboard_

<img src="https://user-images.githubusercontent.com/81830673/121432015-8a500a00-c950-11eb-990d-f56c922d2154.jpg" alt="Main board top" width="400">\
_Stripboard top_

<img src="https://user-images.githubusercontent.com/81830673/121432028-8e7c2780-c950-11eb-94e6-bf818ea54b27.jpg" alt="Main board top" width="400">\
_Stripboard bottom_

Currently, you can assemble the Safety Printer MCU using a Stripboard in an old-school DIY way, or buy a SafetyPrinter PCB for a more professional look. If you choose the second option, you can quote the service at PCBWay ([Affiliate Link](https://www.pcbway.com/project/shareproject/Safety_Printer_MCU_Arduino_Shield_c0f3416c.html)) or any other PCB manufactorer such as JLCPCB.  

## Power relay

One of the most important parts of the Safety Printer is the printer shutdown relay. It is responsible for turning off the printer when something unwanted happens (any sensor detects an abnormal situation). Ideally it must be installed before the power supply in order to mitigate a power supply failure. Therefore, you must select a relay with suitable specifications. The main concerns are:

1. Type: electromechanical relays with normal open contact will do the job well and provide a nice audible feedback;
1. Rated voltage: must be equal to or higher than the outlet in your home (usually 220Vac or 110Vac);
1. Rated amperage: must be greater than the printer needs. Usually this information is recorded on the power supply;
1. Supply voltage: must be equal than the Arduino's digital output voltage (5 Vdc)

**WARNING:** High voltages (such as 220 or 110Vac) are dangerous and can cause severe injury or death. Never open powered electrical equipments enclosures or make any modifications unless you have a full understanding of what you are doing and the risks involved. 

<img src="https://user-images.githubusercontent.com/81830673/127789316-fa61bedc-46b4-4038-9c61-423017e6a695.jpg" alt="Relay module connected to the PSU" width="400">\
_Relay module connected to the PSU_

<img src="https://user-images.githubusercontent.com/81830673/127789318-482e2edb-540d-4e6f-ae1c-bfe18f1615af.jpg" alt="Relay module inside PSU cover" width="400">\
_Relay module inside PSU cover_

## Bill of Materials

Safety Printer is a full customizable project, so the parts bellow are related to the recomended configuration that includes: 1 smoke detector, 2 flame detectors, 1 emergency button, 2 temperature sensors and 1 neopixel LED. If you plan to use different sensors, so the bill of materials will change.

### Sensors and related parts:
1 x Conventional 4-wire Smoke detector (ref. https://www.aliexpress.com/item/1452113191.html) and:
1 x Step up buck dc converter (note 1) (ref. https://www.aliexpress.com/item/1005004177149903.html)
1 x 1K 1/4 resistors

2 x 3pin IR flame detectors module for arduino (ref. https://www.aliexpress.com/item/1005001579535254.html) and:
2 x 1K 1/4 resistors

1 x Emergency push button (ref. https://pt.aliexpress.com/item/1005003292322260.html) and:
1 x 1K 1/4 resistors

2 x NTC 3950 100k thermistor (ref. https://www.aliexpress.com/item/32827181556.html or https://pt.aliexpress.com/item/4000404645603.html) and:
2 x 4K7 1/4 resistor

Note 1: Step up buck dc converter must be of the same voltage as the smoke detector's suply voltage, usually 12Vdc.

### Mandatory Parts:

1 x Arduino Uno or Nano
1 x 5V Relay module (ref. https://www.aliexpress.com/item/32649659086.html)
1 x Push button (ref. https://www.aliexpress.com/item/1005003938244847.html or https://www.aliexpress.com/item/32953584375.html)
1 x 1K 1/4 resistor
1 x Electrolytic capacitor 10uF 25V
1 x WS2812B LED chip PCB (ref.: https://www.aliexpress.com/item/1005002657432751.html)
1 x 330R 1/4 resistor

### Parts for Stripboard:

1 x Stripboard 4x6 cm with 2.54 pitch
2 x JST 3 pin 2.54 male connectors
2 x JST 3 pin 2.54 female connectors
1 x JST 4 pin 2.54 male connectors
1 x JST 4 pin 2.54 female connectors
1 x KRE screw terminal block 2.54
1 x Dupond 4 pin male conector
1 x Dupond 3 pin male conector
2 x Dupond 2 pin male conector
1 x Dupond 4 ways female jump wires
1 x Dupond 3 ways female jump wires

### Parts for PCB:

1 x SafetyPrinter PCB ([Affiliate Link](https://www.pcbway.com/project/shareproject/Safety_Printer_MCU_Arduino_Shield_c0f3416c.html))
3 x JST 4 pin 2.54 male connectors
3 x JST 4 pin 2.54 female connectors
3 x JST 3 pin 2.54 male connectors
3 x JST 3 pin 2.54 female connectors
5 x JST 3 pin 2.54 male connectors
5 x JST 3 pin 2.54 female connectors
2 x 1x15 female pin header 2.54 (for Arduino Nano) (ref. https://pt.aliexpress.com/item/1005003610333849.html) or 1x 1x40 male pin header 2.54 (for Arduino Uno) (ref. https://pt.aliexpress.com/item/1005002577212594.html).


## Schematics

You can find the updated schematics on the "schematics" folder of this project on git-hub:
[Schematics](https://github.com/SinisterRj/SafetyPrinter/tree/main/Schematics)

