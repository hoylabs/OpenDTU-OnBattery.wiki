# OpenDTU-OnBattery

**The canonical documentation of OpenDTU-OnBattery is hosted at [https://opendtu-onbattery.net](https://opendtu-onbattery.net)**
<br> If you experience specific problems, you must **check the canonical documentation first!** <br> 
This community-driven Wiki contains additional information.

OpenDTU-OnBattery is a fork of [OpenDTU](https://github.com/tbnobody/OpenDTU) by Thomas Basler (tbnobody). <br>
The main idea behind this fork (project):
*  Use the extra energy to change batteries: Limit the amount of unused solar energy from small solar installations (in German "Balkonkraftwerke") that is otherwise injected into the electricity network without the user receiving any money. <br>
Instead of giving it away, this **unused solar energy can now be stored into a battery for later use.**<br>
*  **Dynamically adjust** the power output of **multiple inverters** (HOYMILES) in order maximize battery usage while avoiding consuming energy from the electricity network. 
*  OpenDTU-OnBattery can also be used without a battery installed: It will dynamically adjust the power output many (HOYMILES) inverters in order to **avoid surplus solar energy being sent to the electricity network!** A great contribution to the stability of the electricity network as it prevents dangerous "overproduction" peaks during summer.


OpenDTU-OnBattery supports a multitude of battery/battery-charger combinations, always using the HOYMILES inverter series for electricity production.<br>
It will use the information from VICTRON MPPT chargers or dynamically control the HUAWEI R4850 Series rectifiers in order to charge the battery (other  forks of this project support other rectifiers as well). <br> 

Please keep in mind:<br>
Hoymiles Inverters will work **best** with 48V/51V LiFePO4 batteries.<br>
Hoymiles Inverters work **poorly** with 24V batteries (for loads above 250W-300W).<br> 
Hoymiles Inverters do **not work** with 12V batteries.


## Examples 
(illustrative, in reality all inverter Inputs must be connected to the battery)

Please also see: https://github.com/hoylabs/OpenDTU-OnBattery/wiki/Builds-%26-Examples

Zero feed-in (in German: Nulleinspeisung)

<img width="1024" alt="Schematic - Nulleinspeisung" src="https://github.com/user-attachments/assets/4b58934d-20ee-48db-b909-c8275713ff75">

With Battery and DC charging via (up to two/three) Victron MPPT<br>
_Note: Due to the limitation of most ESP32 boards, you can only use two out of three Victron units, i.e. two Victron MPPTs or one Victron MPPT and a Victron SmartShunt. You can not use two Victron MPPTs and a Victron SmartShunt at the same time. Using a second MPPT will also conflict with the SDM powermeter._ <br>
_On ESP32-S3-USB boards you can use up to three Victron MPPTs. If three MPPTs are defined in the pin mapping, you will not be able to use the SmartShunt and JK BMS battery interfaces._

<img width="1024" alt="Schematic - how to charge a System with VICTRON+Battery" src="https://github.com/user-attachments/assets/58174929-2864-4a20-b590-cccedb61db13">


With Battery and DC charging via (up to two) Victron MPPT and (optional) Victron SmartShunt _(see conditions mentioned above)_<br>
<img width="1024" alt="Schematic - how to charge a System with VICTRON+SHUNT+Battery" src="https://github.com/user-attachments/assets/fa06987d-a257-413a-a31e-89ba8bdd31b0">

With JK BMS, Battery and DC charging via (up to two) Victron MPPT<br>
<img width="1024" alt="Schematic - how to charge a System with VICTRON+JK_BMS+Battery" src="https://github.com/user-attachments/assets/4d1718a2-9d5a-4957-8b9d-675fb02ac085">


With Pylontech/Pytes/SBS Unipower/Pylontech-Protocol Battery and DC charging via (up to two) Victron MPPT

<img width="1024" alt="Schematic - how to charge a System with VICTRON+Pylon" src="https://github.com/user-attachments/assets/d3359f1c-6042-4e78-9ece-0fdbd8c14f01">


With Battery and AC charging via Huawei Rectifier <br>
`using the Huawei AC charger in combination with the CMT2300A radio board for HMT- and HMS-inverters is supported as of Firmware Version 2024.09.11` <br>
<img width="1024" alt="Schematic - how to charge a System with HuaweiR4850" src="https://github.com/user-attachments/assets/f6568e72-651d-4bed-908f-81bbb93ff119">


With Zendure Solar Flow (in general, with "smart batteries" <br>
<img width="1024" alt="Schematic - Zendure Solar Flow" src="https://github.com/user-attachments/assets/8cca5808-ea8f-4981-b82c-d5e97b89496f">


