# Introduction

Solar-Passthrough is a feature that, if activated, ensures that any available solar power is **first used to cover the needs of the household**. **Is there any surplus solar power left, it will be used to charge the battery.**

See [definitions in parent page](https://github.com/helgeerbe/OpenDTU-OnBattery/wiki/Dynamic-Power-Limiter#definitions) to understand the battery **charge** and **discharge** cycle.

# Solar-Passthrough is OFF

* The inverter is disabled during the battery CHARGE cycle
* All solar power will be used to charge the battery
* The inverter is enabled during a battery DISCHARGE cycle
   * The inverter will use as much power as is needed to compensate the household consumption
   * Depending on the current consumption and the available solar power, the battery is drained.

# Solar-Passthrough is ON

As with Solar-Passthrough OFF, in general the inverter is disabled during a battery CHARGE cycle, and it is enabled during a battery DISCHARGE cycle.<br>
The only difference happens during the battery CHARGE cycle:
* If there is solar power available (Victron MPPT is producing power), it will be used first to cover the household consumption
  * The inverter is thus enabled and producing power even though we are in a battery CHARGE cycle
  * The inverter power limit is constrained to the **solar power**. This way, discharging of the battery is avoided
* Surplus solar power (happens when solar output is greater than the household consumption) will be used to charge the battery

## Use battery at night even if only partially charged

You can enable the switch "Use battery at night even if only partially charged". <br>
`Note: There seems to be a 'Bug' with the current Firmware version (stand: Jul.2024) and daytime operation. 
IF your are experiencing erratic performance during daytime, please DISABLE the option 'Use battery at night even if only partially charged'. This will be fixed very soon.`

* The battery switches to a discharge cycle "at night", even if the charge cycle did not complete 
  * Start Threshold for Battery Discharging % is not taken into account
  * Start Threshold for Battery Discharging V is not taken into account

"At Night": The switch between daytime and nighttime operation is based on the Victron MPPT charger controller(s) power. **An output of 20W or more is interpreted as daytime.**

This is a particularly useful feature during the dark winter days, when it unlikely that there will be enough solar power to complete the full charge cycle, i.e. charge the battery up to the "Start Threshold for Battery Discharging" % or V level

## Full Solar-Passthrough

There is an additional battery SoC/voltage threshold, which activates **Full** Solar-Passthrough. 

During the battery charging cycle, when the battery reached or is above this threshold:
* The inverter is enabled during the battery CHARGE cycle
* The inverter's limit is set to match the total solar power output (regardless of the power meter value)

This means surplus solar power is fed into the grid.

The aim of Full Solar-Passthrough is to prevent your battery from being charged beyond a certain threshold. There maybe conditions where your prefer charging your battery to max 90% for example, instead of charging it full every time.

Full Solar-Passthrough is effective only if your inverter is capable of absoring as much energy as your Victron MPPT can provide.
* If your HM-600 Inverter absorbs max 600W but, your Victron MPPT produces 1000W, then 600W will be produced and the remaining 400W (1000W-400W) will be used to charge the batterie further.
* The Power Meter values are diregarded during Full Solar-Passthrough. There is no "Zero Feed" (Nulleispeisung). 

### Settings

You can define the state of battery at which Full Solar-Passthrough will become active in two ways:

#### Battery State of Charge (SoC) Threshold

Provided you have a battery interface configured, define the SoC (State of Charge) of your battery at which to start Full Solar-Passthrough. It will be disabled once the SoC drops below this value.

![image](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/3578416/94c743fc-6fb9-4e6c-83fb-1f21a4d914f3)

#### Battery Voltage Thresholds

Define the voltage of the battery at which to start and stop Full Solar-Passthrough.

![image](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/3578416/a0931419-49e4-4e3d-afbd-e9159a3b6e87)

### Disabling Full Solar-Passthrough

In order to prevent feeding into the grid when your battery is full, Full Solar-Passthrough needs to be disabled. Perform the following:

* If you have a battery interface configured, set the Full Solar-Passthrough Start SoC threshold to 0 (zero). The DPL will then ignore this setting to determine whether to start Full Solar-Passthrough.
* Set both the Full Solar-Passthrough Start **and** Stop voltage thresholds to a value your system will never reach, e.g., 60V.

These settings make sure that Full Solar-Passthrough is effectively never activated (and is disabled in case it is currently active while you are adjusting these settings to disable it).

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