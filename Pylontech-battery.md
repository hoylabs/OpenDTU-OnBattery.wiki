

# Tools for Pylontech US2000c/US3000c/US5000

Pylontech Battery BMS can communicate through a RS232 serial communication connection at the "Console" port.
Please note that this connection needs regular old-school RS232 levels - +/- 3-12V. If you use a USB to serial adapter, those with TTL (5V) or 3,3V levels DO NOT WORK.

You need a special crafted cable with RJ45 connector at the BMS side. You find USB-to-serial cables to buy for [Cisco routers](https://amzn.to/3rY6vu3)  and other network equipment with a RJ45 connector, you can use these cables but must change the pinout! This is shown in [this (lenghty) video.](https://www.youtube.com/watch?v=qj07v10E4XA)

![grafik](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/4208120/8637e2a3-d124-4871-b6ac-683f5adc3594)
![grafik](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/4208120/91b3fd1f-9633-4c5f-89ad-6aed6f98188e)


## BatteryView Tool 

https://www.panda-solar.de/Pylontech-US5000-Energiespeicher.html

look at "Produktdatenblatt / Downloads" beside the description ("Beschreibung") 

Deep link: https://www.panda-solar.de/images/BatteryView_us2000b_series_3-0-2-28_2.zip

### Firmware

Information about firmware problems: https://community.victronenergy.com/questions/182659/pylontech-us3000c-us5000-internal-failure-problem.html

**Important!** Use at your own risk! Read before flash anything!

Update-Program and Firmware: https://www.effekta.com/download/firmwareupdate-for-us2000c-3000c/

## CAN-Bus connection

OpenDTUonBattery can connect with the Pylontech batteries using CANbus.
You need a simple module that can receive data (no transmition required).
Following modules have been found to be working well:

**CAN Bus Shield with TJA1050**
![CAN Bus Shield with TJA1050 successfully tested with Pylontech battery](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/f86d818f-d35f-4e8c-acfa-d23d9a20db21)

**SN65HVD230 CAN-Board**
![SN65HVD230 CAN-Board 1](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/a2a6f08c-af6b-48df-ab9b-c63a614e09cc)

Connections to the RJ45 Port Pin:
1. CAN L goes to PIN5
1. CAN H goes to PIN4
1. CAN Ground goes to PIN6
![Pin Layout and Pylontech - - Copy](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/63756a22-e029-4704-a38e-1aa95b693444)

**Warning!**
On some cheap SN65HVD230 boards (pictured below), the terminating resistor between CANH and CANL (R2) might have to be removed in order to allow communication with the Pylontech battery (see https://github.com/helgeerbe/OpenDTU-OnBattery/discussions/245)

![Cheap SN65HVD230 shield](https://m.media-amazon.com/images/I/61o8QTVS4dL._AC_SL1500_.jpg)

The need for terminating resistor between CANH and CANL (R2) depends on the kind of cable you are using (shielded vs unshielded twisted-pair), _**since you connect only one device (Pylontech) on the bus and the cable length is minimal,**_ with or without resistor will probably make no difference, it looks more like a "trial & error". 

Here is some technical information:
[Diagnosing CANBUS Communication Problems](https://www.orionbms.com/general/diagnosing-canbus-communication-problems/#:~:text=CANBUS%20is%20a%20high%20speed,frequencies%20on%20the%20same%20bus) 

> There must be exactly two (2) termination resistors of 120 ohms each at the physical ends of the CANBUS.
Both termination resistors must be on the physical ends of the CANBUS (ends of the main trunk). If they are not at the physical ends of the network, then the effectiveness of the termination filtering resistors will be negated. 
Always use termination resistors. Even if the network appears to operate without termination resistors in quiet environments, it may not operate correctly when noise is introduced!

> All CANBUS wire must be **twisted pair cable**, even short lengths (longer than 1 inch / 2 cm). The twisted pair wire is an essential part of how the differential mode filtering works on CANBUS, and without it, the signal can be easily distorted.

> If the CANBUS wire being used is a **shielded** (twisted pair) cable, the shield should be grounded **on one end only**.
If both ends of the CANBUS wire shield are grounded then ground loops may be formed which can cause interference.




 