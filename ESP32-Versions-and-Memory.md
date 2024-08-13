
Due to the growing size of the code and the flash memory limitations of the common ESP32 boards (4 MB) on the market today, we know that **sometime in the future**, ESP32 boards with a minimum of 8 MB of flash memory will be required to run the OpenDTU-OnBattery firmware. See [Announcement in #1025](https://github.com/helgeerbe/OpenDTU-OnBattery/issues/1025) for more details.

_**Note: Users report that some board-versions have WiFi problems**_ https://github.com/helgeerbe/OpenDTU-OnBattery/issues/935#issuecomment-2138018534 

Preferred are boards with the ESP32-S3, and `-N8R`, `-N16R`, `-N32R` in their names, indicating 8 MB, 16 MB or 32 MB flash memory, respectively.

![ESP32-S3 Versions B](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/6739d60e-ce66-4d6f-9715-4ce18addaa7c)

![ESP32 16MB vs 8MB Ali](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/6f3bba22-4e1c-4fc1-9d06-5f96260ff1d6)

![ESP32-S3_DevKitC-1_pinlayout_v1 1](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/38cad069-c943-454a-8fb0-886ca8c67ed6)

### Important info for those intending to use the 5V as Output
At its default form, the 5V Pin is for Input current ONLY!
There is a Solder Bridge marked IN-OUT near PINs 11-12 which you must close, if you want to have 5V OUTPUT
![Wrong 5V - Solution - Copy](https://github.com/user-attachments/assets/5bbc7bb3-e6c7-4ed9-920a-319f44ef6438)



## Posibilities / Ready-Boards

You can put together your 8 MB or 16 MB system using individual components (example below).

![Wiring_ESP32_Symbol - Victr1Victr2PylontechHuaweiRelaisCMT2300upd](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/61aebe4e-2379-4a11-8315-250567a345cc)

Alternatively, there are a few 8 MB or 16 MB integrated boards available, or under development, which combine many peripheral connections. Examples:

- There is OpenDTU-Fusion Board available:
<img width="640" alt="OpenDTU-Fusion2" src="https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/b6bb3363-ad24-4f2d-a448-2cf2b7d3f578">

with CANBus/VE.Direct add-on board for Battery CANbus and Victron MPPT/SHUNT communication:
<img width="640" alt="OpenDTU-Fusion CAN" src="https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/e8737f3e-e311-491b-a7ff-0751e0800729">

***

- There is OnBattery-Pro board (currently (May 2024) undergoing Beta-testing):

![OnBatery-Pro](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/54f687ed-8e7e-4512-ae53-29e4c6c326bc)


***

- There is an "OpenDTUonBattery Platine mit Maximal-Ausbau DC/DC und JK-BMS Stecker" board with direkt JK-BMS and Huawei Rectifier option (currently (May 2024) under development):

<img width="640" alt="28566-grafik" src="https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/8a44f5a6-9088-4833-9c31-a8dd2b3a4a4b)">

***
