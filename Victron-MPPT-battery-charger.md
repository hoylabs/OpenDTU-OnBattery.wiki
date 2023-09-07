to protect your ESP input, yout should use an isolated level shifter 
[#360](https://github.com/helgeerbe/OpenDTU-OnBattery/discussions/360#discussioncomment-6700622)

Victron 5V --> V2-----V1 <-- ESP 3.3V

Victron TXO --> A1---- AO <-- RX PIN des ESP

Victron GND -->G2----G1 <-- GND des ESP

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
![ADUM1201 Explanations Wiring](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/6f411398-73f1-4e28-a180-2e89a13be8e1)



