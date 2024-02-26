Alle Hoymiles Eingänge sollten mit der Batterie verbunden sein und **gleiche Kabellängen haben**. Der Grund hierfür liegt in der gemeinsamen internen Masse (DCminus). Ganz grundsätzlich stellen unterschiedliche Kabellängen einen unterschiedlichen Widerstand für den Strom dar und Strom wird, entsprechend dem Ohmschen Gesetz, sich dann nicht gleichmäßig verteilen. Es gibt zwei verschiedene Gründe die Leitungslängen gleich zu halten:

## Wechselrichter mit mehreren Eingängen pro MPPT 

Bei einem Wechselrichter mit mehreren Eingängen pro MPPT fließt der Strom über zwei Messshunts die dazu dienen das Leistungsteil zu regeln. Diese Messung funktioniert nur bis ca. 11A zuverlässig. Bei unterschiedlichen Leitungslängen besteht die Gefahr das der Strom über einen Shunt den Schwellwert von 11A erreicht bei dem eine Regelung nicht mehr gewährleistet ist.

## Wechselrichter mit mehreren MPPTs

Bei Wechselrichtern mit mehreren MPPTs besteht eine interne Masseverbindung über die Strom zwischen den einzelnen Leistungsteilen fließen kann. Dies führt dazu das die einzelnen Leistungsteile nicht genau den "ihnen zugehörigen" Strom messen was zu Fehlern führen kann. Details sind hier beschrieben: 
https://github.com/helgeerbe/OpenDTU-OnBattery/wiki/HOYMILES

Konkret bedeutet dies dass **alle DC- Kabel die gleiche Länge haben sollen**. 

Genauso,** sollen alle DC+ Kabel die gleiche Länge haben** wobei hier unklarer ist ob das einen Einfluss hat.

Auch zu empfehlen, man sollte für die Masseleitungen (DC-) zwischen Batterie und Inverter keine einzelnen Sicherungen oder Trennschalter verbauen. Also wenn .... dann erst alle Leitungen zusammenführen und dann eine Sicherung und/oder Trennschalter.
