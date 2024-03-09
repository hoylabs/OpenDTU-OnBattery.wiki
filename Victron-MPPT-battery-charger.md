
[Victron MPTT charger Tipps](https://github.com/helgeerbe/OpenDTU-OnBattery/wiki/Victron-MPPT-Tipps)

[Victron VE.Direct](https://github.com/helgeerbe/OpenDTU-OnBattery/wiki/VE.Direct-Interface)


![Victron 100-20 bis 150-35 Max Limits PV input](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/aee85520-d34f-4658-ae89-f5fa554ec34e)


## How many Panels can I connect to one Victron MPPT?

Welcome to the 100EUR question.

Let's do first some basics. You can connect solar panels between them either
* in serial order like
 
![Series](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/4641c352-9cfe-4c1b-b3e6-62c41f01247b)
* in parallel order like

![Parallel](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/8a419817-7ef8-4e89-a271-6d00ebdd4fa1)
* in combination of both like

![String Serial+paralel](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/0dd908b8-fed5-4b11-a388-a482e5dab886)

When this happens, each series of panels is called "a string"

Also, mixing different Panels is possible (causes power losses)
![Placing DIFFERENT PV modules in Series or Parallel](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/9e6a9059-0514-48d7-9f87-58f55b9bb6ce)

Important rule #1

![Learning](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/a5e7a8c8-ab2c-4b4e-a851-76d785fac337)

Important rule #2

Ambient temperature impacts voltage. The lower the temprature, the higher the voltage and vice versa. Thus, a system that has working fine during the summer months, may break down on on a very cold (sub zero temperatures) sunny winter day!


## East- /West- Panels with only one Victron
People often ask whether they need separate Victron MPPTs if they install Solar Panels at different orientations.

In summary: You could but, **you do not need to!**

A quick (and dirty) explanation: 
* Victron MPPTs expect the Solar Panels to have the same Voltage
* Solar Panels have the same Voltage quickly, even if they hardly produce any power (Amps)
* Having East & West Panels together, both sides will very quickly achieve the same Voltage, one side will be delivering power (high Amps) whereas the other will have low power (low Amps)
* The Victron does not care (since the Voltage is the same on all panels) and will take the power from the panels that can deliver
* There will be ineficiencies early morning/late evening when the one side Panels will have so little sun that they can not even deliver sufficient Voltage
* Despite the small inneficiencies, the savings on the extra Victron (and fuses etc etc) make such setups a good decision

As one Forum member writes:
> Kann ich so bestätigen. Bei mir wären die beiden strings identisch mit identischen Modulen.
In meinen Influxdaten gehen die quasi exakt zeitgleich an und aus und tagsüber sind die Spannungen wirklich nur minimalst auseinander für wenige Minuten. Das rechtfertigt nie und nimmer einen zweiten Laderegler und die ganze Absicherung 2x finanziell, die paar % spielt man nie wieder rein.

The graph from the above member shows, the Voltage difference between Osten and Westen is minimal, during the sun's full circle across the horizon. You will need to zoom-in and look closely in order to see a difference (right clickt with the mouse on the Graph and select "open image in a new tab"):
![Voltage East West newer](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/e95f4caa-b91e-475c-abf1-8b523977009a)

The picture below shows six solar panels of a test installation, spread in different positions and orientations.
The upper row is currently under the sun, while the lower row in completely in the shade.
You will notice that all panels have approx. the same Voltage, although the lower row is not producing ( < 1 Amperes)
![All Panels](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/52a42f15-bbe8-4afb-8166-7af260261c26)

Another example: Two panels connected to the same MPPT. One almost fully in the shade, the other full under the sun. **Both have the same Voltage**, although the shaded panel does not deliver any energy (0,61A)
![TwoPanelsShadingGarten](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/fd13c3ea-1ae2-4a3f-97f4-719a001c562e)



For more Information:

[#249](https://github.com/helgeerbe/OpenDTU-OnBattery/discussions/249#discussioncomment-6100464)

see also here:
https://www.ikz.de/detail/news/detail/deutliche-kostenreduzierung-bei-minimalen-ertragsverlusten-ostwest-ausgerichtete-pv-anlagen-mit-n/
> No disadvantages
The tests on the two PV systems have shown that mismatching losses occur in an east/west aligned PV system with a common inverter for the east and west generators. As expected, however, these losses are very low and are partially compensated for by the fact that the common inverter usually operates in a higher efficiency range. The minimal yield losses are offset by significant cost reductions in other areas: Firstly, the number of inverters can be reduced, and secondly, the nominal output of the common inverter can be reduced by up to 35% - depending on the angle of inclination of the installed solar modules. In addition, the installation costs can also be minimized.


## Victron MPPT Calculator Tool

Victron has developped a very good tool to help you ensure your selected configuaration is within safety limits:
[https://www.victronenergy.com/mppt-calculator](https://www.victronenergy.com/mppt-calculator)

For example, let us suppose these are the specs of your panels:

![EckDaten](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/a0867b2f-3f86-4bad-912b-5010199eea87)

entering the key values into the MPPT-Calulator and selecting max/min outside temperature as well as the combination of series/parallel panels as below:

![3S2P 01](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/41be39da-ba82-485a-ac77-2e7b79d2bf76)

Will result to this answer(s): 
* At a temperature of minus 20 C, your 3 series/2 parallel configuration will achieve max 140V (within the limit of a Victron MPPT 150)
* At a temperature of plus 65 C (your panel temperature in summer) the same configuration will achieve max 88,2V
* The max delivered power A will be 35A (limit of MPPT 150/35) and the power delivered by your 3 series/2 parallel configuration will be upto 123% percent higher than the 35A limit of the MPPT 150/35 (which is acceptable)

![3S2P 02](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/012d98df-8cb1-4357-86e1-3343b8647fad)

and this is the yield to expect 

![Yield](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/b63ba9de-a998-422b-ac58-b351ce38ad31)


You can change the parameters yourself using the link to the above example:

[Simulation Example](https://mppt.victronenergy.com#djU7U0NDMDIwMDM1MDAwO2V5SnplWE4wWlcwaU9qUTRMQ0ppWVhSMFpYSjVJam8xTkgwPTtleUpzWVhRaU9qVXdMamN6TnpRekxDSnNibWNpT2pjdU1EazRNakEyT0N3aWJtRnRaU0k2SWtKdmJtNHNJRWRsY20xaGJua2lmUT09O2V5Sm1aV0YwZFhKbGN5STZXMTBzSW5SbGNtMXBibUZzSWpwMGNuVmxMQ0poYkd4dmQwOTJaWEp6YVhwbFpDSTZkSEoxWlgwPTtXM3NpYlc5a2RXeGxJanA3SW5SNWNHVWlPaUpqZFhOMGIyMGlMQ0poY25ScFkyeGxUblZ0WW1WeUlqcHVkV3hzTENKcFRYQndJam94TVM0NE5Dd2lhVlJsYlhCRGIyVm1aaUk2TUM0d05EZ3NJbWx6WXlJNk1USXVOREVzSW0xaGJuVm1ZV04wZFhKbGNpSTZJaUlzSW5CdmQyVnlJam8wTVRBc0luWk5jSEFpT2pNMExqWXNJblpVWlcxd1EyOWxabVlpT2kwd0xqSTNMQ0oyYjJNaU9qUXhMallzSW1sa0lqcHVkV3hzZlN3aVkzVnpkRzl0VFc5a2RXeGxJanB1ZFd4c0xDSnpaWEpwWlhNaU9qTXNJbkJoY21Gc2JHVnNJam95TENKaVlYUjBaWEo1Um14dllYUldiMngwWVdkbElqbzFOQ3dpYldsdVZHVnRjR1Z5WVhSMWNtVWlPaTB5TUN3aWJXRjRWR1Z0Y0dWeVlYUjFjbVVpT2pZMUxDSjJiMngwWVdkbElqb3lOQ3dpWTJGaWJHVk1aVzVuZEdnaU9qRTFMQ0pqWVdKc1pVTnliM056VTJWamRHbHZiaUk2Tm4xZA==)



