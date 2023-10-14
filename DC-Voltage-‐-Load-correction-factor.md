DC Voltage - Load correction factor is a very important option in the Dynamic Power Limiter menu IF your system's battery does not deliver SOC (State OF Charge) Data to OpenDTU

OpenDTUonBattery normaly uses the SOC data to monitor and report the charge state % of the battery.
This requires that you have a battery that supports it (Pylontech) or a compatible BMS (Jikong JK BMS) or use Victron SmartShunt.
If you have neither of the above, OpenDTUonBattery has an alternative: It monitors the battery voltage and controls the battery accordingly. 

LiFePo4 Batteries are great. They have minimal variances to their Voltage compared to Lead batteries [see Cell Voltage](https://github.com/helgeerbe/OpenDTU-OnBattery/wiki/Battery%E2%80%90Tipps#cell-voltage)
Typically, your LiFePo4 battery will have a table to show you how you can deduct the charge state % percent of your battery, according to its voltage.

Here is an example of a 25V LiFePo4 battery:

![PowerQueen Capacity-Voltage - Copy](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/31a9e8a1-a6f1-4017-a1b0-e4f1d4088301)


Battery Voltage is in most cases reported while battery is "stand alone" i.e. does not deliver energy.
When the battery delivers energy however, Voltage drops.
Example: A battery has a voltage of 25,6V. When connected to an inverter delivering 1000W, the battery's voltage drops to 24,3V.
If the inverter stops drawing power, the battery's voltage will return to 25,6V.

In order for the OpenDTUonBattery to be able to provide accurate data, it has an ingenious solution: The Load correction factor
> Hint: When the power output is higher, the voltage is usually decreasing. In order to not stop the inverter too early (Stop treshold), a power factor can be specified here to correct this. Corrected voltage = DC Voltage + (Current power * correction factor).

Finding the correct load correction factor is easy, here is an example using an HM-1500:

1. Note the battery voltage profile (at X voltage, Y% battery capacity) from above. 
For example, at 10% capacity, the voltage is 25.6V.
Let's assume that 10% (25,6V) is the minimum Battery level we want to have.
2. Bring battery % to lowest target (e.g. 10%) with HM-1500 OFF
3. Switch on HM-1500 and set it to high power (for example, 1000W)
4. Note battery voltage under 1000W load (e.g. 24,3V)
(you can see the battery voltage value under Voltage of String1, String2, String3, String4 Live Data of the inverter)

So then, we have our key data:
* Voltage 25,6V (without load)
* Load (actual power) 1000W
* Corrected voltage 24,3V (under 1000W load)

The calculation of Load correction factor is as follows:
* Corrected voltage = DC voltage+ (Current power (W) x Load correction factor)
* i.e. Load correction factor = (Corrected Voltage - DC Voltage) / Current Power (W)
* Using our data from above, we have **0.0013 = (24.3V - 25.6V) / 1000(W)**
(take the absolute factor, without minus)

**So, if I use a DC voltage - Load correction factor of 0.0013 for this battery, I can be sure that my OpenDTU, with or without inverter load, will be able to calculate the exact moment when my battery reaches the minimum charge level (in the example 10% capacity) before stopping.**
