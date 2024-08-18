# Documenation

See the [introduction to (Full) Solar-Passthrough](https://opendtu-onbattery.net/firmware/solar_passthrough/) and the [documentation of DPL setting](https://opendtu-onbattery.net/firmware/configuration/dpl/).

***

## Example Graphs

https://github.com/helgeerbe/OpenDTU-OnBattery/discussions/336#discussioncomment-6542116

![](https://user-images.githubusercontent.com/59169507/255962116-bc10101e-139f-4465-9fb9-b6d6fbea0777.png)

https://github.com/helgeerbe/OpenDTU-OnBattery/discussions/367

![](https://user-images.githubusercontent.com/91614910/259005314-b08eb544-71e1-4cf1-bb95-f5d1e3b3aec5.png)

### Information when using more than one Victron MPPTs

Currently, it is not required to connect the TX Pin with the Victron MPPT as OpenDTU-onBattery only requires the RX connection in order to receive the information from Victron MPPT. https://github.com/helgeerbe/OpenDTU-OnBattery/wiki/VE.Direct-Interface#vedirect-physical-interface

Nevertheless, it may be interesting to have TX connected, in case you intend to install more Victron MPPTs in the future. 

Schlimchen explains below:
> If two Victron SmartSolar MPPT are in a VE.Smart network and you have connected one of them with OpenDTU-OnBattery in such a way that it can also be addressed (i.e. TX line connected in addition to the RX line and configured accordingly in the device profile pin_mapping.json), then a future OpenDTU-OnBattery release will query the **total network power** of all Victron MPPTs combined. 

> This way, you will be able to use the DPL "solar passthrough" and "full Solar Passtrough" functionality taking both Victron MPPTs into account! 

> You will be able to see all the other details from the first Victron MPPT (the one connected by wire) but, you will only see the "PV power" from the second Victron MPPT. 