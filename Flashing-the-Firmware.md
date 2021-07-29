Basically, you must follow these steps to flash your firmware:

1. Download the latest firmware version and tools;
1. Edit the firmware to best suit your Safety Printer project;
1. Flash the firmware;
1. Test your project.

## Download

You can find the latest firmware version in github [Github Safety Printer](https://github.com/SinisterRj/SafetyPrinter/tree/main/ArduinoFirmware) repository. Download all files to a folder in your computer.

You will also need the [Arduino IDE](https://www.arduino.cc/en/software) (or another IDE like Platform.io) to compile and write (flash) the compiled firmware to your arduino. You can find more information about using the Arduino IDE [here](https://docs.arduino.cc/).

## Edit the firmware

Before you compile and flash your firmware you need to change it to suit your project needs. Using the Arduino IDE you can edit SafetyPrinter.ino and change some parameters, i.e. all sensors informations such as, label, arduino pin, type of sensor, timer and alarm set point. 
You can find more informations on each parameter inside of SafetyPrinter.ino.

WARNING: Don't change anything bellow the "Don't change after this line" line or you can damage the firmware and you maybe not able to compile or have an unpredictable Safety Printer MCU behavior.

## Flash (write) the firmware

There are two options the flash a firmware to your Safety Printer MCU board:
1. Using the Arduino IDE (or other IDE);
1. Using [Firmware Updater Octoprint plugin](https://plugins.octoprint.org/plugins/firmwareupdater/).

The first option is the safest way, and there are many tutorials on internet on how to do it, but basically, you need to plug the Arduino to your main computer, select the serial communication port and board type (in our case an Arduino Nano board) and just hit "upload" button.
The second option is more dangerous since you can write the Safety Printer firmware to your Printer's MCU and not to the Arduino (and possibly brick it), so be very carefull if you choose this option. If it works for you it is more convenient than the first option.
