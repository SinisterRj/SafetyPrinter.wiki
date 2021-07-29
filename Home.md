Welcome to the SafetyPrinter wiki!

Here you can find instructions to build your Safety Printer.

WARNING: Before you start, be aware that some circuit parts will be powered with 127/220 Vac and this is dangerous. So be careful and isolate them before turning it on.

## General concepts

The purpose of your Safety Printer is to shutdown your printer if something went wrong, to mitigate an incident that has already happened reducing its impact or even prevent that incident from happening.

Like any electrical part, your Safety Printer can fail, but our goal is: every time it happens, it should shutsdowns the printer. So remember to test not only whether your sensors are working, but also what happens if each one of them fails. I.e. your smoke detector must alarm if you remove the power supply wire.

In order to archieve that objective, we will try to always keep things energized during normal operation and remove that power, opening the circuit to alarm/trip conditions. Keeping your project that way, every time a wire breaks you will know, because the Safety Printer will shutdown the 3D printer. Although this behavior is something that we don't want, it's better than having a broken wire and everything running fine until an incident happens and the system doesn't work. Remember: your Safety Printer is something that your printer don't need in a normal operation, so any problem with it is hard to find, unlike the main controller wich any failure will directly impact yout printing.


## Why I need it?

Even if your print have all the safety measures enabled in its firmware, such as thermal runaway protection (and you should enable all of them), it's not enough to prevent all possible causes that could start a fire at your home. Of course not even the Safety Printer can do that, but when we talk about risk management we always see what they call: [The Swiss cheese Model](https://en.wikipedia.org/wiki/Swiss_cheese_model). 

In a few words, it means that each protective function (or layer) has its probability of failing, represented by holes in the cheese. An accident will happen if a hazzard finds its way through these holes. When more than one protection function shares the same hardware, for example, you may have common faults that can disable both protection functions at the same time. For example the hot end temperature is controlled by a PID algorithm running on the printer's main board CPU. The thermal runaway protection is another algorithm that should detect some abnormal behaviour of the that PID algorithm and shutdown the printer. But the problem is that these two algorithms shares a lot, they are included in the same firmware and they run in the same CPU. So, now imagine that this CPU freezes for whatever reason and the PID keeps powering the hot end heater even after it reaching the desired temperature. The thermal runaway protection should act now to prevent a fire, but remember that it runs in the same frozen CPU. The consequence: no action and probably fire.

The idea behind the Safety Printer is to have an independent CPU, running an independent firmware to reduce common failures and increase the safety of your printer (another cheese layer with different holes).

## How it works?

The system is composed of:
- some initiators (like sensors, emergency buttons, etc..);
- one microcontroller;
- one final element (in our case a relay);

The brain of the system is the microcontroller, here all the other parts will be connected to and where the interlock logic will run. And it's very simple, everytime that any sensor indicates something the microcontroler will open the relay that delivers power to the 3D printer, shuting it down.

In this first version, we will use as sensors:
*  2 x Flame sensors;
*  1 x Smoke detector;
*  1 x Emergency push button;
*  1 x Hot End temperature sensor;
*  1 x Hot Bed temperature sensor.
