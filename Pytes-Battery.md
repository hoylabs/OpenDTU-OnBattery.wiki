
Since version [2024.08.18](https://github.com/helgeerbe/OpenDTU-OnBattery/releases/tag/2024.08.18), OpenDTU-OnBattery supports using Pytes V5, Pytes 48100R and Pytes 4850 batteries using the Victron protocol via CAN<br>

User @AndreasBoehm was kind enough to spend a lot of time reverse engineering the Pytes Victron CAN protocol at https://github.com/AndreasBoehm/PytesCANProtocol

DIP Switches should be in their default position (Victron setting) and nothing should be adjusted in the console.

![Screenshot 2024-08-23 at 12 40 41](https://private-user-images.githubusercontent.com/1270749/360898800-4ca6680d-1353-4fa2-922f-d17849876037.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjQ0MTIyMDcsIm5iZiI6MTcyNDQxMTkwNywicGF0aCI6Ii8xMjcwNzQ5LzM2MDg5ODgwMC00Y2E2NjgwZC0xMzUzLTRmYTItOTIyZi1kMTc4NDk4NzYwMzcucG5nP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI0MDgyMyUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNDA4MjNUMTExODI3WiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9ODc1OWExNTdkNzBiYmI1NWI5MWRiODJjMjU5MTc0YmI4ZmQ2MDBmMmRjY2Y1MGM3YzI5ODZjNmUwMjY0ZmMyNCZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QmYWN0b3JfaWQ9MCZrZXlfaWQ9MCZyZXBvX2lkPTAifQ.7QJZAMi7lzs6lnTmeb0Fo-9JWQFM-GDPT-q6utHLWAg)

How to make a connection using CANbus is explained here: [can-bus-connection](https://github.com/helgeerbe/OpenDTU-OnBattery/wiki/Pylontech-battery#can-bus-connection) <br>

![Pytes V5 + 48100R](https://github.com/user-attachments/assets/5a78452a-8cc2-4d04-9f77-e5611f6ab7fc)


![PYTES Infopage](https://github.com/user-attachments/assets/6f1e9326-abee-46c4-a6e8-70c675d166a6)

`Note regarding Abreviations: V = Volts, dV = DeciVolts, cV = CentiVolts, mV = MilliVolts`

Have also a look there: [Battery Tipps](https://github.com/helgeerbe/OpenDTU-OnBattery/wiki/Battery%E2%80%90Tipps)

<details>
<summary>For advanced users</summary>

It is also possible to configure the CAN protocol via the Pytes Battery serial console (using a Cisco-compatible serial to USB cable):

```
login config
setprt VICTRON
logout
```
</details>