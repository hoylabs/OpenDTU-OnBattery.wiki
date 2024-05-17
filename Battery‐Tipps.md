### The 20%-80% SOC myth for LiFePO4 Batteries

Since we are all experimenting with the DPL SOC percentages, this may be interesting:

The 20%-80% SOC myth for LiFePO4 Batteries 
https://www.youtube.com/watch?v=DQeUYJoTpzg

***
### The maximum charge and discharge current is limited to 25A, but the Pylontech data sheet tells me the maximum is 100A
The maximum current is limited to keep the battery healthy and reach the 10 year guarantee. 

**US2000C: **Charge/Discharge Current: 25 A (recommend), 50 A max
In off-grid, the inverter can draw more than the 25A limit to run the loads, **make sure you have sufficient batteries installed to keep the load per battery around this limit.**

So, if you want to keep the 10year warranty of your Pylontech Battery, with one battery you should not exceed 25A x 48V = 1200W with 96% Efficiency = 1152W Limit of your inverter 😇

With two Pylontech batteries, you should not exceed 2 x 25A x 48V = 2400W with 96% Efficiency = 2304W Limit of your inverter 😇

and so forth....

Accordingly,

US3000C: Charge/Discharge Current: 37 A (recommend), 74 A max

US5000C: Charge/Discharge Current: 50 A (recommend), 100 A max

### Useful comments about Pylontech Batteries
The maximum charge voltage of 53.5V (15 cells) and the maximum peak current of the system must not be exceeded. 

At 54.0V the overvoltage protection is triggered and at 44.5V the undervoltage protection. 

Deep discharging or overcharging can lead to cell imbalance and subsequent balancing (1-2A charging current) can take several days.

To ensure that the battery system is optimally charged and discharged, a communication (RS485 or CAN) with the charger/inverter is recommended.

The **charging voltage should not be set above 52.5V without RS485 or CAN communication**.

More Details under: https://www.victronenergy.com/live/battery_compatibility:pylontech_phantom
(especially 9. FAQ and Known Issues, My system only charges the battery to 52.4V )


![00 Spannungen der Pylontech US-Serie](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/59069f2a-e0a9-4fde-aea7-b85c72d9cb6f)

### Gobel Power 280Ah 15kWh Battery

Feedback from a user who tested a GOBEL GP-SR1-RV150 Battery (2022 model) is that the CANBus (in DEYE Configuration) is working with OpenDTUonBAttery.


### Cell Voltage
I know it is boring but, it is invaluable: spcqike's comments about 12V, 24V, 25V, 48V, 51V batteries and battery Lead vs LiFePo4 cells:

> [spcqike](https://github.com/spcqike)
[on Jun 1](https://github.com/helgeerbe/OpenDTU-OnBattery/discussions/244#discussioncomment-6065022)
>
> **A single Lead cell** has a nominal voltage of 2V, but can have a real voltage of 1.75V to 2.4V, depending on its charge state. That said,
> 
> - a 12V battery can have 10.5V to 14.4V (as it has 6 cells)
> - a 24V battery has 12 cells and 
> - a 48V battery has 24 cells, giving a total of 42V-57.6V, depending on its charging state.
>
> **A single LiFePo4 cell** has a nominal voltage of 3.2V, a minimal voltage of 3V and a maximum voltage of 3.4-3.45V. 
>
> - So you need either 4, 8, 15 or 16 cells to get a 12.8/25.6/48/51.2V battery. 
> - In case of 16 cells you get a voltage range from 48V-55.2V with a nominal voltage of your mentioned 51.2V.
> - So, _**a „51.2V“ lifepo has a lower (maximum) voltage than a 48V lead acid battery.**_ 
> **And in terms of 12/24/48V, it’s a 48V battery. Not a 51.2V one.**

***

### 12V, 24V or, 48V Battery?
**The HOYMILES requires min 22V to start working** (Anlaufspannung)
then it works until Voltage drops below 16V (Betriebsspannungsbereich)
![](https://user-images.githubusercontent.com/129660360/241055695-cfda26dc-9230-47f6-b3be-7c358d915d28.JPG)
![HO_HMT-22506T Ampere](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/599a50cc-0ea9-4d7c-91bc-054ac6d8cca3)
![HMS Amperes](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/0011b31f-3dca-4838-b298-fb88a2b07576)

**The HOYMILES has poor performance at 24V**
The higher the production (above 500Watt), the worst is the performance of the Hoymiles at 24V.
You can only notice this by monitoring the Amperes the 24V battery delivers.

Thus, the above leave the 48V as the only sensible option (for significant power generation e.g. above 300W)
A very lengthy (german) discussion about this is here: [Nach 6 Monaten Trial & Learnings - Meine 51,2V / 100Ah / HM-1500 onBattery Anlage](https://github.com/helgeerbe/OpenDTU-OnBattery/discussions/352)

***

### How many "dark hours" does a day have?
The shortest night has approx. 6,5 hours with no light, ca 22:30h -   5:00h.

The longest night has approx. 15,5 hours with no light, ca 17:00h - 8:30h. 

You can calculate the "average" hours with no light:
6,5 hrs + 15,5 hrs = 22 hrs / 2 = 11 hours on average day

...which is of limited use.
A better average is the monthly one:

![NachtStunden](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/74bcc340-e837-4209-a80c-83622f3d966f)


***

### Should you use 100% percent of your battery capacity each time?
Apparently you should not! Opinions differ on how much you should use. You should form your own opinion on this (and read the manual of your battery).

Nevertheless, all say that you should not drain your battery down to zero 0 % percent and that you should avoid charging it to 100% percent.

OpenDTUonBattery can master both situations (under and over charging).

Remember that your battery provides power to a HOYMILES, which also has an efficiency rating, let's say 96% percent.

Below table gives an example of a 4,8kWh (48V, 100Ah) battery that should not be drained below 15% and not charged above 95%
It gives you the available battery capacity and shows how many Watt p. hour your Hoymiles would be able to deliver during the night hours:

![Capacity+MAx W p  Hrs](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/c7537791-ff4e-44c5-a241-e820439e0525)

***

### What size battery do you need to cover the night hours?

Easy answer and difficult at the same time.
Let's suppose you have a base consumption (Grundlast) of 160W per hour at night:
![Est Battery size for 160W p HRS - Copy](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/e1fe452b-c866-40b1-a3ee-0c91d0574d4d)

Then, even during the long winter nights, you only need a 2,4kWh battery! Right?

Not quite!

- **First**, the above calculation is based on using 100% of the battery. But as we explained earlier, it is not recommended to use 100% of your battery's capacity. The examples above showed us discharging the battery up to 10% percent and charging it up to 95% percent thus, 85% percent of the total battery capacity is only being used. Below is the battery size needed if you only use 85% of the total battery capacity:
![Est Battery size for 160W p HRS - Copy (2)](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/43caeaa9-5f69-4dbf-ba6f-b9b14a58c65a)

- **Second**, 160W per hour maybe the case during night time (when you are sleeping). During the long winter nights though, you will probably be at home watching TV or cooking during the some night hours so, the consumption will probably be much higher (at least for some hours).

***

### How much power do I need to charge my battery?

Keep in mind, during the day you need solar power to cover your daily needs AND charge the battery.
Also, the charging process has some losses. If we take for example a 90% efficiency of the charging system, then the table below shows how much energy we need to send to the battery:
![How much charging required2](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/19bc52b4-c5c5-4f4b-9e82-c8f201d696dd)

(The number of hours with **sufficient** light for your PV Panels is **lower** than the number of daylight hours shown on the table)


### Pre-charge before connecting the battery

(I park this comment here before it gets lost...)

If you have a battery that does not have a "Soft-Start" function, it is important ot know this:

> If the BMS cuts the connection to protect the battery, e.g., because of overcharging, you will need to pre-charge, unless your charge controller is still alive and outputs a respective voltage/current to feed the inverter.
> This is a tricky problem. The consensus is to avoid BMS intervention (for a couple of reasons) whenever possible.
> I had the BMS reconnect the battery after some problem went away by itself, and the fuse blew. Not ideal.

>Note that you must remove the resistor after pre-charging the capacitors.
After a disconnect, I use a fuse/switch to connect the inverter to the battery with a resistor (~1Ohm) in series. Pre-charging does not take long (give it two seconds). I then enable another fuse/switch, which establishes the direct connection. The pre-charge-switch must be disconnected afterwards.

### Why Pre-charging is so important

rs3hc made some testing and shared his thoughts 

(to be translated into English soon)

Wir sind uns einig, das Problem beim direkten Verbinden des Akkus ist der hohe Ladestrom der Elkos.
Dieser resultiert aus dem "Innenwiderstand" des Hoymiles, der Kabelverbindung und dem Innenwiderstand der Batterie.

Das einzige was wir halbwegs kennen ist der Kabelwiderstand und der der Batterie.

Eine ordentliche AGM Batterie hat einen Innenwiderstand von 10-30 mOhm. (0,03 Ohm fürs bessere Rechnen)
bei 4 Akkus (48V) hast du 120 mOhm (0,12 Ohm)
Bei einem 48V System und voll geladenen Akkus hast du eine Spannung ca 54-56 V.

Jetzt gehen wir mal einem vernünftigen aber kurzen Leitungsweg aus.
**2m am Plus und 2m am Minus mit gutem 6 qmm.**
Da hast du einen **Leitungswiderstand von nur 11,3 mOhm (0,0113 Ohm).**



Den Widerstand vom Lasttrenner oder Sicherung lasse ich jetzt mal gekonnt bei Seite :D .

Das heist, abseits vom Hoymiles haben wir rechnerisch den 54V nur 0,1313 Ohm entgegenzusetzen.

Hier kommen wir zu einem Kurzschlussstrom von 426,5 A !!

**Ich bin mal zu meinem HMS-600-2T gewandert und habe mal die Elkos gemessen --> 11,85 mF**

![01](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/4cdd5ef7-1555-475f-93ba-cd171edb84ca)

Dann habe ich mal den Widerstand eines PV-Eingangs gemessen.
Der Wiederstand steigt mit der Aufladung des Elkos und der Versorgung der Steuerelektronik dahinter.

Den ersten Messwert hatte ich nach ca 0,5s mit 28,54 Ohm und nach einer Sekunde schon über 150 Ohm und nach 3 Sekunden über 380 Ohm.

`Hier muss man aber die Trägheit der Messtechnik mit einbeziehen und das, obwohl ich die Range schon vorgewählt hatte.`

Ich bin mir sicher, dass der Anfangswiderstand um einiges geringer sein wird.
In den ersten Nano/Milli-Sekunden ist der Widerstand faktisch nahe Null.

Daher denke ich dass der Anfängliche Ladestrom locker über 100A liegen dürfte, dass ich aber ohne Hochstromzange mit Inrush-Messung nicht nachweisen kann.

Das Video dazu habe ich hier in Drive hochgeladen ([Link](https://drive.google.com/file/d/1EhoR98hbUwEHZnEwWGZFv9qPDwi8WLz7/view?usp=sharing))

https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/82733731-b152-4445-9a99-754b6b0f0652

Ich habe im Netz noch ein paar Fotos vom Innenleben samt Elkos des HM-800 gefunden.

![02](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/51876314-fae0-45d3-af7f-e4cb732a237a)

Beim 800er sind je Eingang 4x 2.700 uF für 63V, ergeben 10.800 uF
Das deckt sich mit dem gemessenen und dem +-20% Rating.

Auf den Fotos sieht man schön, dass nach den Lötstellen der String-Eingänge direkt die Elkos kommen.

Ich denke da ist viel Glück dabei, wenn man die Batterie ohne Vorladung zuschaltet.

Auf jeden Fall geht es sehr auf die Haltbarkeit der Elkos.

**Fazit**
Bei AGM Akkus würde ich wie folgt vorgehen:
- Den WR an den Victron MPPT schalten.
- Die PV Strings am Victrom MPPT zuschalten.
- Jetzt fährt der MTTP hoch und startet sanft den WR.
- Bitte in der App des Victron SmartSolar MPPT prüfen welche Systemspannung eingestellt ist!!!
- nun die Batterie zuschalten

Note: If you have a battery that has a "Soft-Start" function, you do not need to do the above

***
