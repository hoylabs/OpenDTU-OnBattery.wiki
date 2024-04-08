One day, you may want to tweak your own parameters in the OpenDTUonBattery source code.

tbnobody, the creator of the original OpenDTU has prepared a video of how to achieve this (within 8 minutes)!

[Compile OpenDTU - In 8 minutes](https://www.youtube.com/watch?v=xs6TqHn7QWM) 

and a full explanation
 
[Compile with Visual Studio Code](https://tbnobody.github.io/OpenDTU-docs/firmware/compile_vscode/)


Please keep in mind, when cloning the Git directory:
* instead of tbnobody's original OpenDTU https://github.com/tbnobody/OpenDTU.git
* you need to clone 
* the **OpenDTUonBattery** directory https://github.com/helgeerbe/OpenDTU-OnBattery.git

----------

## The most often raised question
### Why is OpenDTU-onBattery only able to manage five inverters (instead of ten)?

`UPDATE: As of Firmware 2024.03.23 the full number of inverters is supported.`

The answer is posted on the main page of OpenDTUonBattery:
> In contrast to the original openDTU, with release 2023.05.23.post1 openDTU-onBattery supports only 5 inverters. 
**Otherwise, there is not enough memory for the liveData view.**

Nethertheless, this is an excellent reason to learn to compile the OpenDTUonBAttery Firmware by yourself: If you believe your inverters or your ESP32 is better and will have no problems handling more than five inverters, nothing hinders you compiling your own version:

**How to change the Max Number of Inverters that OpenDTUonBattery can handle (default was 5, until Firmware 2024.03.23)**

Using Microsoft Visual Code, open the file OpenDTU-OnBattery/include/Configuration.h

Go to Line 26 (line as in Version a012d81; In the future it may be at a different line) and see the 

 #define INV_MAX_COUNT 5   Change the number 5 to the number you want. 

Compile and load it to your ESP32

`You do not need to do this anymore, as of Firmware 2024.03.23 the full number of inverters is supported.`

--------------











