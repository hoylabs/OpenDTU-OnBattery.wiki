# Konfiguration Solar-System „Zendure-OpenDTU-oB“ 

## System-Zusammensetzung: 

• Speichersystem Zendure SolarFlow mit Hub 2000 und Akku AB2000 

• Wechselrichter Hoymiles HMS-1600-4T (Firmware: 1.1.12) 

• Solarplatten Trina Vertex S+ 425Wp 

• Energiezähler Shelly Pro 3EM 

• OpenDTU-onBattery mit DPL („Nulleinspeisung“), Firmware: 2025.01.23 



## System-Verkabelung / Verknüpfung
![image](https://github.com/user-attachments/assets/2e2f0697-c3ea-440a-8f65-50ddfc08ab15) 

• Je 2 Solarmodule sind über 2 Y-Verteiler mit den beiden Eingängen am Hub 2000 verbunden. 

• Der Ausgang am Hub 2000 wird über 4-fach-Y-Verteiler auf 3 Eingänge (1, 3 und 4) am HMS-1600 aufgeteilt, d.h. ein Strang am Y-Verteiler bleibt unbelegt bzw. wird nicht mit Eingang 2 verbunden. 
Es funktioniert auch mit nur 2 Eingängen am WR (z.B. 1+3 oder 2+4), dann können aber auch nur max. 800W am WR-Ausgang erzeugt werden. 
Eine Aufteilung auf alle 4 WR-Eingänge habe ich (bisher) noch nicht mit DPL ans Laufen gebracht. 

• Einrichtung des Shelly Pro 3EM erfolgt gemäß folgender Anleitung: https://support.efriends.at/hc/de/articles/19283009599005-Shelly-PRO-3EM 

• Grundeinrichtung OpenDTU-onbattery erfolgt gemäß folgender Anleitung: https://opendtu-onbattery.net/ und https://github.com/hoylabs/OpenDTU-OnBattery 






