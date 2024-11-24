# OpenDTU-OnBattery

**The canonical documentation of OpenDTU-OnBattery is hosted at [https://opendtu-onbattery.net](https://opendtu-onbattery.net)**
<br> If you experience specific problems, you must **check the canonical documentation first!** <br> 
This community-driven Wiki contains additional information.

OpenDTU-OnBattery is a fork of [OpenDTU](https://github.com/tbnobody/OpenDTU) by Thomas Basler (tbnobody). <br>
The main idea behind this project is to limit the amount of unused solar energy from small solar installations (in German "Balkonkraftwerke") that is otherwise injected into the electricity network without the user receiving any money. <br>
Instead of giving it away, this **unused solar energy can now be stored into a battery for later use.**<br>
OpenDTU-OnBattery can also be used without a battery installed: It can dynamically adjust the power output the inverter in order to avoid surplus solar energy being sent to the electricity network.<br>
As of Release 2024.11.20 OpenDTU-OnBattery can dynamically adjust the power output of **many inverters** (previous Releases can dynamically adjust the power output of only one inverter).

OpenDTU-OnBattery supports a multitude of battery/battery-charger combinations, always using the HOYMILES inverter series for electricity production.<br>
It will use the information from VICTRON MPPT chargers or dynamically control the HUAWEI R4850 Series rectifiers in order to charge the battery (other  forks of this project support other rectifiers as well). <br> 

Please keep in mind:<br>
Hoymiles Inverters will work **best** with 48V/51V LiFePO4 batteries.<br>
Hoymiles Inverters work **poorly** with 24V batteries (for loads above 250W-300W).<br> 
Hoymiles Inverters do **not work** with 12V batteries.


## Examples 
(illustrative, in reality all inverter Inputs must be connected to the battery)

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


With Pylontech/Pytes/SBS Unipower/Pylontech-Protocol Battery and DC charging via (up to two) Victron MPPT

<img width="1024" alt="Schematic - how to charge a System with VICTRON+Pylon" src="https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/8106c51d-24ee-4f97-81aa-1e09dff3d713)">

With Battery and AC charging via Huawei Rectifier <br>
`using the Huawei AC charger in combination with the CMT2300A radio board for HMT- and HMS-inverters is supported as of Firmware Version 2024.09.11` <br>
<img width="1024" alt="Schematic - how to charge a System with HuaweiR4850" src="https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/4b9fbe5d-deb8-457a-86fd-79c22b15b3e5)">



