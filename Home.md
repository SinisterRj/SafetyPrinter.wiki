Welcome to the SafetyPrinter wiki!

Here you can find instructions to build your Safety Printer.

WARNING: Before you start, be aware that some circuit parts will be powered with 127/220 Vac and this is dangerous. So be careful and isolate them before turning it on.

## General concepts

The purpose of your Safety Printer is to shutdown your printer if something went wrong, to mitigate an incident that has already happened reducing its impact or even prevent that incident from happening.

Like any electrical part, your Safety Printer can fail, but our goal is: every time it happens, it should shutsdowns the printer. So remember to test not only whether your sensors are working, but also what happens if each one of them fails. I.e. your smoke detector must alarm if you remove the power supply wire.

In order to archieve that objective, we will try to always keep things energized during normal operation and remove that power, opening the circuit to alarm/trip conditions. Keeping your project that way, every time a wire breaks you will know, because the Safety Printer will shutdown the 3D printer. Although this behavior is something that we don't want, it's better than having a broken wire and everything running fine until an incident happens and the system doesn't work. Remember: your Safety Printer is something that your printer don't need in a normal operation, so any problem with it is hard to find, unlike the main controller wich any failure will directly impact yout printing.

## How it works?

The system is composed of:
- some initiators (like sensors, emergency buttons, etc..);
- one microcontroller;
- one final element (in our case a relay);

The center of the system is the microcontroller, here all the other parts will be connected to and where the interlock logic will run. And it's very simple, everytime that any sensor indicates something the microcontroler will open the relay that delivers power to the 3D printer, shuting it down.

In this first version, we will use as sensors:
*  2 x Flame sensors installed in your printer;
*  1 x Smoke detector;
*  1 x Emergency push button;
*  1 x Hot End temperature sensor.

## Shopping list

### Mandatory Parts:

1. 1 x Arduino nano
1. 1 x Relay module
1. 1 x Smoke detector
1. 1 x Step up buck dc converter
1. 2 x IR flame detectors module for arduino
1. 1 x Emergency push button
1. 1 x NTC 3950 100k thermistor
1. 3 x 1K 1/4 resistors
1. 2 x 470R 1/4 resistors
1. 1 x 4K7 1/4 resistor
1. 1 x Red LED
1. 1 x Yellow LED
1. 1 x Push button
1. 1 x Power cable socket female (NEMA 5-15 or your local flavor)
1. 1 x Power cable socket IEC 60320 C14 with 10A fuse
1. 1 x Power cable IEC 60320 C13 10A

### Optional Parts

1. 1 x Stripboard 4x6 cm with 2.54 pitch
1. 2 x JST 3 pin 2.54 male connectors
1. 2 x JST 3 pin 2.54 female connectors
1. 1 x JST 4 pin 2.54 male connectors
1. 1 x JST 4 pin 2.54 female connectors
1. 1 x KRE screw terminal block 2.54
1. 1 x Dupond 4 pin male conector
1. 1 x Dupond 3 pin male conector
1. 1 x Dupond 4 ways female jump wires
1. 1 x Dupond 3 ways female jump wires

