Note: This page has not yet been updated with the new settings as of Firmware Version 2024.03.23 Please have a look first at https://github.com/helgeerbe/OpenDTU-OnBattery/wiki/Dynamic-Power-Limiter


![image](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/9ef810f4-67c5-45d8-8db6-668a9b770c3b)

Als erstes, aktivieren Sie den Dynamic Power Limiter, und Solar Pass-through.

**Strategie zur Batterieentleerung:** Leeren, wenn voll
(mehr über Strategie zur Batterieentleerung finden Sie unter [Dynamic Power Limiter ‐ Solar Passthrough](https://github.com/helgeerbe/OpenDTU-OnBattery/wiki/Dynamic-Power-Limiter-%E2%80%90-Solar%E2%80%90Passthrough))

**Wechselrichter ID:** Der Wechselrichter an dem die Batterie hängt. Haben Sie nur einen Wechselrichter, dann hat dieser die ID 00.

**Kanal ID:** Wählen Sie den Eingang, an dem die Batterie hängt.

**Angestrebter Netzbezug:** Wieviel Watt Strom darf vom Netz gebraucht werden? Mit minus-30 wie hier zum Beispiel, wird Ihr Wechselrichter versuchen bis zu 30Watt ins Stromnetz einzuspeisen (das z.Zeit gesetzlich erlaubte Limit ist 600W heute).

**Hysterese für den angestrebten Netzbezug:** Die OpenDTUonBattery überprüft regelmäßig die Stromverbrauchsdaten vom Stromzähler und gegebenenfalls passt die Stromproduktion ein. Mit dieser Zahl (25W) wird die OpenDTUonBattery Änderungen von bis zu minus-25W bis +25Watt vom „Angestrebter Netzbezug“ (hier minus-30W) dulden, bevor sie anfängt die Leistung des Wechselrichters anzupassen. Also zwischen -55W (-30-25) und -5W (-30+25) wird keine Anpassung des Wechselrichters gemacht.

**Unteres Leistungslimit:** Mindestens 10W wird der Wechselrichter auf jedem Fall produzieren, eine Zahl zwischen 30W und 50W ist empfehlenswert.

**Oberes Leistungslimit:** Das ist da maximale Limit der Stromerzeugung, die der Wechselrichter produzieren sollte. Heute ist gesetzlich Vorgeschrieben das Limit von 600W nicht zu überschreiten. Wenn zukünftig das Limit sich auch 800W erhöhen wird, sollten Sie diese Zahl auf 800 erhöhen.

![image](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/2c8f23b4-e59e-4048-b0c2-b3eae08426b8)

SOC = Ladezustand (State Of Charge)

**Akku SOC – Start/Stop:** Hat Ihre Batterie ein CANBus Interface angeschlossen (und aktiviert) an die OpenDTU, geben Sie den Ladestand % der Batterie ein, ab dem der Wechselrichter anfangen zu produzieren wird, bzw. aufhoeren. 

**Akku SOC - Start solar passthrough:** 90% oder 95% ist empfehlenswert = Erreicht der Ladestand der Batterie diesen Wert, danach wird die gesamte Leistung des VICTRON ins Stromnetz eingespeist. Dadurch wird ein „Überladen“ der Batterie vermieden.


_Falls die Batterie innerhalb der letzten Minute keine SOC Werte geschickt hat, werden als Fallback-Option die Spannungseinstellungen verwendet:_

Die Spannungswerte der Batterie, geben Info über den Ladestand der Batterie.
Haben Sie eine hochwertige LiFePo4 Batterie, dann sollten Sie den Unterschied zwischen Blei- und LiFePo4-Batterien kennen:

Batterien sind aus einzelnen Zellen gebaut. 
Eine einzelne Bleizelle hat eine Nennspannung von 2 V, kann aber je nach Ladezustand eine tatsächliche Spannung von 1,75 V bis 2,4 V haben. Das bedeutet, dass 
- eine 12-V-Batterie 10,5 V bis 14,4 V haben kann (da sie 6 Zellen hat), eine 24-V-Batterie hat 12, 
- eine 48-V-Batterie hat 24 Zellen, was je nach Ladezustand, eine Spannung von 42 V bis 57,6 V ergibt.
Eine einzelne LiFePo4-Zelle hat eine Nennspannung von 3,2 V, eine Mindestspannung von 3 V und eine Höchstspannung von 3,4-3,45 V. 
Sie benötigen also entweder 4, 8 oder 16 Zellen, um eine 12/24/48V-Batterie zu erhalten. 
Bei 16 Zellen ergibt sich je nach Ladezustand, eine Gesamtspannung von 48 V bis 55,2 V. 
Eine "48V/51V" LiFePo Batterie hat also eine niedrigere Maximale Spannung als eine 48V-Blei-Säure-Batterie, sowie einen kleineren Spanungsbereich (48-55,2V vs 42-57,6V) als eine Blei Batterie. 

_Sie müssen das Handbuch Ihrer Batterie lesen, um den Ladestand Ihrer Batterie auf Basis der Spannung zu finden, damit Sie die korrekte Werte unten eingeben können:_

![image](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/d3905d2a-85cd-4a17-9103-6eff0a76a5c7)

**DC Spannung – Start/Stop:** Geben Sie die Spannung ein, die laut Batterie Handbuch den gleichen Ladestand von Akku SOC – Start/Stop bedeutet (in diesem Beispiel, für unsere Batterie, 52,8V sind ein Ladestand von 75%, sowie 51,5V sind Ladestand von 20%).

**DC Spannung - Start solar passthrough:** gleich wie oben, Akku SOC - Start solar passthrough (53,2V sind 90%)

**DC Spannung - Stop solar passthrough:** Geben Sie eine Zahl sie leicht niedriger als der DC Spannung - Start solar passthrough ist.

**DC Spannung - Lastkorrekturfaktor:** 0,0013 ist besser. Wenn Leistung von der Batterie abgegeben wird, bricht normalerweise die Spannung etwas ein. Damit nicht vorzeitig der Wechselrichter ausgeschaltet wird sobald der "Stop"-Schwellenwert erreicht wird, wird der hier angegebene Korrekturfaktor mit einberechnet. 

![image](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/74dc1386-b569-4214-9057-7979a9667123)

Mit Neustart einmal täglich, können Sie die „Tagesertrag“ Werte wieder auf Null setzen.
Ein Neustart braucht man nur bei einer Batterie, ohne geht der Wechselrichter Nachts so oder so aus.
im Gegenteil: Man kann um Mitternacht keinen Neustartbefehl senden/ausführen, da der Wechselrichter nicht an ist.

