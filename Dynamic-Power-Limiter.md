Note: You can activate/deactivate the Dynamic Power Limiter by sending a command ("0", "1" or "2") from your Home Automation System, using MQTT.
Read the complete information and details at [MQTT power-limiter-topics](https://github.com/helgeerbe/OpenDTU-OnBattery/wiki/MQTT#power-limiter-topics)

In Short:
> The topic is "powerlimiter/cmd/mode". If the value is "1", the DPL will be disabled (and the inverter will be shut down), as if you disabled the DPL from the OpenDTU-OnBattery WebUI. If the value is "0", the DPL will operate as setup using the OpenDTU-OnBattery WebUI.

> Make the toggle switch write "0" if enabled, and make it write "1" if disabled. 

> Three modes are implemented:

> 0 - Normal operation: The Power Limiter works as configured through the web application.

> 1 - Fully disable: The inverter is shut down and the Power Limiter stops operating, as if it was disabled in the web application.

> 2 - Unconditional Solar Passthrough: The power limit is set such that all solar power (adjusted for efficiency) is fed into the home. This is done irrespective of grid consumption and without consuming energy from the battery, which is the key difference to the regular Power Limiter Solar Passthrouh feature. Essentially, the inverter mimics the behavior of a traditional, non-smart inverter. This can be particularly useful in scenarios where solar power is better stored elsewhere, such as in an electric car.


***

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

