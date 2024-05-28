**Note:** Since firmware version 2024.05.03, OpenDTU-OnBattery supports Victrons HEX-Mode protocol to retrieve the “Total DC input power” and the “Charger internal temperature” from the MPPT.
Check the chapter “Protocol Variants” below for more details.

**Note:** Since firmware version 2024.03.23, OpenDTU-OnBattery can control **two** Victron MPPTs.
Each Victron MPPT has to be connected by its own VE.Direct cable (more details below).
You need to define TX,RX Pinout for each of the cables separately:
Analogue to **victron.rx** and **victron.tx** for the first, add **victron.rx2** and **victron.tx2** for the the second MPPT.

# Interface Use

OpenDTU-OnBattery supports reading and interpreting unsolicited status messages sent by VE.Direct-compatible devices. This currently includes Victron MPPT charge controllers and Victron SmartShunts. These devices send data in fixed intervals (1s for MPPT charge controllers with recent firmware) using a 5V or 3.3V serial UART.

## LiveView Examples

### MPPT Charge Controller

![image](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/3578416/e7dfd96f-f3ba-4bf0-ba39-01e662e55781)

### SmartShunt

![image](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/3578416/12fd9c88-657a-435b-bb41-1abaa715eb7c)

# VE.Direct Design

## Protocol Variants

Victron devices support two protocols: One is the TEXT-Mode, the other is the HEX-Mode.
 
**TEXT-Mode:** OpenDTU-OnBattery supports interpretation of TEXT-Mode messages. The purpose of the TEXT-Mode is to make retrieving information very simple. The product will periodically transmit all run-time fields.
Following requirements are necessary to enable the TEXT-Mode:
* The RX line (receive) must be connected at the VE.Direct Physical Interface.
* The RX pin must be configured.

**HEX-Mode:** Since OpenDTU-OnBattery version 2024.05.03 the HEX-Mode is partly supported. The HEX-Mode allows not only to read additional data (Data not available by the TEXT-Mode like the “Charger internal temperature”) but also write data, for example, change settings. Following requirements are necessary to enable the HEX-Mode:

* The RX line (receive) and the TX line (transmit) must be connected at the VE.Direct Physical Interface.
* The RX pin and the TX pin must be configured.
* The FW on the MPPT must be at least 1.53 or higher.

Note: Most Victron devices sent unsolicited messages in the HEX-Mode as well. The contents of those messages are gracefully ignored.

## Point-to-Point

VE.Direct uses a point-to-point communication scheme. This means each and every device one wants to communicate with using OpenDTU-OnBattery needs its own communication channel, both regarding the wiring and the need for a separate pin and UART on the ESP32.

# VE.Direct Physical Interface

The VE.Direct socket on the Victron device is male and is comprised of four pins, which are assigned as follows:

![image](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/3578416/1cc05e02-eaf9-4b0d-837a-627c424549a9)

The ESP32 on your OpenDTU-OnBattery is a data consumer, and the data producer is the respective Victron device.

Since the Victron device sends the data unsolicited, you can optionally leave the Victron RX pin unconnected. Assign `-1` to the respective TX pin in the pin mapping of your [device profile](https://github.com/helgeerbe/OpenDTU-OnBattery/wiki/Device-Profiles) :
>        "victron": {
>            "rx": 22,
>            "tx": -1,
>            "rx2": 23,
>            "tx2": -1,
>        }

Note that the power pin of the Victron device must not be used to power high loads. It may supply around 10mA on average, according to the [FAQ](https://www.victronenergy.com/live/vedirect_protocol:faq).

As explained above, TX is not required in order to receive the information from Victron MPPT; Nevertheless, it may be interesting to plan it, in case you intend to install more Victron MPPTs in the future. Schlimchen explains below:
> If two Victron SmartSolar MPPT are in a VE.Smart network and you have connected one of them with OpenDTU-OnBattery in such a way that it can also be addressed (i.e. TX line connected in addition to the RX line and configured accordingly in the device profile pin_mapping.json), then a future OpenDTU-OnBattery release will query the **total network power** of all Victron MPPTs combined. 
This way, you will be able to use the DPL "solar passthrough" and "full Solar Passtrough" functionality taking both Victron MPPTs into account! 
You will be able to see all the other details from the first Victron MPPT (the one connected by wire) but, you will only see the "PV power" from the second Victron MPPT. 

## Cables

The pin header is an off-the-shelf JST PH 2.0 4-pin header, often called "4Pin MiniMicro JST 2.0 PH". After some research you may be able to source just the plug. It might be easier to buy an original VE.Direct cable, slice the cable, and wire its individual wires up to the ESP32. In case you order an original VE.Direct cable, beware that the wire colors may be misleading: Red might be GND, black might be VCC, and the other two may change their meaning on one end of the cable versus the other end, as the cable might be a "cross-over" cable. Test each wire and confirm to which pin it connects, e.g., using a multimeter.

The wire is a "crossover" cable. This means:
* TX from the first side, leads to RX on the other side
* RX from the first side, leads to TX on the other side

![VE Direct-documentation - Crossed](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/8319572c-58f1-4a19-940b-8ccac625c9c1)

`If this is the first time you are making a VE.Direct connection, there is a 90% percent probability that you may mix TX/RX. IF it does not work first time, test swapping the RX/TX connections`

For OpenDTU-OnBattery, if you build a cable yourself it is easier and less costly:
* **You need the TX from Victron MPPT (Pin 3) to connect to the GPIO Pin on the ESP32 that is defined a RX. In our device profile above, it is the GPIO Pin 22 for the first Victron, GPIO Pin 23 for the second Victron.** 
* You do not need to connect the RX of Victron MPPT as the Victron does not receive anything from the OpenDTU-OnBattery.
* **You need to connect GND from Victron MPPT (Pin 1) to a GND Pin.**
* **If you are using an ADUM or Levelshifter (explained below),** you also need to connect Power (Pin 4).

## Wiring Methods

There are multiple options to wire the ESP32 running OpenDTU-OnBattery to a VE.Direct data producer. The wiring is not straight-forward as many Victron devices use 5V logic levels, while the ESP32 uses 3.3V logic levels.

The following setups were confirmed to be working.

### Method 1: ADUM1201 (safest, most preferred)

The safest and most reliable option is to use a breakout board with an Analog Devices ADUM1201 chip on it. That chip is a digital isolator, which internally uses magnetic coupling to transfer information from one voltage domain to the other.

The terminals of your breakout board should be clearly marked and probably resemble the names in this functional block diagram of the chip:

![image](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/3578416/ba7e087c-92ea-41f4-bfc6-ef995b95df89)

Connect `VDD1` and `GND1` to the VE.Direct data producer ("left" voltage domain of the chip). Connect VE.Direct `TX` (an output) to the input of the "left" voltage domain of the chip, i.e., `VIB`. Optional: Connect VE.Direct `RX` (an input) to the output of the "left" voltage domain of the chip, i.e., `VOA`.

Connect `VDD2` and `GND2` to the ESP32 3.3V supply ("right" voltage domain of the chip). Connect the output of the "right" voltage domain to a GPIO of the ESP32, which will be mapped as the (Victron or Battery) `RX` pin in the device profile (`pin_mapping.json`). It is okay to choose a pin that only works as an input. Optionally: Connect the input of the "right" voltage domain to a GPIO of the ESP32, which will be mapped as the (Victron or Battery) `TX` pin.

Even if the voltage domains turn out to be the same, this chip will protect the devices from one another, in case a higher voltage than expected is encountered on any of the pins.

### Method 2: Level-Shifter (safe)

Using a MOSFET and its parasitic diode, a [level-shifter](https://www.digikey.de/en/blog/logic-level-shifting-basics) can be assembled. This solution is less integrated and the respective boards usually take up more space, especially if they provide four or more channels. Also, these level-shifters will only work with the higher voltage domain on the correct "side" of the circuit. They might fail to work reliably if the voltage domains are the same.

The wiring setup depends on your particular breakout board. Connect the VE.Direct `TX` pin through the level-shifter with one of the ESP32 pins. Remember to wire `GND` as well as the positive supply voltage of the VE.Direct data producer and the ESP32, both at the respective "side" of the circuit.

### Method 3: Direct (simplest, least preferred)

* Connect VE.Direct `TX` to an unused ESP32 GPIO pin. This may be an input-only pin. Configure it in the pin mapping as (Victron or Battery) `RX`.
* Connect `GND` between the two devices.

This works even if your VE.Direct data producer uses 5V logic levels since the ESP32 seems to tolerate 5V at its GPIOs. Note that this is not stated in the datasheet, but it was communicated at some point by Espressif. Use the Internet search engine of your choice to find respective statements. Be prepared that newer iterations of the ESP32 may **not** be 5V-tolerant without notice.


# Level Shifter - Optocoupler  
To protect your ESP32 input, you should use an isolated level shifter 
[[Wiring Methods-safest-most-preferred](https://github.com/helgeerbe/OpenDTU-OnBattery/wiki/VE.Direct-Interface#wiring-methods)])

Die "galvanische Trennung" **ADUM1201** zwischen ESP32 und Victron zu installieren ist die bessere Lösung, weil falls eine Sicherung die Erde/Masse des PV-Systems trennt, dann sucht der Victron die "andere verfügbare Masse" und die wird die deines VE.Direct sein.
https://youtu.be/slAlCC5aIq4?t=310
**IMPORTANT COMMENT** If you are using a Levelshifter or ADUM, *you must* also connect the 5V cable from the Victron. Connecting only GND will not be sufficient. 


***


![Raspi Serial Port](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/00c503ce-90da-44d1-8a82-fa59686ea357)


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