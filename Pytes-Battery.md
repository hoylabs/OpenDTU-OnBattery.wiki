
Since version [2024.08.18](https://github.com/helgeerbe/OpenDTU-OnBattery/releases/tag/2024.08.18), OpenDTU-OnBattery supports using Pytes V5, Pytes 48100R and Pytes 4850 batteries using the Victron protocol via CAN<br>

User @AndreasBoehm was kind enough to spend a lot of time reverse engineering the Pytes Victron CAN protocol at https://github.com/AndreasBoehm/PytesCANProtocol

It is also possible to use the Pylontech CAN protocol with Pytes batteries.

To configure the CAN protocol via the Pytes Battery serial console:

For Victron CAN protocol (commonly default on delivery, preferred since additional information like minimum and maximum cell voltage is available):
```
login config
setprt VICTRON
logout
```

For Pylontech CAN protocol:
```
login config
setprt PYLON
logout
```

How to make a connection using CANbus is explained here: [can-bus-connection](https://github.com/helgeerbe/OpenDTU-OnBattery/wiki/Pylontech-battery#can-bus-connection) <br>

![Pytes V5 + 48100R](https://github.com/user-attachments/assets/5a78452a-8cc2-4d04-9f77-e5611f6ab7fc)


![PYTES Infopage](https://github.com/user-attachments/assets/6f1e9326-abee-46c4-a6e8-70c675d166a6)

`Note regarding Abreviations: V = Volts, dV = DeciVolts, cV = CentiVolts, mV = MilliVolts`

Have also a look there: [Battery Tipps](https://github.com/helgeerbe/OpenDTU-OnBattery/wiki/Battery%E2%80%90Tipps)