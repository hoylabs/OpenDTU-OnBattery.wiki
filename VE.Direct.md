# ...

# Ve.Direct Cable
![VICTRON PINS2](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/9fe8c8a6-9754-4124-9a64-afd879566723)

Notwendige Verbindungen:
1. Victron TX an ESP32 RX
1. Victron Ground an ESP32 Ground
1. (die VICTRON RX an ESP32 TX Verbindung ist nicht notwendig)

Eine direkte Anbindung zwischen ESP32 und Victron funktioniert. 
Empfohlen wird aber einen "Levelshifter" **IIC I2C Logic Level Converter 5V 3.3V** (weil der Victron 5V hat), oder lieber eine "galvanische Trennung" **ADUM1201** zwischen ESP32 und Victron zu installieren.
Leztzeres (ADUM1201), weil falls eine Sicherung die Erde/Masse des PV-Systems trennt, dann sucht der Victron die "andere verfuegbare Masse" und die wird die deines Ve.Direkt sein.
https://youtu.be/slAlCC5aIq4?t=310

## Examples
https://github.com/helgeerbe/OpenDTU-OnBattery/discussions/360#discussioncomment-6739400
![000 Important Tip about ADUM1201 b](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/7da5024c-d15e-426f-a9f0-3860551ed65e)
