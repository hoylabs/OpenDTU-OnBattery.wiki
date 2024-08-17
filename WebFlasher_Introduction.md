If you are using OpenDTUonBattery, you have already had experience with the normal OpenDTU beforehand thus, you know how to install the programm on a ESP32-board.

Updating an existing OpenDTU-board to OpenDTUonBattery is easy, just a OTA Firmware Update. 
It is explained here: https://github.com/helgeerbe/OpenDTU-OnBattery/wiki/Upgrade-from-OpenDTU-to-OpenDTUonBattery

We notice lately new users landing directly to OpenDTUonBattery without having programmed an OpenDTU-board before.

For these users we have prepared a Web-based Installation programm (Web-Flasher), available for the following platforms:
Generic, ESP32, ESP32-S3, OpenDTU Fusion (Retail & Community Edition)
* You only need to connect your ESP32 to your PC via the USB
* open with your Browser https://solar.metacontrol.eu/opendtu-onbattery-webflasher/
* select he relevant options
* and flash it...

_Important Note: "You only need to connect your ESP32 to your PC via the USB" may require that you have a "Virtual COM Port (VCP)" installed on your PC in order to transfer (flash) the data from your PC into the ESP32! You will need a "CP210x USB to UART Bridge"_
 
_What is a CP210x usb to uart bridge? The Silicon Labs CP210x USB-to-UART bridges are devices that communicate over the Universal Serial Bus (USB) to perform Universal Asynchronous Receiver/Transmit- ter (UART) data transfers. These devices have many programmable options that can be configured via USB_
_The CP210x USB to UART Bridge Virtual COM Port (VCP) drivers are required for device operation as a Virtual COM Port to facilitate host communication with CP210x products. https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers_


***

**Quick guide:** Please connect the ESP module to be flashed to a Mac, Linux PC or Windows PC using a USB cable (for Windows, please wait until the drivers have been installed, this may take a few minutes). / **Kurzanleitung:** Bitte das zu flashende ESP-Modul per USB-Kabel an einen Mac, Linux PC, oder Windows PC anstecken (bei Windows bitte warten, bis die Treiber installiert wurden, dies kann einige Minuten dauern).

Select the desired firmware version (Stable Release/Dev) and the language (if available) / Die gewünschte Firmware Version wählen (Stable Release/Dev) sowie die Sprache auswählen (falls verfügbar)

After the selection, a list of compatible ESP boards appears at the top. / Nach der Auswahl erscheint oben eine Liste der kompatiblen ESP Boards.

If the existing ESP board appears in the list, click on the Install Release/Development Build button. / Wenn das vorhandene ESP Board in der Liste erscheint, auf den Release/Development Build installieren Button klicken.

Select the appropriate USB Serial Port and click Connect. / den zutreffenden USB Serial Port auswählen, und auf Verbinden klicken.

**Note**: For OpenDTU Fusion boards, the pin_mapping.json is installed automatically, and does not need to be uploaded to OpenDTU afterwards. / **Anmerkung**: Bei OpenDTU Fusion Boards wird die pin_mapping.json automatisch installiert, und muss nicht nachträglich in die OpenDTU hochgeladen werden.

  
![WebFlasher Page 01](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/fbb5a063-fa50-4207-9b73-76a5a9b21c68)

---

## Alternative: Manual Installation using Espressif Flash Download Tool (Windows), esptool.py (Linux) 

A full explanation is available at the [upstream Project](https://github.com/tbnobody/OpenDTU/wiki/Binary-Installation) <br>
Only difference, you need to use the Binaries from the **OpenDTU-OnBattery** [Releases page](https://github.com/helgeerbe/OpenDTU-OnBattery/releases)

---
<br>
<br>

# Subsequent Updates

You can update the Firmware of your OpenDTU-OnBattery "Over The Air" by selecting Settings, Firmware Upgrade, Choose File and selecting the Firmware you have downloaded beforehand on your PC.

![Firmware Upgrade](https://github.com/user-attachments/assets/b72066d5-a70e-436e-adb2-50301f96238e)

Where to find the Firmware to download:

The pre-compiled binary files can be found on the GitHub [Releases Page](https://github.com/helgeerbe/OpenDTU-OnBattery/releases) (under "Assets"). 

Currently there are pre-compiled binaries for ESP32 and ESP32-S3 MCUs.

Select the appropriate OTA ("Over The Air") file.

![Overview PRe-Compiled Binaries STD OpenDTU](https://github.com/user-attachments/assets/db3b679b-6052-47bf-ae08-1064b043f42a)

## Extra Information for ESP32-S3 Users using pre-compiled binaries

Most ESP32-S3 boards have two Type-C connection Ports, one USB and one USB-to-ART).
![ESP32-S3-DevKitC-1_v2-annotated-photo USB-to-UART and USB b](https://github.com/user-attachments/assets/60d58035-9b29-4b9d-b496-a74a970fbde8)

As a rule of the thumb, use the pre-compiled binaries with *_usb* at the end of the name (whether you flash with cable or OTA). 

- **First Flash:**
  - Use *opendtu-onbattery-generic_esp32s3_usb.factory.bin* (For boards with integrated usb connection)
  - With cable, you can flash opendtu-generic_esp32s3_usb.factory.bin **using any of the two Ports.** 
  
`Additional Information (for the nerds): If you are connected to the port with the USB-to-UART bridge, there will be no output after starting because the console's output is sent to the native USB port.`

- **OTA Update:**
  - Use *opendtu-onbattery-generic_esp32s3_usb.bin* (For boards with integrated usb connection)



`Additional Information (for the nerds): The variant opendtu-onbattery-generic_esp32s3.factory.bin / opendtu-onbattery-generic_esp32s3.bin (For boards with usb-uart bridge) continues to write messages via UART, using a hardware UART, and this data is then translated to USB by the UART bridge.` 

## Extra information for users with Fusion DTU Boards

Use the same pre-compiled binaries as for the ESP32-S3 boards i.e. opendtu-onbattery-generic_esp32s3_usb.factory.bin / opendtu-onbattery-generic_esp32s3_usb.bin

## Extra information for users with onBattery Pro PCB Boards

The boards arrive already flashed. 

For OTA Updates, use the opendtu-onbattery-generic_esp32s3_usb.bin


