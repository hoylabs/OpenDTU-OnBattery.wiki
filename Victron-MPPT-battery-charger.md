to protect your ESP input, youR should use an isolated level shifter 
[[Wiring Methods-safest-most-preferred](https://github.com/helgeerbe/OpenDTU-OnBattery/wiki/VE.Direct-Interface#wiring-methods)])

Die "galvanische Trennung" **ADUM1201** zwischen ESP32 und Victron zu installieren ist die bessere Loesung, weil falls eine Sicherung die Erde/Masse des PV-Systems trennt, dann sucht der Victron die "andere verfuegbare Masse" und die wird die deines Ve.Direkt sein.
https://youtu.be/slAlCC5aIq4?t=310

## Examples
https://github.com/helgeerbe/OpenDTU-OnBattery/discussions/360#discussioncomment-6739400
![ADUM1201 Explanations Wiring](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/6f411398-73f1-4e28-a180-2e89a13be8e1)



