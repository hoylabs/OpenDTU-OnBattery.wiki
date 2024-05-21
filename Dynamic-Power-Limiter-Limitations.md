You are probably expecting a lot from the Dynamic Power Limiter (DPL).

And sometimes you may feel disapointed, realising that the DPL does not balance the "zero feed throttle" (Nulleinspeisung) as well as you would expect.

Although it is understandable you may consider the cause of error to be in the DPL programming, there are some other areas you need to look for:

### Fluctuations in Inverter Power

Community member peff74 made some interesting observations:

On close inspection of the performance of the Hoymiles HM-700, I noticed that an inverter with many Inputs connected to the battery, has a brief power dip of 50W about once a minute. 

You can only see this on the electricity meter itself, as it spits out 2 values per second.

If the information one of these power dips reaches the OpenDTU-OnBattery, the DPL will proceed to the necessary adejustmnets and later back again.
Result --> oscillation.

I have noticed this particularly strongly at power levels around 100-200W and when many Inputs are connected:

With only one Input connected to the Battery:

![MitEinemEingang](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/f046468c-adf5-45e5-a0ee-9fd6c1c02607)

With many Inputs connected to the Battery:

![MitZweiEingaenge](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/e5064eee-87d2-42f6-a265-174ca8fd38ac)

whereas as of 250W, the oscillations seems to disappear.

The problem only exists in the 15-35% relative limit range. Whereby it occurs most strongly around 25%.

You can see it clearly in the live view. The limit has not changed, however inverter power jumps almost 20W per channel from one moment to the next:

![MitLimit175W](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/61171bed-0b36-4a96-9d20-5deaa9ec6091)

![MitLimit175W b](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/c471e674-b4a0-4810-8399-bec87022b901)

We can not confirm whether this problem as a general issue of all inverters, or something related to a specific model or specific Firmware Version.


