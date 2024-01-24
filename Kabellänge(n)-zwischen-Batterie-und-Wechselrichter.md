Alle Hoymiles Eingänge sollten mit der Batterie angeschlossen sein

Bedeutet dies:

* "Alle DC+ Kabel" sollen die gleiche Länge haben?
oder
* "Alle DC- Kabel" sollen die gleiche Länge haben?
oder
* "Alle DC+ & DC- Kabel" sollen die gleiche Länge haben?

SW-Niko hat ein paar Erklärungen für uns:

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
