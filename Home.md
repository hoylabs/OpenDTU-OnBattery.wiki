- [OpenDTU-OnBattery](#opendtu-onbattery)
  - [What is OpenDTU-OnBattery](#what-is-opendtu-onbattery)
  - [History of the project](#history-of-the-project)
  - [Highlights of OpenDTU-OnBattery](#highlights-of-opendtu-onbattery)
  - [Documentation](#documentation)
  - [Acknowledgment](#acknowledgment)

# OpenDTU-OnBattery

This is a fork of the Hoymiles project [OpenDTU](https://github.com/tbnobody/OpenDTU).

![GitHub tag (latest SemVer)](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/helgeerbe/68b47cc8c8994d04ab3a4fa9d8aee5e6/raw/openDTUcoreRelease.json)

[![OpenDTU-OnBattery Build](https://github.com/helgeerbe/OpenDTU-OnBattery/actions/workflows/build.yml/badge.svg)](https://github.com/helgeerbe/OpenDTU-OnBattery/actions/workflows/build.yml)
[![cpplint](https://github.com/helgeerbe/OpenDTU-OnBattery/actions/workflows/cpplint.yml/badge.svg)](https://github.com/helgeerbe/OpenDTU-OnBattery/actions/workflows/cpplint.yml)
[![Yarn Linting](https://github.com/helgeerbe/OpenDTU-OnBattery/actions/workflows/yarnlint.yml/badge.svg)](https://github.com/helgeerbe/OpenDTU-OnBattery/actions/workflows/yarnlint.yml)

## What is OpenDTU-OnBattery

OpenDTU-OnBattery is an extension of the original [OpenDTU](https://github.com/tbnobody/OpenDTU).<br>
It adds on the same ESP32 board _(we recommend ESP32-S3)_ support for:
- DC Battery chargers (Victron MPPT), AC Battery chargers (Huawei 4850G2)
- (BMS) Battery Management Systems (JK BMS, Pylontech CANBus Protocol) for LiFePO4 or even normal Batteries
- Power Meters (Tasmota, Shelly, MQTT etc.)

With the help of the [Dynamic Power Limiter](https://github.com/helgeerbe/OpenDTU-OnBattery/wiki/Dynamic-Power-Limiter) function, the power production of your inverter can be continuously adjusted to match the actual consumption. In this way, it is possible to come as close as possible to the goal of zero feed-in.

`Important Note: OpenDTU-OnBattery can control inverters with NRF24L01+ or CMT2300A communication modules; It can not control inverters with WiFi communication.`<br>
_Hoymiles has stopped selling the HM-xxxx (NRF24L01+) inverters which are OpenDTU-OnBattery compatible. <br>
Currently on offer are HMT-xxx (CMT2300A), HMS-xxx-xT (CMT2300A) inverters which are OpenDTU-OnBattery compatible.<br>
Also on offer there are HMS-xxx**W**-xT (xxxW = WiFi) inverter series which are NOT OpenDTU-OnBattery compatible (stand 07.06.2024)_

## History of the project

The original OpenDTU project was started from [this](https://www.mikrocontroller.net/topic/525778) discussion (Mikrocontroller.net). It was the goal to replace the original Hoymiles DTU (Telemetry Gateway) with their cloud access. With a lot of reverse engineering the Hoymiles protocol was decrypted and analyzed.

Summer 2022 I bought my Victron MPPT battery charger, and didn't like the idea to set up a separate ESP32 to receive the charger data. I decided to fork OpenDTU and extend it with battery charger support and a dynamic power limiter to my own needs. Hoping someone can make use of it.

## Highlights of OpenDTU-OnBattery

This project is still under development and adds following features:

* Support Victron's VE.Direct protocol on the same chip (cable based serial interface!). Additional information about VE.Direct can be downloaded directly from [Victron's website](https://www.victronenergy.com/support-and-downloads/technical-information)
* Dynamically sets the Hoymiles power limited according to the currently used energy in the household. Needs an HTTP JSON based power meter (e.g. Tasmota), an MQTT based power meter like Shelly 3EM or an SDM power meter or an SMA Home Manager 2.0
* Voltage correction that takes the voltage drop because of the current output load into account (not 100% reliable calculation)
* Can read the current solar panel power from the Victron MPPT and adjust the limiter accordingly to not save energy in the battery (for increased system efficiency). Increases the battery lifespan and reduces energy loses
* Settings can be configured in the UI
* Battery support: Read the voltage from Victron MPPT charge controller or from the Hoymiles DC inputs and starts/stops the power producing based on configurable voltage thresholds (Battery voltage is indicator of the State of Charge (SOC%) percent.)
* Battery support: Read the SOC% for starting/stopping the power output and provide the battery data:
  - via CAN bus (SN65HVD230 interface) for Pylontech/Pylontech compatible batteries
  - via Victron SmartShunt (using Ve.Direct protocol).
  - via Jikong (JK) BMS (using serial connection)
  - via MQTT (Broker)  
* Huawei R4850G2 power supply unit that can act as AC charger. Supports status shown on the web interface and options to set voltage and current limits on the web interface and via MQTT. Connection is done using CAN bus (needs to be separate from Pylontech CAN bus) via MCP2515/TJA1050 interface. `Note: Huawei R4850G2 control is not currently but, very soon (stand Aug.2024) will be possible with inverters with CMT2300A communication module`
* Since Firmware Version 2024.06.03 it can handle connections from up to three Victron MPPTs simultaneously 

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
  
## Documentation

Full documentation of OpenDTU-OnBattery extensions can be found on the sub pages of this wiki &mdash;<br>
see the [pages overview sidebar](#wiki-pages-box), on the upper right in desktop view and near the bottom in mobile view.<br>
In particular, the dynamic power limiter and its settings are documented [here](../Dynamic-Power-Limiter).

For documentation of OpenDTU core functionality I refer to the original [repo](https://github.com/tbnobody/OpenDTU) and its [documentation](https://opendtu.solar).

Please note that OpenDTU-OnBattery may change significantly during its development.
Bug reports, comments, feature requests and fixes are most welcome!

To find out what's new or improved have a look at the [changelog](https://github.com/helgeerbe/OpenDTU-OnBattery/releases).

A documentation how to install the software on an ESP32 can be found in the [Code documentation](https://github.com/helgeerbe/OpenDTU-OnBattery/blob/development/docs/hardware_flash.md).

## Acknowledgment

A special Thank to Thomas Basler (tbnobody) the author of the original [OpenDTU](https://github.com/tbnobody/OpenDTU) project. You are doing a great job!

Last but not least, I would like to thank all the contributors. With your ideas and enhancements, you have made OpenDTU-OnBattery much more than I originally had in mind.
