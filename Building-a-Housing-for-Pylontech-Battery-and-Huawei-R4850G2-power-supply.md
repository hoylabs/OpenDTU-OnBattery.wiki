**Phantomias2006's** original post is under [Gehäuse für Pylontech Speicher](https://github.com/helgeerbe/OpenDTU-OnBattery/discussions/520) go there to follow updates (in German). I post here the english translation for redundancy reasons only:

During the last weeks I was busy drawing, milling and building a housing for the battery and electronic components.

I have 4 PV modules on the roof which hang on the HM-1500 (downgraded to 600W). This is also installed on the roof and I come directly with 230V into the house.
So I have no Victron charge controller installed and can only charge my storage via the 230V. 
For this reason, I bought a Huawei R4850G2 power supply with CAN connection. This charges the US3000C Pylontech battery with the surplus which otherwise would go into the grid.
In addition, a HM-600 inverter is installed which feeds into the grid when needed.

Theoretically, two US3000C Pylontech batteries can be installed. 

I have only one and will use the lower slot for emergency power (voltage converter).
That's why I installed the sockets for "EMERGENCY" in the front panel. 

In case of a power failure, the cables are simply switched from POWER to EMERGENCY and then the voltage converter is active.

Enclosed are a few pictures of how I realized it:

![278592570-072523e4-415d-40a9-8006-4f034b08a0c8](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/af7ae369-5940-4522-a84c-2bf60375374a)

![278153509-5205266b-11a8-4a25-8674-df27092206d8](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/27bba794-5a05-4c88-b11d-17f4ce867297)

![278153330-4e471706-1df4-4108-9291-f24b2e3a892c](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/cbbf8d68-8ea7-4f99-b8a3-be20d4b92e24)

![278128778-7561b64d-b049-4c6a-ad5e-8ef32f3d5567](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/3900fba0-f77e-4254-9659-ab25d7a5cf9f)

If you wish, I will add the files and links of the used parts here bit by bit. If you have any questions just contact me.

### Parts list (not complete!) 

Always look at original post for updates of the components original post is under [Gehäuse für Pylontech Speicher](https://github.com/helgeerbe/OpenDTU-OnBattery/discussions/520)

Amazon:

[Pylontech US 3000C](https://www.amazon.de/gp/product/B08S6T63Q4/?tag=wlanthermo-21)

[Hoymiles HM-600](https://www.amazon.de/gp/product/B08KR76QG5/?tag=wlanthermo-21)

[ESP32 Breakout Board](https://www.amazon.de/dp/B0B7L6617P/?tag=wlanthermo-21)

[MEAN WELL Netzteil 5V](https://www.amazon.de/dp/B06XWQSJGW/?tag=wlanthermo-21)

[MEAN WELL Netzteil 12V](https://www.amazon.de/dp/B06XWSYRCF/?tag=wlanthermo-21)

[Batteriekabel](https://www.amazon.de/dp/B09BQD1M1S/?tag=wlanthermo-21)

[Möbelrollen](https://www.amazon.de/dp/B0B83T6G8P/?tag=wlanthermo-21)

[5V Relais](https://www.amazon.de/dp/B07VYX5GK4/?tag=wlanthermo-21)

[Waveshare SN65HVD230 CAN Board](https://www.amazon.de/SN65HVD230-Board-Connecting-Communication-Development/dp/B00KM6XMXO/ref=sr_1_3?__mk_de_DE=%C3%85M%C3%85%C5%BD%C3%95%C3%91&crid=VSBVOVM6FTUX&keywords=Waveshare%2BSN65HVD230&qid=1698392048&sprefix=waveshare%2Bsn65hvd230%2B%2Caps%2C126&sr=8-3&th=1)

NodeMCU

MCP2515 CAN Modul

[2x 120mm Gehäuselüfter 12V](https://www.amazon.de/dp/B01L6QQJ88/?tag=wlanthermo-21)

[1x 120mm Gehäuselüfter Staubabdeckung](https://www.amazon.de/dp/B0989BMYV8/?tag=wlanthermo-21)

Reichelt:

[1x LAN Einbaubuchse](https://www.reichelt.de/at/de/rj45-adapter-frontplattenmontage-cat-5e-ft-serie-cliff-cp30220x-p227537.html?&trstct=pos_0&nbc=1)

[2x MC4 Kupplungsbuchse](https://www.reichelt.de/at/de/mc4-evo2-kupplungsbuchse-mc4-pv-kbt4-evo-p337269.html?&trstct=pos_0&nbc=1)

[2x MC4 Kupplungsstecker](https://www.reichelt.de/at/de/mc4-evo2-kupplungsstecker-mc4-pv-kst4-evo-p337270.html?&trstct=pos_2&nbc=1)

[1x WAGO Befestigungsadapter Blau](https://www.reichelt.at/at/de/befestigungsadapter-fuer-2-3-5-leiter-verbindungkl-4-mm--wago-221-506-p310154.html?r=1)

[1x WAGO Befestigungsadapter Dunkelgrau-Gelb](https://www.reichelt.at/at/de/befestigungsadapter-fuer-2-3-5-leiter-verbindungkl-4mm--wago-221-5053-p310155.html?&trstct=vrt_pdn&nbc=1)

[1x WAGO Befestigungsadapter Orange](https://www.reichelt.at/at/de/befestigungsadapter-221-fuer-2-3-5-leiter-verbindungskl-ora-wago-221-500-p182323.html?&nbc=1&trstct=lsbght_sldr::310155)

[1x Verdrahtungskanal 37.5x50 mm](https://www.reichelt.at/at/de/verdrahtungskanal-37-5x50-mm-1000-mm-din37-5-50-p338244.html?&trstct=pol_2&nbc=1)

[1x Verdrahtungskanal 25x25 mm](https://www.reichelt.at/at/de/verdrahtungskanal-25x25-mm-1000-mm-din25-25-p338241.html?&trstct=pol_6&nbc=1)

[1x BETTERI BC01F Buchse](https://www.reichelt.at/at/de/betteri-bc01-buchse-female-ac-3-polig-ip67-betteri-bc01f-p331499.html?&trstct=pos_0&nbc=1)

[1x Wieland Steckverbinder RST20I3S S1 YR1 V SW](https://www.reichelt.de/at/de/steckerteil-mit-kabelverschraubung-6-10mm-schraubanschluss-rst20i3-ks2-90-p333667.html?&trstct=pos_5&nbc=1)

[1x Wieland RST20 PV DOSE AP](https://www.reichelt.de/at/de/index.html?ACTION=446&LA=446&nbc=1&q=rst20%20pv%20dose%20ap)

[1x USB-C Stromkabel](https://www.reichelt.de/at/de/usb-c-stecker-auf-freie-enden-sw-50-cm-usb-c-awg22-50-p292506.html?&trstct=pos_1&nbc=1)

Distrelec:

[1x Ringkabelschuhe 6,4mm 16mm2](https://www.distrelec.at/de/ringkabelschuh-nicht-isoliert-4mm-16mm-kupfer-packung-10-stueck-rnd-connect-rnd-465-01076/p/30176831?trackQuery=kabelschuhe&pos=133&origPos=33&page=3&pageSize=50&origPageSize=50&track=true)

[1-2x Amphenol SLPRATPSB Schwarz](https://www.distrelec.at/de/7mm-anschluss-stecker-schwarz-120a-pole-amphenol-industrial-slpratpsb/p/30215321)

[1-2x Amphenol SLPRATPSR ROT](https://www.distrelec.at/de/7mm-anschluss-stecker-rot-120a-pole-amphenol-industrial-slpratpsr/p/30215323)

[1x Hutschiene](https://www.distrelec.at/de/hutschiene-35x7-5mm-stahl-250mm-phoenix-contact-1207639/p/14808915?trackQuery=hutschiene&pos=5&origPos=5&origPageSize=50&track=true)

Other Shops:

Huawei R4850G2

Anschlusskabel Huawei R4850G2

### The housing as STEP file:

I think with the STEP you can derive everything for a rebuild. The housing consists of 12mm Screen Printing Plates.

In the area of the electronic components I used 5mm Pertinax for heat/fire protection! These are currently not included in the STEP.

[Pylontech.assembling.v1.zip](https://github.com/helgeerbe/OpenDTU-OnBattery/files/13187115/Pylontech.assembling.v1.zip)
