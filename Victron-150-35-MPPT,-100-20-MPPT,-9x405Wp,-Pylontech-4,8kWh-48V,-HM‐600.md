Many thanks to the makers of OpenDTU and especially of OpenDTU on battery!! Great Job!

For those who are still thinking how to build something like this, I will share my setup with you as an idea.
To comply with German regulations, the Hoymiles is limited to 600W.

Safety instruction: no liability! Welders also work with DC voltage and weld from 50A upwards! Whoever builds this should understand something about electronics and should know what he/she is doing!

My setup:

1x ESP32 NodeMCU OpenDTU-onBattery with nRF24+ module on my own designed PCB
1x ESP32 NodeMCU with OpenDTU-onBattery for the second MPPT
1x Victron MPPT 150/35 48V
1x Victron 100/20
1x Pylontech US5000 48V 4,8kWh
1x Hoymiles HM-600
1x IR Volkszähler Hichi
IoBroker as central home server

The system works with the json from the Hichi, this means I only use the power which I need in the moment and the rest will be stored in the Pylontech.

Here are some pictures of my Installation so far:
![1000032970](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/62470796/c86312df-00da-4bbe-a489-68a0b5229e42)


![WhatsApp Image 2023-09-15 at 17 46 18 (1)](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/62470796/c423bf1c-8b15-4f89-9da6-e7da479e0515)
![WhatsApp Image 2023-09-15 at 17 46 18](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/62470796/4e342adb-3c02-44ac-a1b4-7a58a5f85685)


Here are some pictures of the PCB Version with Terminals and the schematic.

![Screenshot 2023-11-14 205545](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/62470796/4a98cbe0-2b5f-4986-92ac-e2919474aaf1)
![IMG_20231003_211457](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/62470796/313384e5-878f-45bc-a13d-486318352db7)
![IMG_20231003_211528](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/62470796/4d45dd23-de8d-4fcf-8422-e83905d125d2)
![Schematic_OpenDTU-onBattery-V4 0_2023-09-24](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/62470796/73faa797-aaff-483d-baad-19aec38fa2e8)

Here are some pictures of the PCB Version with Plug and Play Connectors and the schematic.
![1](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/62470796/9b625834-fcbb-4316-ba4a-905cd3f06016)
![2](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/62470796/8ed3c424-e6b6-45a1-b11d-135beec5bf3a)
![3](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/62470796/84e5ca0d-5577-450d-b9e3-058b11925c0a)
![4](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/62470796/32683a23-c594-42d9-a55c-bd36be21f322)



The pin mapping json file for my PCB can be downloaded here.

https://drive.google.com/file/d/1GLrT0aK9K-aRN6jij3oEBK_kOthwY1h1/view?usp=drive_link

And for the S3 Version here:

https://docs.google.com/document/d/1m-3FZVzABxJfsEXZBtcTJhnjyqLBD5Oyh-0H5jdUB_o/edit?usp=drive_link

CANH from Pylontech is Pin4 from the RJ45

CANL from Pylontech is Pin5 from the RJ45

GND is connected to the left Pin of the Victron

5V is connected to the right Pin of the Victron

TX is connected to the middle right Pin of the Victron, as following picture shows

![500px-Victron_cable_unit_pinout](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/62470796/9bb560cc-59ec-40ea-a6f1-1c1829bffa71)


Feel free to contact me.
https://instagram.com/lukas_prints3d?igshid=MTk0NTkyODZkYg==

