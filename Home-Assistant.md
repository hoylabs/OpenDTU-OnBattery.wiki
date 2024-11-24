
## Pylontech in Home Assistant Energy Dashboard

Thanks to [Somtom](https://github.com/Somtom) and [meisterlampe](https://github.com/meisterlampe), you may find some useful information in the link below:

[Pylontech in Home Assistant Energy Dashboard #523](https://github.com/helgeerbe/OpenDTU-OnBattery/discussions/523)

---------------

## Home Assistant shows OpenDTU-OnBattery changing the Non-Persistant as well as the Persistant Limit of my inverter

If you do not know the impact of changing the Persistant Limit of an Inverter, no need to read further (what you do not know, won't hurt you).

OpenDTU-OnBattery Dynamic Power Limiter DPL **does not change the Persistant Limit** of the inverter!<br>
DPL only sends Non-Persistant Limit commands to the inverter.

By design, the Inverter reports only one value, without specifying whether it is Persistant or, Non-persistant.<br>
There is no possibility to ask the inverter whether its limit is Persistant or Non-persistant (address your complaints to Hoymiles, not to OpenDTU-OnBattery).<br>

As a result of the above, Home Assistant reports the same value under both Non-Persistant and Persistant.

![image](https://github.com/user-attachments/assets/fd1f37bd-fcba-40e6-8050-1be2d53e4e71)

---------------





