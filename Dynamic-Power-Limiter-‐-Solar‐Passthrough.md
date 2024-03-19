The dynamic power limiter is responsible for automatic inverter power limit adjustment. 
It will take the power meter (i.e. currently consumed power), the solar power, and the battery charge state into account.
The inverter is steered such that the currently consumed power (as provided by the power meter) is compensated for as good as possible.

Solar-Passthrough is a feature that, if activated, ensures that any available solar power is first used to cover the needs of the household. Only surplus solar power will charge the battery.

## Definitions

* Battery _charge_ cycle: A battery charge cycle is started when the battery SoC or voltage falls below the respective stop threshold. The charge cycle completes when the battery SoC or voltage reaches the respective start threshold.
* Battery _discharge_ cycle: The battery is or was charged to or beyond the start threshold. The discharge cycle ends when the battery SoC or voltage reaches the respective stop threshold.

Note: After a reboot the battery is assumed to be in a charge cycle unless the SoC or voltage is found to be above the respective start threshold.

## Solar-Passthrough is off

The inverter is disabled during a battery charge cycle. All solar power will charge the battery. The inverter is enabled during a battery discharge cycle. The inverter will use as much power as is needed to compensate the household consumption. Depending on the current consumption and the available solar power, the battery is drained.

## Solar-Passthrough is on

As without Solar-Passthrough, in general the inverter is disabled during a battery charge cycle and it is enabled during a battery discharge cycle.

In addition, the available solar power will be used to compensate for the currently used energy _instead_ of charging the battery. This means the inverter may be on even if the battery is in a charge cycle.

In this case, the inverter power limit is constrained to the solar power output, so that discharging the battery is avoided. Since the inverter is still also constrained to the power meter value, surplus solar energy will charge the battery.

### Using the battery at night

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

* If you have a battery interface configured, set the Full Solar-Passthrough SoC threshold (Battery SoC - Start threshold for full solar passthrough) to **0 %**. The DPL will then ignore this setting to determine whether to start Full Solar-Passthrough.
* Set the Full Solar-Passthrough start voltage threshold (DC Voltage - Start threshold for full solar passthrough) to **0 V**.
* Set the Full Solar-Passthrough stop voltage threshold (DC Voltage - Stop threshold for full solar passthrough) to a value your system will never reach, e.g., **100V**.

These settings make sure that Full Solar-Passthrough is effectively never activated (and is disabled in case it is currently active while you are adjusting these settings to disable it).

## Example Graphs

https://github.com/helgeerbe/OpenDTU-OnBattery/discussions/336#discussioncomment-6542116

![](https://user-images.githubusercontent.com/59169507/255962116-bc10101e-139f-4465-9fb9-b6d6fbea0777.png)

https://github.com/helgeerbe/OpenDTU-OnBattery/discussions/367

![](https://user-images.githubusercontent.com/91614910/259005314-b08eb544-71e1-4cf1-bb95-f5d1e3b3aec5.png)