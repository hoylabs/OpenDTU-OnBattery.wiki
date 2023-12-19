### **Warning about Victron MPPT 100/20 Strange Behaviour with variable cloudiness**

Many users with Victron 100/20 report that [strange behaviour Victron 100/20 with variable cloudiness](https://github.com/helgeerbe/OpenDTU-OnBattery/discussions/513#discussioncomment-7366510)
> It seems to be a well-known phenomenon that the Victron 100/20s go down once every 10 minutes and the voltage drops (The behavior every 10 min is normal - that is the MPPT looking for the new maximum power point).
> If this happens at a moment when the cloud cover is changing rapidly (April weather), the Victron hangs at 3-4W charging power.
**Often it manages to recover at the next 10min interval. But sometimes it takes much longer...** which is really annoying!
What leads to success much faster is to deactivate the charger in the APP and activate it again.

![277123432-dffe565f-a35a-4916-ba61-843cd4cb46fe (1)](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/773443a0-de94-4b50-96db-f9c806fa0895)

> The behavior from your lower diagram is not normal - I also have this on my 100/20 and am almost desperate. I have also already contacted Victron support - but there no one really took me seriously and they said that I should buy a Cerbo GX to it (bullshit).
My charge controller is also not defective - I have already replaced it and the new one shows exactly the same behavior.
I have tried forever around and could not solve the problem directly.
Then I made a workaround with Homeassistant:
If the PV voltage (in my case) greater than 73V (open circuit voltage) and the MPPT is in "bulk" and produces a power of less than 5W, then I switch a relay that disconnects the PV input from the Victron for 15 sec. and then reconnects - then it immediately continues normally.
Too bad that Victron does not take you seriously. I assume that it is a firmware bug - but for 6 months there was no update (have v161 on it).
With a friend these problems do not occur with the 150/35.


### Level Shifter - Optocoupler  
To protect your ESP32 input, you should use an isolated level shifter 
[[Wiring Methods-safest-most-preferred](https://github.com/helgeerbe/OpenDTU-OnBattery/wiki/VE.Direct-Interface#wiring-methods)])

Die "galvanische Trennung" **ADUM1201** zwischen ESP32 und Victron zu installieren ist die bessere Loesung, weil falls eine Sicherung die Erde/Masse des PV-Systems trennt, dann sucht der Victron die "andere verfuegbare Masse" und die wird die deines Ve.Direkt sein.
https://youtu.be/slAlCC5aIq4?t=310



***

### Bulk - Absortion - Floating
![Bulk Absorption Float](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/ea0c71fd-b4ff-47a6-98f6-251ef9dded81)

[schlimmchen](https://github.com/schlimmchen) commented [last week](https://github.com/helgeerbe/OpenDTU-OnBattery/issues/470#issuecomment-1741877783)

Im **Bulk** Zustand gibt die Batterie die Spannung vor, die den Strom "schluckt". 

Der Laderegler wechselt von "Alles reinpumpen was geht" (**Bulk**) zu "Regle auf eine feste Spannung" (**Absorption**). 

Im **Absorption** Zustand stellt sich der Strom von selbst ein, weil die Spannung fest ist. 

Wenn der Strom dann klein geworden ist, geht es in den Zustand **Floating**. Dazu muss der Laderegler nichts über die Batterie wissen außer der Zielspannung.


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


![Raspi Serial Port](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/00c503ce-90da-44d1-8a82-fa59686ea357)


***

**IMPORTANT UPDATE #1** If you are using a Levelshifter or ADUM, *you must* also connect the 5V cable from the Victron. Connecting only GND will not be sufficient. 

