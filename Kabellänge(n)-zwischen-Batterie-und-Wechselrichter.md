Alle Hoymiles Eingänge sollten mit der Batterie angeschlossen sein und gleiche Kabellängen haben. Der Grund hierfür liegt in der gemeinsamen internen Masse (DCminus). Ganz grundsätzlich stellen unterschiedliche Kabellängen einen unterschiedlichen Widerstand für den Strom dar und Strom wird, entsprechend dem Ohmschen Gesetz, sich dann nicht gleichmäßig verteilen. Es gibt zwei verschiedene Gründe die Leitungslängen gleich zu halten:

## Wechselrichter mit mehreren Eingängen pro MPPT 

Bei einem Wechselrichter mit mehreren Eingängen pro MPPT fließt der Strom über zwei Messshunts die dazu dienen das Leistungsteil zu regeln. Diese Messung funktioniert nur bis ca. 11A zuverlässig. Bei unterschiedlichen Leitungslängen besteht die Gefahr das der Strom über einen Shunt den Schwellwert von 11A erreicht bei dem eine Regelung nicht mehr gewährleistet ist.

## Wechselrichter mit mehreren MPPTs

Bei Wechselrichtern mit mehreren MPPTs besteht eine interne Masseverbindung über die Strom zwischen den einzelnen Leistungsteilen fließen kann. Dies führt dazu das die einzelnen Leistungsteile nicht genau den "ihnen zugehörigen" Strom messen was zu Fehlern führen kann. Details sind hier beschrieben: 
https://github.com/helgeerbe/OpenDTU-OnBattery/wiki/HOYMILES

Alter Text:

Bedeutet dies:

* "Alle DC+ Kabel" sollen die gleiche Länge haben?
oder
* "Alle DC- Kabel" sollen die gleiche Länge haben?
oder
* "Alle DC+ & DC- Kabel" sollen die gleiche Länge haben?

SW-Niko und spcqike haben ein paar Erklärungen für uns:

Als erstes: Unterschiedliche Längen = unterschiedliche Verluste. 

Daher ist es sinnvoll, dass alle DC- Kabel die gleiche Länge haben sollen. Genauso, sollen alle DC+ Kabel die gleiche Länge haben.

Aber es gibt ein viel wichtiger Grund, warum die Kabel Länge bei DC- gleich sein soll:

###  Die gemeinsame interne Masse (DCminus) der Eingänge bei einem Hoymiles ist das Problem

Wenn (falls) die DCminus Eingänge der Hoymiles intern verbunden sind, dann fließt der Rückstrom zur Batterie bevorzugt über die niederohmige Verbindung. 

Oder anders ausgedrückt in einer Rückleitung fließt mehr Strom als in der anderen Rückleitung.

Das könnte zu einer Überlastung der internen Leiterbahnen oder der Externen Kabel führen.

![Capture](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/a38bbd0d-e91c-4757-8aa1-dbda38214db8)

In einem Fehlerfall (Untere Leitung hochohmig oder unterbrochen könnte der gesamte Rückstrom über eine Leitung fließen. 

Das wird die externe Leitung verkraften aber ob das auch die interne Verbindung schafft ist fraglich.

Mehr oder weniger, das ist der Grund, warum eine galvanische Trennung für die Masse des VE.Direkt Kabels so wichtig ist [level shifter - optocoupler](https://github.com/helgeerbe/OpenDTU-OnBattery/wiki/Victron-MPPT-Tipps#level-shifter---optocoupler)

Eine schnelle Überprüfung an einem HMS-2000 ergab, dass alle DC-Leitungen intern verbunden sind. Kein Problem bei galvanisch getrennten Stromquellen (= Solarzellen), aber wenn alle Eingänge mit einer Quelle (= Batterie) verbunden sind .... Ja!!!!

Zusammenfassung: Besser gleich lange DC- Kabel 👍

### Die Länge der DC+ (DCplus) Kabel gibt weniger Anlass zur Sorge
Höchstwahrscheinlich sind Unterschiede in der Länge der DC+-Kabel weniger bedenklich, da der elektronische Begrenzer des Hoymiles genügend Schutz bieten sollte
