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

![WhatsApp Image 2023-09-15 at 17 46 17](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/62470796/08222578-be00-42d2-a5b3-f93dadbd6bf4)
![WhatsApp Image 2023-09-15 at 17 46 18 (1)](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/62470796/c423bf1c-8b15-4f89-9da6-e7da479e0515)
![WhatsApp Image 2023-09-15 at 17 46 18](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/62470796/4e342adb-3c02-44ac-a1b4-7a58a5f85685)


work in progress...
