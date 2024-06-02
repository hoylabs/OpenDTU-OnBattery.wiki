
Due to the growing size of the code and the memory limitations of the common ESP32 boards (4Mb Flash) on the market today, we predict **sometime in the future,** ESP32 boards with minimum 8Mb will be necessary to run the OpenDTU-onBattery code. 

_**Note: Users report that some board-versions have WiFi problems**_ https://github.com/helgeerbe/OpenDTU-OnBattery/issues/935#issuecomment-2138018534 

Such boards' naming will have the ESP32-S3 and -N8R, -N16R, -N32R indicating 8MB,16Mb or 32Mb Flash memory respectively.

![ESP32-S3 Versions B](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/6739d60e-ce66-4d6f-9715-4ce18addaa7c)

![ESP32 16MB vs 8MB Ali](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/6f3bba22-4e1c-4fc1-9d06-5f96260ff1d6)

![ESP32-S3_DevKitC-1_pinlayout_v1 1](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/38cad069-c943-454a-8fb0-886ca8c67ed6)


## Posibilities / Ready-Boards

You can put together your 16Mb system using individual components (example below)

![Wiring_ESP32_Symbol - Victr1Victr2PylontechHuaweiRelaisCMT2300upd](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/61aebe4e-2379-4a11-8315-250567a345cc)

Alternatively, there are a few 16Mb integrated boards available or, under development that combine many options. Some examples:

- There is OpenDTU-Fusion Board available, currently without a CANbus/VE.Direkt:
<img width="640" alt="OpenDTU-Fusion2" src="https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/b6bb3363-ad24-4f2d-a448-2cf2b7d3f578">

(CANBus/VE.Direct add-on board is currently (May 2024) undergoing Beta-testing):
<img width="640" alt="OpenDTU-Fusion CAN" src="https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/e8737f3e-e311-491b-a7ff-0751e0800729">

***

- There is OnBattery-Pro board (currently (May 2024) undergoing Beta-testing):

`Note: current OpenDTU-OnBattery Software (May 2024) can support max. two of the three Ve.Direct Ports of this board`
![OnBatery-Pro](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/54f687ed-8e7e-4512-ae53-29e4c6c326bc)


***

- There is an "OpenDTUonBattery Platine mit Maximal-Ausbau DC/DC und JK-BMS Stecker" board with direkt JK-BMS and Huawei Rectifier option (currently (May 2024) under development):

<img width="640" alt="28566-grafik" src="https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/8a44f5a6-9088-4833-9c31-a8dd2b3a4a4b)">

***
