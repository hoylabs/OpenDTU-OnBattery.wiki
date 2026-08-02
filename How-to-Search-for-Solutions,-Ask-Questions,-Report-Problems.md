# How to Search Solutions, Ask Questions, Report Problems

Wie man nach Lösungen sucht, Fragen stellt, Probleme meldet

(This page is currently undergoing translation)

Sometimes things don't work as expected, especially when you are trying to set up OpenDTUonBattery for the first time.

If you run into a problem or have trouble understanding something, you have many options. 

Here's a list of some, organized by ease of use:

## #1 Wiki
Durchsuchen Sie das Wiki https://github.com/helgeerbe/OpenDTU-OnBattery/wiki
Das Wiki enthält eine Vielzahl von Informationen, die zwar nicht perfekt sortiert sind, aber mit hoher Wahrscheinlichkeit eine kurze Beschreibung dessen enthalten, was Sie suchen.
Auf der rechten Seite des Bildschirms sehen Sie die Hauptkapitel und erkennen hoffentlich den Bereich, der für Sie von Interesse ist

## #2 Github Suche (Gesamt Projekt) 
If your search in the wiki was not successful, the next option is to perform a Github search in all areas of the project:
On the main Github screen, you have the search option in the top right corner
 
![Search1](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/055b9152-a4cf-4e3e-9e70-b68e0addfa49)


There you can enter some keywords that describe the problem you are looking for answers to, in this example you enter "PowerMeter" (the additional text was added by Github, you don't have to do anything) and press ENTER
![Search2](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/25f69165-ed45-4946-81ee-5b62236d3105)

	 
The first result on the screen may startle you, because you will see a lot of programming code.
No need to panic, Github searches all areas of the project.  The most important thing is the summary window at the top left: It gives an overview of the different areas of the project where the keyword was found.
Unfortunately, GitHub presents the "Programming Code" results first, which can seem a little scary at first. 
You should focus your attention on three areas:
- Issues (37 mentions found)
- Discussions (58 mentions found)
- Wikis (0 mentions found)
 
![Search3](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/27d78736-25fe-43e9-be51-e089775ce34e)

## #3 Github Search (Project-Area) 
You can then click on any of the three areas to see a full list of articles and read through them. 

You can also go directly from the main page of the project to one of the key areas by clicking on one of the main areas in the second row (in this example "Discussions").
You will then see all the posts in that area and can perform a search in that area only by entering your keyword in the second search field.

WARNING! When searching within problems and discussions, only unresolved (OPEN) problems are searched by default! 

You should delete the automatically added text "is:open" before your search in order to also find solved problems!

![Search4](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/8d687b5d-9c05-45b8-8ec3-2e383001c8b3)


## #4 Post a Question at the Forum 
If you haven't had any success with your search so far, it's probably time to ask a question in the forum. There are plenty of people who have time to help you, **provided you are able to give sufficient information about your system, your firmware version, your setup and the problem you suspect**.

You are also expected to provide a copy of the log so that the programmers can better understand the behavior of the system, even if it may look very incomprehensible to you.

You must create a detailed log file for this purpose.

There are two ways to create a log file:
1. difficult way: during the boot process. This is a very detailed file as it contains the boot process of the system.
2. easy way: Log into your OpenDTYonBattery, activate "Detailed logging" and copy the results from the console.

We start with the easy way:
### #4.1 Create a Logfile datei with Console

- Log in to your OpenDTU-onBattery web interface
- Navigate to the Settings page, Logging
- Select the function you have problems with and from the drop-down menu switch from "Inherit from default" to "(I) Info", "(D) Debug" or "(V) Verbose" 
- Save the change
- Warning: A too detailed log level of the ESP-IDF Core module can significantly impact performance and lead to unpredictable behavior. **The log level setting should only be temporarily adjusted for targeted troubleshooting.** The default setting 'Error' is sufficient for normal operation.
 
<img width="930" height="1505" alt="image" src="https://github.com/user-attachments/assets/f07df80b-e6b1-44c9-a55e-4aa7e15a7bbf" />

Go sto Info =>Console
 
![Konsole1](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/493725fd-2e02-462e-b2eb-51c4165291dd)

You will see a blank screen in front of you, which immediately fills up with text and numbers that scroll down. 
 
![Konsole2](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/383ae426-a3dc-4a08-b1b6-95bcc181fb70)

Let it run for a few minutes and then press "Copy to clipboard".
Congratulations! You have created your first log file! (The screen will continue to scroll, no need to worry).

Now you need to save the logfile somewhere where the programmers can access it.
The easiest way to do this is to use the free cloud service www.pastebin.com.
Just open a new window in your internet browser, type www.pastebin.com and press ENTER and you will see the screen
 
![pastebin1](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/d7722da9-d5b5-46f0-ba7a-72ff84cfee3f)

Move the mouse to the "Insert new" field and insert your protocol text.
It will be a VERY LONG TEXT, don't worry.
Scroll all the way down and press "Create New Paste". 
 
![pastebin2](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/f819cbb4-0b4f-4bf1-a650-ddc55130180e)

If everything went well, you will see a confirmation that your log has been published and the address in the line of your Internet browser will change to a link that leads directly to your saved log file.
Copy the link (in this case https://pastebin.com/K5n8dG7K ) to a safe place. 
Now you can go back to Github, post your question/problem AND don't forget to include the link to your log file as well.

### #4.2 Create a Logfile during Boot 
Sometimes the log file of OpenDTUonBattery is not enough. The problem you are trying to solve may be hidden at a deeper level.

Fortunately, you have another option: take advantage of the ESP32's ability to create a log file during the boot process by connecting the USB cable to your PC and powering your OpenDTUonBattery with it: 
1. you must have the **USB to Serial** drivers installed on your PC (which you probably already have if you flashed your ESP32 via your PC). Here is a link to _CP210x Universal Windows Driver_ https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers
2. you need to install PUTTY (or similar SW)
https://www.putty.org/
3. connect your OpenDTU with the USB cable and note the COM port it is connected to.
4. start PuTTY and select Serial communication, enter the COM port number and 115200 as the speed

![PuTTY01](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/41dc2538-ad56-4df9-abb4-99aebad928c9)

5. go to Logging and select Printable output, enter a file name for your log file (in this case putty.log) and select automatic overwrite.

![PuTTY02](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/fd09ab22-50ca-4f3f-96f4-e62fa0faa9c0)

6. start PuTTY and you will see that a new window opens with a lot of information (see picture below). You can even restart the ESP32, just press the EN button on the board of the ESP32.

![PuTTY03](https://github.com/helgeerbe/OpenDTU-OnBattery/assets/129660360/8656a751-d558-4cf1-80a3-060ae8b935e6)

7. close PuTTY after a few minutes.

8. the log file (in this case putty.log) is now ready to be uploaded to **pastebin.org**. We have already described how to do this in #4.1.


