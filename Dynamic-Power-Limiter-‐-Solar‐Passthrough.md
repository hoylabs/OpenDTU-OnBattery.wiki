# Introduction

Solar-Passthrough is a feature that, if activated, ensures that any available solar power is **first used to cover the needs of the household**. **Is there any surplus solar power left, it will be used to charge the battery.**

See [definitions in parent page](https://github.com/helgeerbe/OpenDTU-OnBattery/wiki/Dynamic-Power-Limiter#definitions) to understand the battery charge and discharge cycle.

# Solar-Passthrough is OFF

* The inverter is disabled during the battery CHARGE cycle
* All solar power will be used to charge the battery
* The inverter is enabled during a battery DISCHARGE cycle
   * The inverter will use as much power as is needed to compensate the household consumption
   * Depending on the current consumption and the available solar power, the battery is drained.

# Solar-Passthrough is ON

As with Solar-Passthrough OFF, in general the inverter is disabled during a battery CHARGE cycle and it is enabled during a battery DISCHARGE cycle.

* Available solar power will be used with priority cover the needs of the household
  * The inverter is enabled during the battery CHARGE cycle
* The inverter power limit is constrained to the **solar power output** thus, discharging of the battery is avoided. 
* Any surplus solar power remaining after covering the needs of the household will be used to charge the battery

## Using the battery at night

You can enable the switch "Use battery at night even if only partially charged". Enabling this means the battery switches to a discharge cycle at night even if the charge cycle did not complete.

The switch between daytime and nighttime operation is based on the Victron MPPT charger controller(s) power. An output of 20W or more is interpreted as daytime.

## Full Solar-Passthrough

There is an additional battery SoC/voltage threshold, which activates **Full** Solar-Passthrough. While the battery is charged to or beyond this threshold, the inverter's limit is set to match the solar power output regardless of the power meter value. This means surplus solar power is fed into the grid.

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