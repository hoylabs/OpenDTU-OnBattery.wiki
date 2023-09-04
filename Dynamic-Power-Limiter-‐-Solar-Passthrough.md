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
