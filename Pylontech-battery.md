OpenDTU-OnBattery supports batteries communicating via CANbus using the "Pylontech Protocol"<br>
If your battery has CANbus, you can try connecting it using its default configuration; If unsuccesful, switch to "Pylontech Protocol" and try again. _(We have tested a GOBEL GP-SR1-RV150 Battery (280Ah 15kWh, 2022 model), its CANBus even in "DEYE Configuration" communicates with OpenDTU-OnBattery)_

![Pylontech Info EN-DE](https://github.com/user-attachments/assets/fff0a2d8-f3d6-41e1-b3dd-5903ea93c89b)


# Tools for Pylontech US2000c/US3000c/US5000

## Pylontech CANbus Port 

Pylontech Batteries have only one CANbus port. If you have more than one systems that need to be connected with CANbus, you may need to use an RJ45 Splitter. One user has tested one such (at 15EUR, VERY EXPENSIVE!) Splitter: this model works well and connects a Pylontech with OpenDTUonBattery and Victron Cerbo-S GX (_Brand Name and shop has been removed in order to avoid advertising of overpriced items_)
 
![Splitter Working with Pylontech Victro Cerbo Canbus Anonymised](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/31c720bf-8a1b-408e-87c5-7524e94043e7)


## Pylontech Console Port 

Pylontech Battery BMS can communicate through a RS232 serial communication connection at the "Console" port.
Please note that this connection needs regular old-school RS232 levels - +/- 3-12V. If you use a USB to serial adapter, those with TTL (5V) or 3,3V levels DO NOT WORK.

You need a special crafted cable with RJ45 connector at the BMS side. You find USB-to-serial cables to buy for [Cisco routers](https://amzn.to/3rY6vu3)  and other network equipment with a RJ45 connector, you can use these cables but must change the pinout! This is shown in [this (lenghty) video.](https://www.youtube.com/watch?v=qj07v10E4XA)

![grafik](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/4208120/8637e2a3-d124-4871-b6ac-683f5adc3594)
![grafik](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/4208120/91b3fd1f-9633-4c5f-89ad-6aed6f98188e)


## BatteryView Tool 

https://www.panda-solar.de/Pylontech-US5000-Energiespeicher.html

look at "Produktdatenblatt / Downloads" beside the description ("Beschreibung") 

Deep link: https://www.panda-solar.de/images/BatteryView_us2000b_series_3-0-2-28_2.zip

## Pylontech Battery Firmware Update

Information about firmware problems: https://community.victronenergy.com/questions/182659/pylontech-us3000c-us5000-internal-failure-problem.html

**Important!** Use at your own risk! Read before flash anything!

Update-Program and Firmware: https://www.effekta.com/download/firmwareupdate-for-us2000c-3000c/

Here is a good video example of somebody using the console port to do the firmware update
[Pylontech US2000C auslesen und Firmware Update via RS232](https://www.youtube.com/watch?v=izZphGWnwn8)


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
2. CAN H goes to PIN4
3. CAN Ground goes to PIN6 (not needed)

![RJ45 wire colors](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/3a1d46b2-9fef-4e99-a0c0-97da68ec754e)
![Pin Layout and Pylontech - - Copy](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/63756a22-e029-4704-a38e-1aa95b693444)


**Warning!**
On some SN65HVD230 boards without termination jumper (pictured below), the terminating resistor between CANH and CANL (R2) must be removed in order to allow communication with the Pylontech battery (see https://github.com/helgeerbe/OpenDTU-OnBattery/discussions/245)

> [kloppy1984](https://github.com/helgeerbe/OpenDTU-OnBattery/discussions/477#discussioncomment-7196418)
Bei meinen Test hat es gestern nur ohne den R2 Widerstand funktioniert.

![Cheap SN65HVD230 shield](https://m.media-amazon.com/images/I/61o8QTVS4dL._AC_SL1500_.jpg)

The need for terminating resistor between CANH and CANL (R2) depends on the kind of cable you are using (shielded vs unshielded twisted-pair)
Here is some technical information:
[Diagnosing CANBUS Communication Problems](https://www.orionbms.com/general/diagnosing-canbus-communication-problems/#:~:text=CANBUS%20is%20a%20high%20speed,frequencies%20on%20the%20same%20bus) 

> There must be exactly two (2) termination resistors of 120 ohms each at the physical ends of the CANBUS.
Both termination resistors must be on the physical ends of the CANBUS (ends of the main trunk). If they are not at the physical ends of the network, then the effectiveness of the termination filtering resistors will be negated. 
Always use termination resistors. Even if the network appears to operate without termination resistors in quiet environments, it may not operate correctly when noise is introduced!

> All CANBUS wire must be **twisted pair cable**, even short lengths (longer than 1 inch / 2 cm). The twisted pair wire is an essential part of how the differential mode filtering works on CANBUS, and without it, the signal can be easily distorted.

> If the CANBUS wire being used is a **shielded** (twisted pair) cable, the shield should be grounded **on one end only**.
If both ends of the CANBUS wire shield are grounded then ground loops may be formed which can cause interference.

---------------
### Pylontech Emulator
Python script to emulate the outgoing CAN bus from Pylontech

If you do not have a Pylontech battery yet, you can still test your OpenDTU CANbus installation with an Emulator:

PYLON_EMU
Python script to emulate the outgoing CAN bus traffic from a Pylontech LFP battery pack (48V)

https://github.com/juamiso/PYLON_EMU

It requires a raspberry pi (or a linux machine) plus extra hardware (_Waveshare RS485 CAN HAT_) to communicate via CAN.
![71S-zVRmy1L _AC_SL1500_ - Copy](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/451fa057-11d3-412d-b301-1407b68356b1)

See a short screen capture video showing the function of it. 
https://www.youtube.com/watch?v=CiFts8KZV6k
Currently only the keep alive message is being modified every second (incremented by one). The rest of the values are static (but can be modified in the script to be set on-the-fly) https://www.youtube.com/watch?v=CiFts8KZV6k

Required CANtools package, install it using: **python3 -m pip install cantools**

https://www.waveshare.com/wiki/RS485_CAN_HAT


Install the Waveshare RS485 CAN HAT
Your Waveshare RS485 CAN HAT version will probably have a 12M crystal so the config.txt lines should be

dtparam=spi=on

dtoverlay=mcp2515-can0,oscillator=12000000,interrupt=25,spimaxfrequency=2000000


WICHTIG! YOU MUST CHANGE THE CAN0 bitrate before starting the program. Type following command:

**sudo ip link set can0 up type can bitrate 500000**

Then change to the directory where you have the two files pylon_can.py & pylon_CAN_210124.dbc 

UPDATE: You need to edit the pylon_cyc.py and change 

Lines 140-141:

for interface, channel in [

('socketcan', 'vcan0'),

into: 

for interface, channel in [

('socketcan', **'can0'**),

After that run the pylon_can.py script with the command:

**python pylon_can.py**

which will look like this:
 
![temp](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/e9c28f7f-fbc3-4f1e-8644-d19401a1d40e)

---------------

## Home Assistant

[Home Assistant Relevant Information](https://github.com/helgeerbe/OpenDTU-OnBattery/wiki/Home-Assistant)

---------------

## Pylontech switch off / wake up per Remote control

 I found by coincidence the explanations of how it is done: Using the CONSOLE port of the battery.

![Console Pinout](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/958aacec-d3a8-4eef-abc0-db194987983b)

**connect Pin4 (+5~+12V) with Pin5 (GND) for wake up
Wake up signal must be ≥0.5Sec, current must be between 5~15mA.** 

Here is a good video example of somebody using the console port to do the firmware update, it provides information about the communication by Terminal.

[Pylontech US2000C auslesen und Firmware Update via RS232](https://www.youtube.com/watch?v=izZphGWnwn8)

Here is somebody explaining (in German) how he remote controls the powering up of the battery:

[Solar – Pylontech Akku (C-Serie) über Konsole aufwecken](https://www.rustimation.eu/index.php/solar-pylontech-akku-ueber-konsole-aufwecken/)

Instructions in English are available on Github:
[Pylontech C Series Monitoring & Wakeup](https://github.com/Rustimation/Pylontech-Battery-Monitoring/)

![IMG_8625-225x300](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/3ddeac82-5da4-4075-bfd4-368e199d3432)
![Piggy Back Board](https://github.com/Rustimation/Pylontech-Battery-Monitoring/raw/master/IMG_8643.jpg)

Just in case it is of use for somebody.

-----------------
Here is some information about the voltage of the Pylontech US series

Users have reported that even with 52,8V charging voltage, max. SOC % reaches 98% so, take the information below as guidance, rather than absolute rule.

![00 Spannungen der Pylontech US-Serie](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/e578f86f-eab7-4483-941e-0caf3913754f)

-----------------

Have also a look there: [Battery Tipps](https://github.com/helgeerbe/OpenDTU-OnBattery/wiki/Battery%E2%80%90Tipps)

