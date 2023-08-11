to protect your ESP input, yout should use an isolated level shifter 
[#360](https://github.com/helgeerbe/OpenDTU-OnBattery/discussions/360#discussioncomment-6700622)

Victron 5V --> V2-----V1 <-- ESP 3.3V

Victron TXO --> A1---- AO <-- RX PIN des ESP

Victron GND -->G2----G1 <-- GND des ESP


