There are several commands to controll and receive status updates from your Safety Printer MCU. These commands can be sent via "terminal" on Octoprint plug-in or directly via serial connection. The protocol is very simple, being the computer the Master and the Safety Printer MCU a slave. The Safety Printer MCU (slave) just answers computer's (master) requests.

Warning: If you are programming a new interface for Safety Printer, avoid to make many requests with a small period of time in between them. Remember that the Safety Printer MCU is a modest CPU and can do only one thing at the time. Every time that you request an updated status its stops printer monitoring to answer. One request per second is a good number.

The are two type of commands:
* "Commands" that make changes in the Safety Printer MCU, all started by "C" letter;
* "Requests" that asks for updated information about the Safety Printer MCU and its sensord, all started by "R" letter.

All commands must start with "<" and finish with ">", can have up to 4 argumments and they are case insensitive. The basic syntax is:

_<command argument1 argument2 argument3 argument4>_

## Available Commands:
C1:
Syntax <C1>

## Available Requests: