
**Zero feed throttle (Nulleinspeisung)** – [without Battery](https://github.com/helgeerbe/OpenDTU-OnBattery/wiki/Dynamic-Power-Limiter-%28Nulleinspeisung%29-%E2%80%93-OHNE-BATTERIE) 

**Zero feed throttle (Nulleinspeisung)** – [with Battery](https://github.com/helgeerbe/OpenDTU-OnBattery/wiki/Dynamic-Power-Limiter-%28Nulleinspeisung%29-%E2%80%93-MIT-BATTERIE)


How does Solar-Passthrough work?

there are two modes
* empty at night

When the sun is shining and your consumption allows it, the energy is directly fed into the grid (provided your battery is above the cut-off voltage) to avoid storage in the battery. If more energy is generated than your upper limit, the excess electricity is stored in the battery.
If there is no sunlight, no energy is fed into the grid. Once the start voltage is reached, energy is also fed into the grid even if the sun is no longer shining.

* empty when full

*to be described*

More Details under [Dynamic Power Limiter ‐ Solar Passthrough](https://github.com/helgeerbe/OpenDTU-OnBattery/wiki/Dynamic-Power-Limiter-%E2%80%90-Solar-Passthrough)

Solar-Passthrough examples

https://github.com/helgeerbe/OpenDTU-OnBattery/discussions/336#discussioncomment-6542116

![](https://user-images.githubusercontent.com/59169507/255962116-bc10101e-139f-4465-9fb9-b6d6fbea0777.png)

https://github.com/helgeerbe/OpenDTU-OnBattery/discussions/367

![](https://user-images.githubusercontent.com/91614910/259005314-b08eb544-71e1-4cf1-bb95-f5d1e3b3aec5.png)

![OpenDTU-onBattery Dynamic Power Limiter DE -](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/dc8053be-017a-45f9-9d25-35daf606a79a)

![OpenDTU-onBattery Dynamic Power Limiter EN -](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/89347ed5-a80d-40db-889a-cadc4224462a)

