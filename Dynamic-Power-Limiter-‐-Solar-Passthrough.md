The dynamic power limiter is responsible for automatic inverter power adjustment. 
It will take the Power Meter (i.e. currently consumed power), the solar power and the battery charge state into account. 
The dynamic power limiter supports a few different strategies that can be configured from the user interface:

### Solar Passthrough
Solar Passthrough is a very clever system that, when activated, ensures that any available Solar Power from the sun is first used to cover the needs of the household. Any unused Solar Power remaining, will be used to charge the battery. 

### Solar Passthrough is off
When using this strategy, the inverter is steered such that the currently consumed power (as provided by the power meter) is compensated for. 

This is done as long as the battery charge state is **higher** the limit set by the **stop** _threshold_. 

The inverter is turned off if the battery reaches the **stop** _threshold_ limit and is only re-enabled if the battery charge state reaches the limit set by **start** _threshold_.

### Solar Passthrough is on and the Battery Drain Strategy is empty when full
This case applies the same strategy as the strategy above. 

In addition, Solar Power will be used to compensate for the currently used energy in cases where the battery discharge is disabled. 

In this case, the inverter power limit is constrained to the input solar power and the power meter value so that battery discharge is avoided.

### Solar Passthrough is on and the Battery Drain Strategy is empty at night
When using this strategy, the inverter is steered such that the currently consumed power (as provided by the power meter) is compensated for. 

**During daytime:** energy is taken from solar **and from the battery, if the _battery level is above the **start** threshold._** 

**At night:** battery power is used until the battery level reaches the **stop** _threshold_. 

When operating on solar power only (i.e. without using the battery) the inverter power limit is constrained to the input solar power and the power meter value so that battery discharge is avoided. 

The daytime / nighttime switch is based on the Victron MPPT Solar Charger power and 20W input are required in this case.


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



