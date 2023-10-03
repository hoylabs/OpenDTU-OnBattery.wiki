To protect your ESP32 input, you should use an isolated level shifter 
[[Wiring Methods-safest-most-preferred](https://github.com/helgeerbe/OpenDTU-OnBattery/wiki/VE.Direct-Interface#wiring-methods)])

Die "galvanische Trennung" **ADUM1201** zwischen ESP32 und Victron zu installieren ist die bessere Loesung, weil falls eine Sicherung die Erde/Masse des PV-Systems trennt, dann sucht der Victron die "andere verfuegbare Masse" und die wird die deines Ve.Direkt sein.
https://youtu.be/slAlCC5aIq4?t=310





