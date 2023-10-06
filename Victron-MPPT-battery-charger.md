
[[Victron MPTT charger Tipps](https://github.com/helgeerbe/OpenDTU-OnBattery/wiki/Victron-MPPT-Tipps)])

To protect your ESP32 input, you should use an isolated level shifter 
[[Wiring Methods-safest-most-preferred](https://github.com/helgeerbe/OpenDTU-OnBattery/wiki/VE.Direct-Interface#wiring-methods)])

Die "galvanische Trennung" **ADUM1201** zwischen ESP32 und Victron zu installieren ist die bessere Loesung, weil falls eine Sicherung die Erde/Masse des PV-Systems trennt, dann sucht der Victron die "andere verfuegbare Masse" und die wird die deines Ve.Direkt sein.
https://youtu.be/slAlCC5aIq4?t=310


---------------------------------
### Bulk - Absortion - Floating
![Bulk Absorption Float](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/ea0c71fd-b4ff-47a6-98f6-251ef9dded81)

[schlimmchen](https://github.com/schlimmchen) commented [last week](https://github.com/helgeerbe/OpenDTU-OnBattery/issues/470#issuecomment-1741877783)

Im **Bulk** Zustand gibt die Batterie die Spannung vor, die den Strom "schluckt". 

Der Laderegler wechselt von "Alles reinpumpen was geht" (**Bulk**) zu "Regle auf eine feste Spannung" (**Absorption**). 

Im **Absorption** Zustand stellt sich der Strom von selbst ein, weil die Spannung fest ist. 

Wenn der Strom dann klein geworden ist, geht es in den Zustand **Floating**. Dazu muss der Laderegler nichts über die Batterie wissen außer der Zielspannung.






