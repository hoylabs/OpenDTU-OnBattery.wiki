
In the web UI, SmartSHUNT is a choice under BATTERY (not under VE.Direct):
![SmartSHUNT](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/ead9e625-fa00-4594-bc65-9119dcfda67c)

Subsequently the [PINOUT Configuration](https://opendtu-onbattery.net/firmware/device_profiles/) is put under BATTERY (not Victron).

The SmartShunt is connected as a [VE.Direct device](https://opendtu-onbattery.net/hardware/vedirect/).

***

Below is an example, if you have PIN 27 and 14 available on your ESP32. The picture below shows 
- where PIN 27 and PIN 14 should be connected to on the Victron Smartshunt
- what you need to define in the PINOUT Configuration of the OpenDTUonBattery (black square) 

![SmartSHUN PIN MappingT](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/c0da65d6-002c-4ee6-ab28-e22af8947919)

***

### How often do you need to re-calibrate your Smartshunt?

Answer: often! And here is why:

Busting the 20%-80% SOC myth for LiFePO4 batteries https://youtu.be/DQeUYJoTpzg?t=673
