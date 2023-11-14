Many thanks to the makers of OpenDTU and especially of OpenDTU on battery!! Great Job!

For those who are still thinking how to build something like this, I will share my setup with you as an idea.
To comply with German regulations, the Hoymiles is limited to 600W.

Safety instruction: no liability! Welders also work with DC voltage and weld from 50A upwards! Whoever builds this should understand something about electronics and should know what he/she is doing!

My setup:

1x ESP32 NodeMCU OpenDTU-OnBattery with nRF24+ module on my own designed PCB
1x Victron MPPT 150/35 48V
1x Pylontech US5000 48V 4,8kWh
1x Hoymiles HM-600
1x IR Volkszähler Hichi
IoBroker as central home server

The system works with the json from the Hichi, this means I only use the power which I need in the moment and the rest will be stored in the Pylontech.

Here are some pictures of my Installation so far:
![openDTU-onBattery](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/62470796/b1f894e9-85df-4de3-b56c-c327f2eecf92)

![WhatsApp Image 2023-09-15 at 17 46 17](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/62470796/08222578-be00-42d2-a5b3-f93dadbd6bf4)
![WhatsApp Image 2023-09-15 at 17 46 18 (1)](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/62470796/c423bf1c-8b15-4f89-9da6-e7da479e0515)
![WhatsApp Image 2023-09-15 at 17 46 18](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/62470796/4e342adb-3c02-44ac-a1b4-7a58a5f85685)

Here are some pictures of my first PCB Version and the pin mapping.

![5b5c070d-10e0-4363-8c05-3f5b2941e793](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/62470796/18e694fc-ab99-4bd5-b4c1-1e6b5b492f6b)
![a0686b19-fbf7-45e2-ab2a-77e72d957318](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/62470796/b1147dbc-1a92-4093-9ac8-37a3a9ad7145)

The pin mapping json file for my PCB can be downloaded here.

https://drive.google.com/file/d/1lUzZQ18o50LrRG40BxqsT1ZDRSwxh7zN/view?usp=sharing

Here are some pictures of my second PCB Version and the pin mapping.

![Screenshot 2023-11-14 205545](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/62470796/4a98cbe0-2b5f-4986-92ac-e2919474aaf1)
![IMG_20231003_211457](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/62470796/313384e5-878f-45bc-a13d-486318352db7)
![IMG_20231003_211528](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/62470796/4d45dd23-de8d-4fcf-8422-e83905d125d2)
![Schematic_OpenDTU-onBattery-V4 0_2023-09-24](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/62470796/73faa797-aaff-483d-baad-19aec38fa2e8)


The pin mapping json file for my PCB can be downloaded here.

https://drive.google.com/file/d/1YPi29GY9U1UjJn8m9xLDAxlYiCUk0H9c/view?usp=sharing

CANH from Pylontech is Pin4 from the RJ45

CANL from Pylontech is Pin5 from the RJ45

GND is connected to the left Pin of the Victron

5V is connected to the right Pin of the Victron

TX is connected to the middle right Pin of the Victron, as following picture shows

![500px-Victron_cable_unit_pinout](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/62470796/9bb560cc-59ec-40ea-a6f1-1c1829bffa71)


Feel free to contact me.
https://instagram.com/lukas_prints3d?igshid=MTk0NTkyODZkYg==

