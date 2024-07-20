# Introduction

The dynamic power limiter is responsible for automatic inverter power limit adjustment. It will take the power meter (i.e. currently consumed power), the solar power, and the battery charge state into account. The inverter is steered such that the currently consumed power (as provided by the power meter) is compensated for as good as possible.

## Definitions

* Battery _charge_ cycle: A battery charge cycle is started when the battery SoC or voltage falls below the respective stop threshold. The charge cycle completes when the battery SoC or voltage reaches the respective start threshold.
* Battery _discharge_ cycle: The battery is or was charged to or beyond the start threshold. The discharge cycle ends when the battery SoC or voltage reaches the respective stop threshold.

Note: After a reboot the battery is assumed to be in a charge cycle unless the SoC or voltage is found to be above the respective start threshold.

# Settings

A screenshot (in German) is at the end of this page, followed by an English/German description of the settings. 

### (Full) Solar Passthrough

See [separate Wiki page](https://github.com/helgeerbe/OpenDTU-OnBattery/wiki/Dynamic-Power-Limiter-%E2%80%90-Solar%E2%80%90Passthrough).

### Zero feed throttle (Nulleinspeisung)

Enable the DPL and set the "Target Grid Consumption" to a value close to zero.

Without a battery in your system, enable the switch "Inverter is powered by solar modules" in the DPL settings:

![image](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/3578416/3b5bafc8-cf9e-41dd-80cb-522dcd447b71)

Other DPL settings (those that are still presented when this switch is enabled), apply to all systems.

# Voltage Measurements

The DPL will measure the battery voltage at different locations in the system, if possible. It will use the following measurement sources in the order presented:

1. BMS
2. Victron charge controller battery output
3. Inverter input

# HomeAssistant Toggle Switch

You can activate/deactivate the Dynamic Power Limiter by writing a value ("0", "1" or "2") from your Home Automation System using MQTT.
Read the complete information and details at [MQTT power-limiter-topics](https://github.com/helgeerbe/OpenDTU-OnBattery/wiki/MQTT#power-limiter-topics).

This toggle is auto-discoverable using Releases more recent than 2024-03-17.

# How does the Hoymiles Inverter handle the calculated Power Limit
Used to be part of the Q&A but we feel it deserves a more prominent position. We often see discussions in the forum where people are ready to experiment with a variaty of hardware combinations.   <br/>
Is it possible to have 2 solar panels directly on the HOYMILES and connect the other 2 inputs to the 48v battery system?<br/>
No, combinations are not supported. For example, a 4 Input, two MPPT version like the HM-1500, the HOYMILES in this setup will only "coincidentally" cover your household consumption exactly when the solar panels can provide enough power. <br/>
At night however, this will not work **because only about 50% of the power limit can be reached (two inputs out of four are used)**<br/>
The set limit to the HOYMILES applies to the sum of all MPPTs (i.e. all inputs). <br/>
This means is, on a four input system with two MPPTs, any given limit will be split equally among two MPPTs.<br/>
e.g. a limit of 400W set, HOYMILES HM-1200/1500 will expect 200W from each of the two MPPTs. <br/>
Subsequently, at night when only one MPPT (two inputs) is connected to the battery, 400W/2=200W is delivered although the set limit is 400W.<br/>
The limit is then probably adjust itself and gradually/possibly(?) might still somehow get there, but honestly, we would strongly advise against it.<br/>
Keep in mind, above applies when you connect the two panels to one MPPT, and the battery to the other MPTT (HM-1500 has two MPTTs each handling two inputs).<br/>

Actually, OpenDTUonBattery is a bit more advanced: <br/>
It has an embeded algorithm trying to estimate the number of active inputs and "scale" the commands given to the inverter. <br/>
"Scaling" works **only for inverters which have one MPTT pro Input** (e.g. HM-800 and HMS-1600 models). <br/>
Inverters whose MPPTs control more than one Input (e.g. HM-1500 with two MPPTs for four Inputs) cannot be scaled for the time being.<br/>
- Prerequisite #1: The total power of the inverter is higher than the number of Inputs times 10. e.g. HM-800 (two MPPTs/two Inputs) 2x10=20W, HMS-1600 (four MPPTs/four Inputs) 4x10=40W
- Prerequisite #2: Only the Inputs that deliver more than 2W will be taken into account.<br/>
Based on the above conditions, OpenDTUonBattery will scale the limit appropriately.

# Dynamic Power Limiter Screenshot (Firmware 2024.06.03)
_(increase the Zoom Settings of your Internet Browser if you have difficulty to read the text on this picture)_
![DPL Firmware 2024 06 03 DE-EN](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/6c2834a0-18d6-46b4-93ac-069d3b7c4d30)

Activate the Dynamic Power Limiter first<br/>
Als erstes, aktivieren Sie den Dynamic Power Limiter

***

**Target Grid Consumption** How many watts of electricity may be used from the grid? With for example minus 30W (-30W), your inverter will try to feed up to 30 Watt to the grid (the current german legal limit is 800W today).<br/>
**Angestrebter Netzbezug:** Wieviel Watt Strom darf vom Netz gebraucht werden? Mit minus 30W (-30W) wie hier zum Beispiel, wird Ihr Wechselrichter versuchen bis zu 30 Watt ins Stromnetz einzuspeisen (das z.Zeit gesetzlich erlaubte Limit ist 800W heute).

***

**Hysteresis** The OpenDTUonBattery regularly checks the power consumption data from the electricity meter and adjusts the power production if necessary. With this number (25W), the OpenDTUonBattery will tolerate changes of up to minus-25W to +25Watt from the "Target grid Consumption" (here minus-30W) before it starts to adjust the power of the inverter. So between -55W (-30-25) and -5W (-30+25) no adjustment of the inverter is made.<br/>
**Hysterese für den angestrebten Netzbezug:** Die OpenDTUonBattery überprüft regelmäßig die Stromverbrauchsdaten vom Stromzähler und gegebenenfalls passt die Stromproduktion ein. Mit dieser Zahl (25W) wird die OpenDTUonBattery Änderungen von bis zu minus-25W bis +25Watt vom „Angestrebter Netzbezug“ (hier minus-30W) dulden, bevor sie anfängt die Leistung des Wechselrichters anzupassen. Also zwischen -55W (-30-25) und -5W (-30+25) wird keine Anpassung des Wechselrichters gemacht.

***

**Target Inverter** The inverter the Dynamic Power Limiter will control.<br/>
**Zu regelnder Wechselrichter** Der Wechselrichter an dem die Batterie hängt.

***

**Inverter is powered by solar modules** <br/>
a.If you have connected the inverter to a battery= This option must remain deactivated. <br/>
b.If you have no battery thus the inverter is connected to your solar panels= If you activate this option, the Dynamic Power Limiter will NOT DEACTIVATE the inverter when there is no electricity consumption; instead, the inverter will be set to the limit according to the settings of "Base Load" (see below).<br/>
**Wechselrichter wird von Solarmodulen gespeist** <br/>
a.Sie haben den Wechselrichter an eine Batterie angeschlossen= Diese Option muss ausgeschaltet bleiben.<br/>
b.Sie haben keine Batterie und der Wechselrichter ist an die Solarzellen angeschlossen= Diese Option kann aktiviert werden, daraufhin wird der dynamische Leistungsbegrenzer den Wechselrichter NICHT DEAKTIVIEREN wenn kein Stromverbrauch vorhanden ist; der Wechselrichter wird in diesem Fall gemäß den Einstellungen von "Grundlast" (siehe unten) eingestellt.

***

**Input used for voltage measurements** Depending on your inverter, you have one or up to six Inputs. Select here the Input the OpenDTUonBattery uses to take information from.<br/>
**Eingang für Spannungsmessungen** Wählen Sie den Eingang, an dem die Batterie hängt und von der OpenDTUonBattery benutzt wird um Informationen zu sammeln.

***
### Minimum Power Limit - Minimales Leistungslimit 
**Minimum Power Limit:** Only if it has to produce at least this value (10W in this example) the inverter will be enabled. 
Otherwise, the inverter will remain disabled (yellow color https://github.com/helgeerbe/OpenDTU-OnBattery/wiki/Farbe-des-Wechselrichterfensters ). <br/>
`CAUTION!: Too low values (eg 10W in this example) risk of "blocking" your inverter, thus requiring a restart.`<br/>
As a rule of thumb, calculate 12W for every MPPT your inverter has e.g. for HM-1500 (2 MPPT) the minimum should be 2x12 = 24W<br/>
`Important Update: Minimum Power Limit is transfered as percentage % to the inverter. For the HM-1500, 24W would mean 1,6% percent.`
`UNFORTUNATELY the Hoymiles accepts only the integer part of the relayed command: 1,6% percent becomes 1% = 15W! This is much less than the 24W we mentionned - there is risk your inverter may freeze and require restart!!!`<br/>
**SOLUTION:** Calculate the minimum value (number of MPPTS multiplied by 12W) your inverter must have, e.g. for the HM-1500, 2 MPPT x 12W = 24W.<br/>
Calculate what this value represent in percent for this inverter, e.g. for the HM-1500 24W divided by 1500W = 1,6% percent.<br/>
Round this percent to the next highest integer value, e.g. 1,6% should be 2% percent.<br/>
Calculate the Watt value based on the new percentage, e.g. 2% percent of the HM-1500 is 2% x 1500 = 30W.<br/>
Subsequently, enter 30W as Minimum Power Limit (instead of the 24W calculated initially).

**Minimales Leistungslimit:** Nur wenn er mindestens diesen Wert (in diesem Beispiel 10 W) erzeugen muss, wird der Wechselrichter aktiviert. Andernfalls bleibt der Wechselrichter deaktiviert (gelbe Farbe https://github.com/helgeerbe/OpenDTU-OnBattery/wiki/Farbe-des-Wechselrichterfensters )<br/>
`ACHTUNG! Bei zu niedrigen Werten (z.B. 10W in diesem Beispiel) besteht die Gefahr, dass Ihr Wechselrichter „blockiert“ und somit ein Neustart erforderlich wird.`<br/>
Als Faustregel gilt: Berechnen Sie 12W für jeden MPPT, den Ihr Wechselrichter hat, z.B. für HM-1500 (2 MPPT) sollte das Minimum 2x12 = 24W sein.<br/>
`Wichtiges Update: Die Mindestleistungsgrenze wird als Prozentsatz an den Wechselrichter weitergegeben. Für den HM-1500 würden 24W also 1,6% Prozent bedeuten.`
`LEIDER akzeptiert der Hoymiles nur den ganzzahligen Teil des übermittelten Befehls: Aus 1,6% Prozent wird 1% = 15W! Das ist viel weniger als die erwähnten 24W - es besteht die Gefahr, dass der Wechselrichter einfriert und neu gestartet werden muss!!!`<br/>
**LÖSUNG:** Berechnen Sie den Mindestwert (Anzahl der MPPTS multipliziert mit 12W), den Ihr Wechselrichter haben muss, z.B. für den HM-1500, 2 MPPT x 12W = 24W.<br/>
Berechnen Sie, was dieser Wert in Prozent für diesen Wechselrichter bedeutet, z.B. für den HM-1500 24W geteilt durch 1500W = 1,6% Prozent.<br/>
Runden Sie diesen Prozentsatz auf den nächsthöheren ganzzahligen Wert, z.B. 1,6 % sind 2 %.<br/>
Berechnen Sie den Wattwert auf der Grundlage des neuen Prozentsatzes, z.B. 2% Prozent des HM-1500 ist 2% x 1500 = 30W.<br/>
Geben Sie anschließend 30 W als Mindestleistungsgrenze ein (anstelle der ursprünglich berechneten 24 W).

***

**Base Load:** Used in case of no PowerMeter/lost connection to PowerMeter. It will set inverter production (if possible) to this limit.<br/>
**Grundlast:** Relevant beim Betrieb ohne oder beim Ausfall des Stromzaehlers. Solange es die sonstigen Bedienungen zulassen (insb. Batterieladung) wird dieses Limit am Wechselrichter eingestellt.
 
***

**Maximum Power limit:** This is the maximum limit of power generation that the inverter should produce. Today it is legally required in Germany not to exceed the limit of 600W. If the limit increases to 800W in the future, you should increase this figure to 800.<br/>
**Maximales Leistungslimit:** Das ist da maximale Limit der Stromerzeugung, die der Wechselrichter produzieren sollte. Heute ist gesetzlich Vorgeschrieben das Limit von 600W nicht zu überschreiten. Wenn zukünftig das Limit sich auch 800W erhöhen wird, sollten Sie diese Zahl auf 800 erhöhen.

***

**PowerMeter reading includes inverter output** Enable this option if the power meter reading is reduced by the inverter output. This is typically true. Under normal circumstances, it means the electricity produced by your inverter is measured by the Powermeter. Leave it Active, unless you know what you are doing: _ A probably common use case to DEACTIVATE is, that you don’t have access to your grid provider energy meter and/or you can’t install a Shelly or whatsoever. Like many people who live in an apartment. The power meter is locked up somewhere and you have to ask someone (Hausmeister) to get your reading. Every Anker or Zendur system can handle this situation. You have like 2-3 smart plugs in your flat, and your PV system matches just these few devices. In my previous flat I had to DEACTIVATE: I had my HM-600 on the 18.floor, I did not  have permanent access to my mains meter (this was somewhere in a locked area on the 18.floor) and I was not allowed to install a Shelly 3EM in my distribution box in my flat._<br/>
**Stromzählermessung beinhaltet Wechselrichterleistung** Aktivieren Sie diese Option, wenn der Messwert des Leistungsmessers durch die Wechselrichterleistung reduziert wird. Diese Option ist unter normalen Umständen aktiv, d.h. der von Ihrem Wechselrichter erzeugte Strom wird vom Powermeter gemessen (diese Option eröffnet viele interessante Möglichkeiten, die zu einem späteren Zeitpunkt näher erläutert werden). 

***

**Automatic Restart Time** With a restart once a day, you can reset the "daily yield" values to zero. A restart is only necessary if a battery is connected (the inverter never switches off), without a battery the inverter switches off at night either way.<br/>
**Uhrzeit für geplanten Neustart** Mit Neustart einmal täglich, können Sie die „Tagesertrag“ Werte wieder auf Null setzen.
Ein Neustart braucht man nur bei einer angeschlossene Batterie (der Wechselrichter geht nie aus), ohne Batterie geht der Wechselrichter Nachts so oder so aus.

***

**Solar-Passthrough** https://github.com/helgeerbe/OpenDTU-OnBattery/wiki/Dynamic-Power-Limiter-%E2%80%90-Solar%E2%80%90Passthrough

***

**Ignore Battery SoC** Enable this option if: you are not happy with the SOC% your BMS is reporting and you want to charge your battery based on the Voltage settings, you have no battery (of course) or, if your battery does not have a compatible interface (the **Battery Settings Interface** is deactivated). <br/>
**Batterie-SoC ignorieren** Aktivieren Sie diese Option, wenn: Sie mit dem SOC%, den Ihr BMS meldet, nicht zufrieden sind und Sie Ihre Batterie auf der Grundlage der Spannungseinstellungen laden möchten, Sie keine Batterie haben (natürlich) oder wenn Ihre Batterie keine kompatible Schnittstelle hat (die **Batterie Einstellungen Schnittstelle** ist deaktiviert)

***

**Start Threshold for Battery Discharging** enter the charge level % of the battery that defines the start of the DISCHARGING cycle (the inverter uses the battery) Read also https://github.com/helgeerbe/OpenDTU-OnBattery/wiki/Dynamic-Power-Limiter-%E2%80%90-Solar%E2%80%90Passthrough<br/>
**Batterienutzung Start-Schwellwert** Geben Sie den Ladezustand der Batterie in % ein, der den Beginn des Entladezyklus definiert (der Wechselrichter nutzt die Batterie). Lesen Sie auch  https://github.com/helgeerbe/OpenDTU-OnBattery/wiki/Dynamic-Power-Limiter-%E2%80%90-Solar%E2%80%90Passthrough

***

**Stop Threshold for Battery Discharging** enter the charge level % of the battery that defines the stop of the DISCHARGING cycle and start of the CHARGE cycle.<br/>
**Batterienutzung Stop-Schwellwert** Geben Sie den Ladezustand in % der Batterie ein, der das Ende des Entladezyklus und den Beginn des Ladezyklus bestimmt.    

***

**Full Solar-Passthrough Start Threshold**  90% or 95% is recommended, when the battery charge level reaches this value, the entire power of the VICTRON is fed into the mains. This prevents the battery from "overcharging". For a full explanation, as well as how to disable it, read https://github.com/helgeerbe/OpenDTU-OnBattery/wiki/Dynamic-Power-Limiter-%E2%80%90-Solar%E2%80%90Passthrough <br/>
**Full-Solar-Passthrough Start-Schwellwert:** 90% oder 95% ist empfehlenswert. Erreicht der Ladestand der Batterie diesen Wert, danach wird die gesamte Leistung des VICTRON ins Stromnetz eingespeist. Dadurch wird ein „Überladen“ der Batterie vermieden. Eine ausführliche Erklärung und wie man sie deaktiviert, finden Sie unter https://github.com/helgeerbe/OpenDTU-OnBattery/wiki/Dynamic-Power-Limiter-%E2%80%90-Solar%E2%80%90Passthrough 

**The battery SoC (State of Charge) values are only used if the battery communication interface reported SoC updates in the last minute. Otherwise the Battery Voltage Thresholds will be used as fallback:**

**Hinweis: Die Akku SoC (State of Charge) Werte werden nur benutzt, wenn die Batterie-Kommunikationsschnittstelle innerhalb der letzten Minute gültige Werte geschickt hat. Andernfalls werden als Fallback-Option die Batterie Spannungs-Schwellwerte verwendet:**

_You must read your battery manual to find the charge level of your battery based on the voltage so that you can enter the correct values below_ 

_Sie müssen das Handbuch Ihrer Batterie lesen, um den Ladestand Ihrer Batterie auf Basis der Spannung zu finden, damit Sie die korrekte Werte unten eingeben können_

***

**Start/Stop Threshold for Battery Discharging:** Enter the voltage which, according to the battery manual, means the same charge level of battery SOC - Start/Stop (in this example, for our battery, 51V is a charge level of 75%, and 46V is a charge level of 20%).<br/>
**Batterienutzung Start/Stop-Schwellwert:** Geben Sie die Spannung ein, die laut Batterie Handbuch den gleichen Ladestand von Akku SOC – Start/Stop bedeutet (in diesem Beispiel, für unsere Batterie, 51V sind ein Ladestand von 75%, sowie 46V sind Ladestand von 20%).

***

**Full Solar-Passthrough Start/Stop Threshold:** Same as above, Start Solar-Passthrough (52V is 90%) and Stop 51,5V (enter a number that is slightly lower than the Start Solar-Passthrough).<br/>
**Full-Solar-Passthrough Start/Stop-Schwellwert:** gleich wie oben, Start-Schwellwert (52V sind 90%) und Stop-Schwellwert 51,5V (geben Sie eine Zahl die leicht niedriger ist als der Start-Schwellwert.

***

**Load correction factor** 0,0013 is better. When the battery is discharged, its voltage drops. The voltage drop scales with the discharge current. In order to not stop the inverter too early (stop threshold), this load correction factor can be specified to calculate the battery voltage if it was idle. Corrected voltage = DC Voltage + (Current power * correction factor).<br/>
**Lastkorrekturfaktor:** 0,0013 ist besser.  Wenn Leistung von der Batterie abgegeben wird, bricht ihre Spannung etwas ein. Der Spannungseinbruch skaliert mit dem Entladestrom. Damit nicht vorzeitig der Wechselrichter ausgeschaltet wird sobald der Stop-Schwellenwert unterschritten wurde, wird der hier angegebene Korrekturfaktor mit einberechnet um die Spannung zu errechnen die der Akku in Ruhe hätte. Korrigierte Spannung = DC Spannung + (Aktuelle Leistung (W) * Korrekturfaktor). 
