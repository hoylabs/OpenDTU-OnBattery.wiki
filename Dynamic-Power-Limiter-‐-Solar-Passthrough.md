The dynamic power limiter is responsible for automatic inverter power adjustment. 
It will take the Power Meter (i.e. currently consumed power), the solar power and the battery charge state into account. 
The dynamic power limiter supports a few different strategies that can be configured from the user interface:

### Solar Passthrough is off
When using this strategy, the inverter is steered such that the currently consumed power (as provided by the power meter) is compensated for. 
This is done as long as the battery charge state is above the limit set by the stop threshold. 
The inverter is turned off if the battery reaches the limit and is only re-enabled if the battery charge state reaches the limit set by start threshold.

### Solar Passthrough is on and the Battery Drain Strategy is empty when full
This case applies the same strategy as the strategy above. 
In addition, Solar Power will be used to compensate for the currently used energy in cases where the battery discharge is disabled. In this case the inverter power limit is constrained to the input solar power and the power meter value so that battery discharge is avoided.

### Solar Passthrough is on and the Battery Drain Strategy is empty at night
When using this strategy, the inverter is steered such that the currently consumed power (as provided by the power meter) is compensated for. During daytime: energy is taken from solar and from the battery, if the battery level is above the start threshold. 
At night: battery power is used until the battery level reaches the stop threshold. When operating on solar power only (i.e. without using the battery) the inverter power limit is constrained to the input solar power and the power meter value so that battery discharge is avoided. The daytime / nighttime switch is based on the Victron MPPT Solar Charger power and 20W input are required in this case.


### ---------------------
## Some Tips
### Solar Passthrough Start/Stop
You can define the state of battery after which, Solar Passthrough will become active, in two ways:
- **Akku SOC - Start Solar-Passthrough** defining the % SOC (State of Charge) of your battery _(provided your Battery's CAN-Bus is recognised by the OpenDTU)_
- **DC Spannung- Start Solar-Passthrough** defining the Voltage of the battery _(see your Battery's manual about the voltage values and the percentage state of the battery)_

![focus Start Solar-Passthrough](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/1992e47e-02f9-4a0b-a312-c24b8470cc6f)

Similarly, you can define the state of battery after which, Solar Passthrough will stop, in two ways:
- **Akku SOC - Stop Solar-Passthrough**
- **DC Spannung- Stop Solar-Passthrough**


### Victron MPTT behaviour during Solar Passthrough
We have experienced cases where upon activation of Solar-Passthrough, the Victron MPTT provided values that showed as if it had stopped producing.
This was not the case, as the following case study explains:
The Battery reached the defined **Akku SOC - Stop Solar-Passthrough** limit of 96% around 13:30
![Victron LeistungA](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/5d8eb570-d4b6-4f50-8571-8ed744ddd325)
...and the charge level remained constant at 96% after that, until 18:30
![Victron LeistungAb](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/4bb6e6bf-03d9-49dd-8b2b-194a840b7000)
As of 14:00 the Hoymiles was activated and started producing at high rates (around 1200W, see picture below)
![Victron LeistungB](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/af99938d-3cd6-4fe9-9870-58148025f251)
Since the Battery charge level remained constant at 96% during that time, the battery was not used, it is therefore obvious the Hoymiles used all the energy provided by the Victron.
Despite the above fact, the Victron Data showed 0 Amperes thus zero Watt during the time Solar Passthrough was activated (see picture below).
![Victron LeistungC](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/66500162-13bf-4077-8376-41712c9f02e1)

It is not (yet) easy to explain the reason why it appears as if the Victron MPTT stopped producing (although it has not).
In any case, Solar Passthrough is working, the battery is not charged above set limit and the Victron MPTT is producing the max possible amount.

The relevant Victron MQTT Values are shown below:
![Victron LeistungD](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/b25c3fcc-0b8f-48de-90b6-7dff774b9d91)
