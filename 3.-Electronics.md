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

<table>
<tr><td>#</td><td>Qtd.</td><td>Description</td><td>Reference</td></tr>
<tr><td colspan=4><b>Sensors and related parts</b></td></tr>
<tr><td>1</td><td>1</td><td>Conventional 4-wire Smoke detector</td><td>https://www.aliexpress.com/item/1452113191.html</td></tr>
<tr><td>2</td><td>1</td><td>Step up buck dc converter (note 1)</td><td>https://www.aliexpress.com/item/1005004177149903.html</td></tr>
<tr><td>3</td><td>2</td><td>3pin IR flame detectors module for arduino</td><td>https://www.aliexpress.com/item/1005001579535254.html</td></tr>
<tr><td>4</td><td>1</td><td>Emergency push button</td><td>https://pt.aliexpress.com/item/1005003292322260.html</td></tr>
<tr><td>5</td><td>2</td><td>NTC 3950 100k thermistor</td><td>https://www.aliexpress.com/item/32827181556.html or https://pt.aliexpress.com/item/4000404645603.html</td></tr>
<tr><td colspan=4><b>Off board components</b></td></tr>
<tr><td>6</td><td>1</td><td>Push button</td><td>https://www.aliexpress.com/item/1005003938244847.html or https://www.aliexpress.com/item/32953584375.html</td></tr>
<tr><td>7</td><td>1</td><td>WS2812B LED chip PCB</td><td>https://www.aliexpress.com/item/1005002657432751.html</td></tr>
<tr><td>8</td><td>1</td><td>5V Relay module</td><td>https://www.aliexpress.com/item/32649659086.html</td></tr>
<tr><td colspan=4><b>PCB parts</b></td></tr>
<tr><td>9</td><td>1</td><td>SafetyPrinter PCB</td><td>[Affiliate Link](https://www.pcbway.com/project/shareproject/Safety_Printer_MCU_Arduino_Shield_c0f3416c.html)</td></tr>
<tr><td>10</td><td>1</td><td>Arduino Uno or Nano</td><td></td></tr>
<tr><td>11</td><td>1</td><td>Electrolytic capacitor 10uF 25V</td><td></td></tr>
<tr><td>12</td><td>1</td><td>330R 1/4 resistor 5%</td><td></td></tr>
<tr><td>13</td><td>5</td><td>1K 1/4 resistor 5%</td><td></td></tr>
<tr><td>14</td><td>2</td><td>4K7 1/4 resistor 5%</td><td></td></tr>
<tr><td>15</td><td>2</td><td>JST 4 pin 2.54 male connector</td><td>https://pt.aliexpress.com/item/4000126563819.html</td></tr>
<tr><td>16</td><td>2</td><td>JST 4 pin 2.54 female connector</td><td></td></tr>
<tr><td>17</td><td>4</td><td>JST 3 pin 2.54 male connector</td><td></td></tr>
<tr><td>18</td><td>4</td><td>JST 3 pin 2.54 female connector</td><td></td></tr>
<tr><td>19</td><td>4</td><td>JST 2 pin 2.54 male connector</td><td></td></tr>
<tr><td>20</td><td>4</td><td>JST 2 pin 2.54 female connector</td><td></td></tr>
<tr><td>21</td><td>4</td><td>JST 2 pin 2.54 female connector</td><td></td></tr>
<tr><td>22</td><td>2</td><td>1x15 female pin header 2.54 (for Arduino Nano)</td><td>https://pt.aliexpress.com/item/1005003610333849.html</td></tr>
<tr><td>22</td><td>1</td><td>1x40 male pin header 2.54 (for Arduino Uno)</td><td>https://pt.aliexpress.com/item/1005002577212594.html</td></tr>
<tr><td>22</td><td>1</td><td>1x40 male pin header 2.54 (for Arduino Uno)</td><td>https://pt.aliexpress.com/item/1005002577212594.html</td></tr>
<tr><td colspan=4><b>Wiring</b></td></tr>
<tr><td>23</td><td>1</td><td>24 AWG 4P Silicone Wire</td><td>https://pt.aliexpress.com/item/32953105957.html</td></tr>
</table>

Note 1: Step up buck dc converter must be of the same voltage as the smoke detector's suply voltage, usually 12Vdc.

## Schematics

You can find the updated schematics on the "schematics" folder of this project on git-hub:
[Schematics](https://github.com/SinisterRj/SafetyPrinter/tree/main/Schematics)

## Assembling the PCB
If you decide to use the project PCB to assemble your Safety Printer, here are some tips about it.

1. The board is designed to be compatible with Arduinos Uno and Nano, but you should use only ONE arduino at the time.
1. The board has more pins that you probably will use. For example, the board has space for decoupling ceramic capacitors on digital sensors and connection for analog sensors up to 5 pins (5Vdc, 12Vdc, GND, signal and Aref) and 16x2 I2C LCD that should be used for advanced users that want to increment their system.
1. The project is very flexible with optionals, the board is also flexible. For example, for each digital sensor you can use 2, 3 or 4 wire sensors, just soldering the right connector to the board. Two-wire sensors are the passive ones, that don't need any power, like mechanical switches that uses 5Vdc and signal pins. Three-wire sensors are the active sensors, those who need 5Vdc and GND to work, like the flame detector modules, that uses 5Vdc, ground and signal pins. Four-wire sensors are the active sensors who need a different voltage to operate, like the traditional smoke sensors, that uses 12 Vdc(provided by the buck step up converter), 5Vdc, ground and signal pins. On the pictures bellow you can see how to assemble the  connector on different possitions for 2,3 and 4 wire sensors respectivelly:\

<img src="https://user-images.githubusercontent.com/81830673/189238535-813359e4-c2fa-4147-a30e-fa6f7bc7484e.jpg" alt="Two-wire" width="400">\
_Two-wire configuration_

<img src="https://user-images.githubusercontent.com/81830673/189238550-85c72226-5081-49c4-8bf3-9e0d21718537.jpg" alt="Main board top" width="400">\
_Three-wire configuration_

<img src="https://user-images.githubusercontent.com/81830673/189238549-1f730141-78ba-483e-9898-1388416e729c.jpg" alt="Main board top" width="400">\
_Four-wire configuration_


