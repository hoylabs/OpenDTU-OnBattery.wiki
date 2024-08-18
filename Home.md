# OpenDTU-OnBattery

The canonical documentation of OpenDTU-OnBattery is hosted at [https://opendtu-onbattery.net](https://opendtu-onbattery.net).

This community-driven Wiki may contain additional helpful information.

## Examples (illustrative, in reality all inverter Inputs must be connected to the battery)

Zero feed-in (in German: Nulleinspeisung)

<img width="1024" alt="Schematic - Nulleinspeisung" src="https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/f1cbfaf1-7407-4b48-93ca-6d116b14c662">

With Battery and DC charging via (up to two/three) Victron MPPT<br>
_Note: Due to the limitation of most ESP32 boards, you can only use two out of three Victron units, i.e. two Victron MPPTs or one Victron MPPT and a Victron SmartShunt. You can not use two Victron MPPTs and a Victron SmartShunt at the same time. Using a second MPPT will also conflict with the SDM powermeter._ <br>
_On ESP32-S3-USB boards you can use up to three Victron MPPTs. If three MPPTs are defined in the pin mapping, you will not be able to use the SmartShunt and JK BMS battery interfaces._

<img width="1024" alt="Schematic - how to charge a System with VICTRON+Battery" src="https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/6292bfbe-3004-46c7-9eb9-d793833d7c7e">


With Battery and DC charging via (up to two) Victron MPPT and (optional) Victron SmartShunt _(see conditions mentioned above)_<br>
<img width="1024" alt="Schematic - how to charge a System with VICTRON+SHUNT+Battery" src="https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/423f48d1-b42f-4470-abb1-1ffbb7210d87)">

With JK BMS, Battery and DC charging via (up to two) Victron MPPT<br>
![Schematic - how to charge a System with VICTRON+JK_BMS+Battery](https://github.com/user-attachments/assets/a447809d-cf10-4682-8dd2-b8cd819fb735)


With Pylontech Battery and DC charging via (up to two) Victron MPPT

<img width="1024" alt="Schematic - how to charge a System with VICTRON+Pylon" src="https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/8106c51d-24ee-4f97-81aa-1e09dff3d713)">

With Battery and AC charging via Huawei Rectifier 

<img width="1024" alt="Schematic - how to charge a System with HuaweiR4850" src="https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/b3ff5bdf-ec31-40d9-9f35-c57b06ec560c)">

`*using the Huawei AC charger in combination with the CMT2300A radio board for for HMT- and HMS-inverters is not supported at the moment; You can not use a for HMT- or HMS-inverter to control the "zero feed-in" (Nulleinspeisung). This will change soon (stand: Aug.2024). In the meantime, you can use a HMT- or HMS -Inverter for the solar power generation (which you will need to monitor using a separate OpenDTU)`
