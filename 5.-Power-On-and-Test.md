## Power on

Your Safety Printer MCU can be powered by the USB port or by an external power supply, with 7-12 Vdc on Vin pin. If you're planning to use the Safety Printer Octoprint's plugin the USB port power is the best option, but remember that you need a raspberry pi (or wherever CPU you are using to run Octoprint) external power supply and not the printer's power supply to power it, since you need to turn on the safety MCU first in order for it to be abble to close the power relay and start the printer's main power supply.

## Testing your project

After flashing your firmware, assembling your board and connecting your sensors and power relay, now it's time to test everything. Remember to check that not only everything works, but what happens when something fails. The expected behavior, i.e., is to have a shutdown when we disconnect our smoke detector. Test all the sensors under normal operation conditions (press the emergency shutdown button, use smoke detector test spray and light a mach to test flame detectors) and their failure (usually by disconecting each sensor from the Safety MCU board). For externally powered sensors (like many smoke detectors) it's a good idea to test what happens if the power supply fails (by disconnecting only the bulk converter).
The goal is to have a shutdown on every failure, so if you disconect something and nothing happens, check your connections, sensor's data sheet and firmware configuration to make sure that it is a better way of doing it, i.e. changing sensor "normaly closed" outputs to "normaly open" ones.
