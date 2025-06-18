# Konfiguration Solar-System „Zendure-OpenDTU-oB“ 

## System-Zusammensetzung (Status: April 2025)

• Speichersystem Zendure SolarFlow mit Hub 2000 und Akku AB2000 

• Wechselrichter Hoymiles HMS-1600-4T (Firmware: 1.1.12) 

• Solarplatten Trina Vertex S+ 425Wp 

• Energiezähler Shelly Pro 3EM 

• OpenDTU-onBattery mit DPL („Nulleinspeisung“), Firmware: 2025.04.17 ([2025.04.17](https://github.com/hoylabs/OpenDTU-OnBattery/releases/tag/2025.04.17))  

• System-Eigner: [Josef1966](<https://github.com/Josef1966>)

## System-Verkabelung / Verknüpfung
![image](https://github.com/user-attachments/assets/24fe0c89-c132-4339-98a0-9122e3f5f557) 


• Je 2 Solarmodule sind über 2 Y-Verteiler mit den beiden Eingängen am Hub 2000 verbunden. 

• Der Ausgang am Hub 2000 wird über 4-fach-Y-Verteiler auf alle 4 Eingänge am HMS-1600 aufgeteilt.<br>
Es funktioniert auch mit nur 2 Eingängen am WR (z.B. 1+3 oder 2+4), dann können aber auch nur max. 800W am WR-Ausgang erzeugt werden. <br>
Es funktioniert auch mit nur 3 Eingängen am WR (z.B. 1, 3 und 4), dann werden max. 1200W am WR-Ausgang (genauso wie bei 4 Eingängen) erzeugt. <br>

Bei der Verkabelung zwischen Hub und Wechselrichter ist darauf zu achten, dass gleich lange DC-Kabel mit identischem Querschnitt verwendet werden, siehe auch: [Hinweis zu DC-Kabellängen](<https://github.com/hoylabs/OpenDTU-OnBattery/wiki/Kabell%C3%A4nge%28n%29-zwischen-Batterie-und-Wechselrichter>) <br>

**Update von ff-81 (June 2025)** Bei der Verwendung von allen 4 Eingängen am HMS-1600 haben Anwender bemerkt, die Regelung der MPPTs gerät durcheinander (gefühlt streiten sich hierbei der Ausgang des Hub mit dem Eingang des WR um die Regelung)! Die Wechselrichter Firmware spielt dabei wohl auch eine Rolle (vor/nach WR-Firmware 2.0.4). Falls die "Dynamischer Power Limiter" Funktion nicht gut funktioniert bei einer Aufteilung auf alle 4 WR-Eingänge, dann kann man folgendes probieren: den Ausgang am Hub 2000 über 4-fach-Y-Verteiler auf 3 Eingänge (1, 3 und 4) am HMS-1600 aufteilen, d.h. ein Strang am Y-Verteiler bleibt unbelegt bzw. wird nicht mit Eingang 2 verbunden. <br>
![3 Eingänge (1, 3 und 4) am HMS-1600 - Copy](https://github.com/user-attachments/assets/a4a70f47-60e8-43b5-8f18-ff9e7cc9386a)

Um die Anlage bei Problemen mit allen 4 Eingängen am WR ggf. trotzdem ans Laufen zu bringen, kann man auch noch folgendes versuchen. Dazu die Zendure-Anlage in der nachfolgenden Reihenfolge neu anschließen/starten:

**Zendure-Anlage ausschalten:**
* Hub ausschalten (Aus-Taste 6 Sekunden drücken)
* Wechselrichter vom Netz trennen
* Verbindungskabel Module zum Hub trennen
* Akku-Kabel vom Hub trennen
* Verbindungskabel Hub zum Wechselrichter trennen

**Zendure-Anlage einschalten:**
* Akku mit Hub verbinden
* Wechselrichter mit Hub verbinden
* Wechselrichter mit Netz verbinden
* Module mit Hub verbinden

Wenn es danach nicht läuft, einmal 1 Eingang direkt am Wechselrichter wieder trennen, so dass dann nur noch 3 Eingänge belegt sind. Sollte dies auch nicht funktionieren, dann einen weiteren Eingang trennen - mit nur 2 Eingängen muss es wieder funktionieren.
Sobald es mit 3 oder 2 Eingängen läuft, die anderen Eingänge am Wechselrichter erneut anschließen. Diese Vorgehensweise hat bei einigen Anwendern geholfen bzw. funktioniert.


• Einrichtung des Shelly Pro 3EM erfolgt gemäß folgender Anleitung: [Einrichtung Shelly-PRO-3EM](https://support.efriends.at/hc/de/articles/19283009599005-Shelly-PRO-3EM) 

• Grundeinrichtung OpenDTU-onbattery erfolgt gemäß folgender Anleitung: [Einrichtung openDTU-onBattery (1)](https://opendtu-onbattery.net/) und [Einrichtung openDTU-onBattery (2)](https://github.com/hoylabs/OpenDTU-OnBattery) 

## Einstellungen DTU 

![image](https://github.com/user-attachments/assets/3c44f2c1-d36f-4244-92c9-1290c0f118c8) 

Beim Abfrageintervall können auch kleinere (z.B. 3 Sekunden) oder größere Werte (z.B. 10 Sekunden) eingestellt werden. 

Die Sendeleistung ist bei mir auf max gestellt, weil die DTU doch etwas weit vom Wechselrichter positioniert ist und es nur so eine stabile Verbindung gibt. 

Bei der Frequenz kann auch 865 MHz ausprobiert werden. 

Die Signalstärke sollte mindestens -80 dBm sein, diese ist in der Live-Ansicht bei „Funkstatistik“ unter „RSSI des zuletzt empfangenen Paketes“ ablesbar. Infos zu Signalstärke gibt es auch unter: [OpenDTU Signalstärke zum Wechselrichter auslesen](https://selbstbau-pv.de/blogs/opendtu/opendtu-signalstaerke-zum-wechselrichter-auslesen) 

## Einstellungen openDTU-onbattery 

**Wechselrichter HMS-1600-4T anlegen:**

Im Menü „Wechselrichter Einstellungen“ Wechselrichter anlegen. Dazu den Wechselrichter mit der Seriennummer eintragen und schauen, ob er sich damit verbindet. Ansonsten im Menü unter "DTU-Einstellungen" ggf. die "CMT2300A Sendeleistung" erhöhen. 

Wichtig: Es darf parallel keine Hoymiles-DTU WLite-S o.ä. laufen 

Hinweis: Es kann bis zu 15 Minuten dauern, bis die OpenDTU den Wechselrichter gefunden hat. 

Danach noch den Wechselrichter in der Wechselrichterliste bearbeiten (Auswahl über „Stift“): 

![image](https://github.com/user-attachments/assets/1e708538-3495-484e-883c-9db2645f96af) ![image](https://github.com/user-attachments/assets/c4eacef5-d78d-4e07-a459-9a298c5599a6) 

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

Weitere Infos: [Einrichtung Power-Meter](https://github.com/helgeerbe/OpenDTU-OnBattery/wiki/Power-Meter) 

**Dynamic Power Limiter (DPL) einrichten:** 

• Angestrebter Netzbezug: -5W 

• Grundlast: 100W 

• Hysterese: 15W 

• Maximale Gesamtausgangsleistung: 1600W 

• Stromzählermessung beinhaltet Wechselrichterleistung: aktiviert 

• Stromquelle: Smart Buffer Batterie (Marstek B2500, Anker Solix, Zendure, etc.) 

• Minimales Leistungslimit: 52W 

• Maximales Leistungslimit: 1600W 


![image](https://github.com/user-attachments/assets/9171ede4-d240-40c4-aaa3-278a99996481) 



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

![image](https://github.com/user-attachments/assets/c110235e-de79-4d4f-bc9f-f5959d510dfa) 


**"Nulleinspeisung"** 

![image](https://github.com/user-attachments/assets/544c2213-08c8-4660-b5fc-d380c3219bbd) 


**Support for Zendure Solarflow with local MQTT**

for more details look here (many thanks to Vaterlangen for the explanations)
[Discussion 1873](https://github.com/hoylabs/OpenDTU-OnBattery/discussions/1873)







