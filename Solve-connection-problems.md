# Solve connection problems

When you connect your Safety Printer MCU to Octoprint to use [Safety Printer plugin](https://plugins.octoprint.org/plugins/SafetyPrinter/) it is common to have some communication issues as Octoprint cannot differentiate your printer and SafetyPrinter MCU and sometimes tries to connect to Safety Printer MCU instead of printer. So here are some few steps to avoid this kind of problem:

**Warning:** these instructions are related to Octoprint running in Linux host, such as Raspberry Pi (Octopi).

### 1) Find your printer USB-ID
BEFORE connecting your Safety Printer MCU, you should run `ls /dev/serial/by-id/*` from an SSH terminal (like PuTTy) on the host machine. It will likely produce output similar to the following:
`/dev/serial/by-id/usb-1a86_USB_Serial-if00-port0`

PS: If you're not sure how to access your Octopi from SSH, check this tutorial: [Part 3 - Accessing Raspberry Pi from SSH via PuTTy in Windows 10](https://www.youtube.com/watch?v=uNStEDWnPxY), but use user = "pi" and password = "raspberry".

### 2) Setup Octoprint Serial Connection
In the Octoprint interface, navigate to the Settings tab (the wrench icon at the top of the page). Under "Serial Connection" in "Additional serial ports" add the address you find in step 1. Then click "Save". Enter the Settings tab again and under "Serial Connection" change the "Serial Port" setting to the new address. Check the option "Auto-connect to printer on server start" then click "Save" again.

### 3) Connect Safety Printer MCU
Physically connect your Safety Printer MCU, navigate to the Safety Printer side tab on Octoprint interface and click "Connect" button. Safety Printer plugin should automatically detect the printer's serial port and avoid it. If you still have problems (like printer disconnection or failure) you can define Safety Printer MCU serial port: navigate to the Settings tab. Under "Safety Printer" change the "Default Serial Port" setting to your Safety Printer MCU serial port (not "AUTO"), then click "Save".

