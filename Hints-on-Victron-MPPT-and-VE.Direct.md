### Charging Modes: Bulk - Absortion - Floating
![Bulk Absorption Float](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/ea0c71fd-b4ff-47a6-98f6-251ef9dded81)

[schlimmchen](https://github.com/schlimmchen) commented [last week](https://github.com/helgeerbe/OpenDTU-OnBattery/issues/470#issuecomment-1741877783)

Im **Bulk** Zustand gibt die Batterie die Spannung vor, die den Strom "schluckt". 

Der Laderegler wechselt von "Alles reinpumpen was geht" (**Bulk**) zu "Regle auf eine feste Spannung" (**Absorption**). 

Im **Absorption** Zustand stellt sich der Strom von selbst ein, weil die Spannung fest ist. 

Wenn der Strom dann klein geworden ist, geht es in den Zustand **Floating**. Dazu muss der Laderegler nichts über die Batterie wissen außer der Zielspannung.


***

### Level Shifter - Optocoupler  
To protect your ESP32 input, you should use an isolated level shifter 
[[Wiring Methods-safest-most-preferred](https://github.com/helgeerbe/OpenDTU-OnBattery/wiki/VE.Direct-Interface#wiring-methods)])

Die "galvanische Trennung" **ADUM1201** zwischen ESP32 und Victron zu installieren ist die bessere Loesung, weil falls eine Sicherung die Erde/Masse des PV-Systems trennt, dann sucht der Victron die "andere verfuegbare Masse" und die wird die deines Ve.Direkt sein.
https://youtu.be/slAlCC5aIq4?t=310
**IMPORTANT COMMENT** If you are using a Levelshifter or ADUM, *you must* also connect the 5V cable from the Victron. Connecting only GND will not be sufficient. 


***


![Raspi Serial Port](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/00c503ce-90da-44d1-8a82-fa59686ea357)


***

### Victron VE.Direct emulator for Linux

> Hello everybody,
> 
> I created a ve.direct emulator as a small script for Linux.
> 
> It does exactly what the BlueSolar 75/15 MPPT controller does, it sends (to serial/usb port, terminal, ...) a data frame every 1s incl. checksum. 
> 
> This might be interesting for people developing a display of some sorts and have no access to a controller, for whatever reason.
> 
> Values sent are somewhat randomized (for a good reason) but can be adjusted in the script.
> 
> Link to the github repo: 
> https://github.com/anju0001/ve.direct
> 
> I hope it is of some use to people.
> 
> Bye Andreas

This repo contains a simple BASH script to emulate a Victron BlueSolar 75/15 MPPT charger. 
These solar chargers send a text data frame every second with certain values like solar voltage and others.
For development of a display to show me these values, I needed an emulator because my solar controller was mounted in a shed.
So this script was born :) You can modify the parameters sent to fit your controller (maybe change the PID then as well). 
Only a few commandline tools like shuf and stty are needed.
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


***



