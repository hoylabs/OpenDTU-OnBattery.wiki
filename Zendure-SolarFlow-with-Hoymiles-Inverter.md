# Konfiguration Solar-System „Zendure-OpenDTU-oB“ 

## System-Zusammensetzung (Status: 01/2025)

• Speichersystem Zendure SolarFlow mit Hub 2000 und Akku AB2000 

• Wechselrichter Hoymiles HMS-1600-4T (Firmware: 1.1.12) 

• Solarplatten Trina Vertex S+ 425Wp 

• Energiezähler Shelly Pro 3EM 

• OpenDTU-onBattery mit DPL („Nulleinspeisung“), Firmware: 2025.01.23  

• System-Eigner: <https://github.com/Josef1966>

## System-Verkabelung / Verknüpfung
![image](https://github.com/user-attachments/assets/2e2f0697-c3ea-440a-8f65-50ddfc08ab15) 

• Je 2 Solarmodule sind über 2 Y-Verteiler mit den beiden Eingängen am Hub 2000 verbunden. 

• Der Ausgang am Hub 2000 wird über 4-fach-Y-Verteiler auf 3 Eingänge (1, 3 und 4) am HMS-1600 aufgeteilt, d.h. ein Strang am Y-Verteiler bleibt unbelegt bzw. wird nicht mit Eingang 2 verbunden. 
Es funktioniert auch mit nur 2 Eingängen am WR (z.B. 1+3 oder 2+4), dann können aber auch nur max. 800W am WR-Ausgang erzeugt werden. 
Eine Aufteilung auf alle 4 WR-Eingänge habe ich (bisher) noch nicht mit DPL ans Laufen gebracht. 

• Einrichtung des Shelly Pro 3EM erfolgt gemäß folgender Anleitung: https://support.efriends.at/hc/de/articles/19283009599005-Shelly-PRO-3EM 

• Grundeinrichtung OpenDTU-onbattery erfolgt gemäß folgender Anleitung: https://opendtu-onbattery.net/ und https://github.com/hoylabs/OpenDTU-OnBattery 

## Einstellungen DTU 

![image](https://github.com/user-attachments/assets/b25c60a8-8d46-44e2-9342-99b24ff150d0) 

Die Sendeleistung ist bei mir auf max gestellt, weil die DTU doch etwas weiter vom Wechselrichter aufgestellt ist und es nur so eine stabile Verbindung gibt. 

## Einstellungen openDTU-onbattery 

**Wechselrichter HMS-1600-4T anlegen:**

Im Menü „Wechselrichter Einstellungen“ Wechselrichter anlegen. Dazu den Wechselrichter mit der Seriennummer eintragen und schauen, ob er sich damit verbindet. Ansonsten im Menü unter "DTU-Einstellungen" ggf. die "CMT2300A Sendeleistung" erhöhen. 

Wichtig: Es darf parallel keine Hoymiles-DTU WLite-S o.ä. laufen 

Hinweis: Es kann bis zu 15 Minuten dauern, bis die OpenDTU den Wechselrichter gefunden hat. 

Danach noch den Wechselrichter in der Wechselrichterliste bearbeiten (Auswahl über „Stift“): 

![image](https://github.com/user-attachments/assets/1e708538-3495-484e-883c-9db2645f96af) 
![image](https://github.com/user-attachments/assets/c4eacef5-d78d-4e07-a459-9a298c5599a6) 

**Stromzähler einrichten (Shelly Pro 3EM):** 

• Stromzählertyp: HTTP(S) + JSON 

• HTTP(S) + JSON - General configuration -Individuelle HTTP Anfragen pro Phase: deaktiviert 

• URL: http://[IP vom Shelly]/rpc/shelly.getstatus 

• Authentifizierungsverfahren: ohne 

• Zeitüberschreitung: 2000 ms 

• JSON Pfad: em:0/total_act_power 

• Einheit: W 

![image](https://github.com/user-attachments/assets/dea38e74-33d0-4b1e-85cc-f95dd021c364) 
![image](https://github.com/user-attachments/assets/70644fdb-01af-4f17-8836-ab5b615ba0c9) 
![image](https://github.com/user-attachments/assets/2c5f7a68-d865-4d24-9fbd-893a7494b7ea) 

(Weitere Infos: https://github.com/helgeerbe/OpenDTU-OnBattery/wiki/Power-Meter) 

**Dynamic Power Limiter (DPL) einrichten:** 

• Angestrebter Netzbezug: -5W 

• Grundlast: 100W 

• Hysterese: 15W 

• Maximale Gesamtausgangsleistung: 1600W 

• Stromzählermessung beinhaltet Wechselrichterleistung: aktiviert 

• Wechselrichter wird von Solarmodulen gespeist: deaktiviert 

• Minimales Leistungslimit: 60W 

• Maximales Leistungslimit: 1600W 


![image](https://github.com/user-attachments/assets/231abe99-2513-4630-9fee-ec7f50f730fc) 
![image](https://github.com/user-attachments/assets/dcf25161-5594-4b48-97bc-342e45ce84aa) 
![image](https://github.com/user-attachments/assets/42ef44be-7ba0-4bdb-9b55-4f1e0f984b9c)


## Einstellungen SolarFlow (Zendure-App) 

• Bypass Mode: Immer Aus 

• Lade-Limits: Aufladen stoppen: 100%; Aufladen beenden: variabel je nach Jahreszeit (10%-50%) 

• Netzein- & -ausgangseinstellungen: 1200 W 

• Energieplan: alle Optionen deaktiviert (= kein Energieplan) 

![image](https://github.com/user-attachments/assets/96e04d3a-4f41-4ea0-b7f0-920b64576612) 


## Live-Bilder (Hub 2000) 

**Ladevorgang Akku, keine Energieabgabe an den Wechselrichter** 

![image](https://github.com/user-attachments/assets/37318ccb-cc57-4a48-992e-0e40578ae710) 
![image](https://github.com/user-attachments/assets/fb20f3ca-1117-4d3c-9e3a-fa6b38677282) 

**Entladevorgang Akku, Energieabgabe an den Wechselrichter** 

![image](https://github.com/user-attachments/assets/49f21447-fe18-4a83-973e-dcb181aefc9e) 
![image](https://github.com/user-attachments/assets/0a3b9bab-9ed3-4d35-be30-398f5b095c19) 

## Live-Bilder (OpenDTU-onbattery) 

**maximale Leistungsabgabe am WR-Ausgang** 

![image](https://github.com/user-attachments/assets/0da6c57c-b5a5-4543-ab72-75e86d05a4d8) 

**"Nulleinspeisung"** 

![image](https://github.com/user-attachments/assets/0069f275-d38e-455d-9b29-c03d13104a30) 










