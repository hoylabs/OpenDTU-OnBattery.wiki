# Canonical Documenation

Please consult [the documentation](https://opendtu-onbattery.net/hardware/vedirect/).

***

# Victron VE.Direct emulator for Linux

> Hello everybody,
> 
> I created a ve.direct emulator as a small script for Linux.
> 
> It does exactly what the BlueSolar 75/15 MPPT controller does, it sends (to serial/USB port, terminal, ...) a data frame every 1s incl. checksum. 
> 
> This might be interesting for people developing a display of some sorts and have no access to a controller, for whatever reason.
> 
> Values sent are somewhat randomized (for a good reason) but can be adjusted in the script.
> 
> Link to the GitHub repo: 
> https://github.com/anju0001/ve.direct
> 
> I hope it is of some use to people.
> 
> Bye Andreas

This repo contains a simple BASH script to emulate a Victron BlueSolar 75/15 MPPT charger. 
These solar chargers send a text data frame every second with certain values like solar voltage and others.
For development of a display to show me these values, I needed an emulator because my solar controller was mounted in a shed.
So this script was born :) You can modify the parameters sent to fit your controller (maybe change the PID then as well). 
Only a few command line tools like `shuf` and `stty` are needed.
The script also calculates the checksum for each frame. Uses the serial interface as parameter, e.g.

./victron_emulator.sh /dev/ttyUSB1

./victron_emulator.sh /dev/serial1

If called without parameter for serial interface, it will output the data frame on screen. 
Be aware, that the checksum value is not always a printable ASCII character and might be a terminal control character and mess up/freeze your terminal ;)
Use at your own risk, think about voltage levels (TTL, RS232, ...) if you intend to use this to connect the interface to any hardware device!

------------
_IF the command: ascii -t "$CHAR"|head -n1|cut -d' ' -f4_

_returns Command 'ascii' not found, it can be installed with: **sudo apt install ascii**_

***THIS IS WORKING on the RASPI2*****
cd VICTRON/
./victron_emulator.sh /dev/serial0


# Troubleshooting

* Make sure that the VE.Direct socket is not assigned an alternative function. Example: MPPT charge controllers can be configured to output a PWM signal.
* MPPT charge controllers need to be able to source power from the battery at night, otherwise they are off and will not send messages.