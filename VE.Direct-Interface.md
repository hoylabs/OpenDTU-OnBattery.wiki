**IMPORTANT NOTICE:** As of the new Firmware Version 2024.03.23, OpenDTUonBattery can control **two** Victron MPPTs

Each Victron MPPT has to be connected by its own VE.Direct cable (more details below).

You need to define TX,RX Pinout for each of the cables separately:

Analogue to **victron.rx** and **victron.tx** for the first, add **victron.rx2** and **victron.tx2** for the the second MPPT

# Interface Use

OpenDTU-OnBattery supports reading and interpreting unsolicited status messages sent by VE.Direct-compatible devices. This currently includes Victron MPPT charge controllers and Victron SmartShunts. These devices send data in fixed intervals (1s for MPPT charge controllers with recent firmware) using a 5V or 3.3V serial UART.

## LiveView Examples

### MPPT Charge Controller

![image](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/3578416/e7dfd96f-f3ba-4bf0-ba39-01e662e55781)

### SmartShunt

![image](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/3578416/12fd9c88-657a-435b-bb41-1abaa715eb7c)

# VE.Direct Design

## Protocol Variants

Victron devices support two protocols: One is the HEX-variant, the other is the text-variant. Currently, OpenDTU-OnBattery only supports interpretation of text-variant messages. Most Victron devices sent unsolicited messages in the HEX-variant as well. The contents of those messages are gracefully ignored.

## Point-to-Point

VE.Direct uses a point-to-point communication scheme. This means each and every device one wants to communicate with using OpenDTU-OnBattery needs its own communication channel, both regarding the wiring and the need for a seprate pin and UART on the ESP32.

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

## Cables

The pin header is an off-the-shelf JST PH 2.0 4-pin header, often called "4Pin MiniMicro JST 2.0 PH". After some research you may be able to source just the plug. It might be easier to buy an original VE.Direct cable, slice the cable, and wire its individual wires up to the ESP32. In case you order an original VE.Direct cable, beware that the wire colors may be misleading: Red might be GND, black might be VCC, and the other two may change their meaning on one end of the cable versus the other end, as the cable might be a "cross-over" cable. Test each wire and confirm to which pin it connects, e.g., using a multimeter.

The wire is a "crossover" cable. This means:
* TX from the first side, leads to RX on the other side
* RX from the first side, leads to TX on the other side

![VE Direct-documentation - Crossed](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/8319572c-58f1-4a19-940b-8ccac625c9c1)

For OpenDTUonBattery, if you build a cable yourself it is easier and less costly:
* **You need the TX from Victron MPPT (Pin 3) to connect to the GPIO Pin on the ESP32 that is defined a RX. In our device profile above, it is the GPIO Pin 22 for the first Victron, GPIO Pin 23 for the second Victron.** 
* You do not need to connect the RX of Victron MPPT as the Victron does not receive anything from the OpenDTUonBattery.
* **You need to connect GND from Victron MPPT (Pin 1) to a GND Pin.**
* **If you are using an ADUM or Levelshifter (explained below),** you also need to connect Power (Pin 4).

## Wiring Methods

There are multiple options to wire the ESP32 running OpenDUT-OnBattery to a VE.Direct data producer. The wiring is not straight-forward as many Victron devices use 5V logic levels, while the ESP32 uses 3.3V logic levels.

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

# Toubleshooting

* Make sure that the VE.Direct socket is not assigned an alternative function. Example: MPPT charge controllers can be configured to output a PWM signal.
* MPPT charge controllers need to be able to source power from the battery at night, otherwise they are off and will not send messages.