The dynamic power limiter is responsible for automatic inverter power limit adjustment. 
It will take the power meter (i.e. currently consumed power), the solar power, and the battery charge state into account.
The inverter is steered such that the currently consumed power (as provided by the power meter) is compensated for as well as possible.

Solar Passthrough is a feature that, if activated, ensures that any available solar power is first used to cover the needs of the household. Only surplus solar power will charge the battery.

## Definitions

* Battery _charge_ cycle: A battery charge cycle is started when the battery SoC or voltage falls below the respective stop threshold. The charge cycle completes when the battery SoC or voltage reaches the respective start threshold.
* Battery _discharge_ cycle: The battery is or was charged to or beyond the start threshold. The discharge cycle ends when the battery SoC or voltage reaches the respective stop threshold.

Note: After a reboot the battery is assumed to be in a charge cycle unless the SoC or voltage is found to be above the respective start threshold.

## Solar Passthrough is off

The inverter is disabled during a battery charge cycle. All solar power will charge the battery. The inverter is enabled during a battery discharge cycle. The inverter will use as much power as is needed to compensate the household consumption. Depending on the current consumption and the available solar power, the battery is drained.

## Solar Passthrough is on and the Battery Drain Strategy is "empty when full"

As without Solar Passthrough, in general the inverter is disabled during a battery charge cycle and it is enabled during a battery discharge cycle.

In addition, the available solar power will be used to compensate for the currently used energy _instead_ of charging the battery. This means the inverter may be on even if the battery is in a charge cycle.

In this case, the inverter power limit is constrained to the solar power output, so that discharging the battery is avoided. Since the inverter is still also constrained to the power meter value, surplus solar energy will charge the battery.

## Solar Passthrough is on and the Battery Drain Strategy is "empty at night"

**During daytime:** Behaves as if the Battery Drain Strategy was "empty when full".

**At night:** battery power is used until the battery level reaches the stop threshold. This means the battery switches to a discharge cycle even if the charge cycle did not complete.

The switch between daytime and nighttime operation is based on the Victron MPPT Solar Charger power. An output of 20W or more is interpreted as daytime.

## Full Solar Passthrough

There is an additional battery SoC/voltage threshold, which activates **Full** Solar Passthrough. While the battery is charged to or beyond this threshold, the inverter's limit is set to match the solar power output regardless of the power meter value. This means surplus solar power is fed into the grid.

## Example Graphs

https://github.com/helgeerbe/OpenDTU-OnBattery/discussions/336#discussioncomment-6542116

![](https://user-images.githubusercontent.com/59169507/255962116-bc10101e-139f-4465-9fb9-b6d6fbea0777.png)

https://github.com/helgeerbe/OpenDTU-OnBattery/discussions/367

![](https://user-images.githubusercontent.com/91614910/259005314-b08eb544-71e1-4cf1-bb95-f5d1e3b3aec5.png)

## Some Tips

### Solar Passthrough Start/Stop
You can define the state of battery after which, Solar Passthrough will become active, in two ways:
- **Akku SOC - Start Solar-Passthrough** defining the % SOC (State of Charge) of your battery _(provided your Battery's CAN-Bus is recognised by the OpenDTU)_
- **DC Spannung- Start Solar-Passthrough** defining the Voltage of the battery _(see your Battery's manual about the voltage values and the percentage state of the battery)_

![focus Start Solar-Passthrough](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/1992e47e-02f9-4a0b-a312-c24b8470cc6f)

Similarly, you can define the state of battery after which, Solar Passthrough will stop, in two ways:
- **Akku SOC - Stop Solar-Passthrough**
- **DC Spannung- Stop Solar-Passthrough**