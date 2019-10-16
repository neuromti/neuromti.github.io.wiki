
# Introduction
The IMONAS-project aims to enables us to do phase-dependent stimulation in real-time. The hardware
consists of a PLC(Programmable Logic Controller) and a PC

# Hardware

## PLC: Spongebob
The PLC contains 4 EtherCat-Slaves:

* Main: Nothing important
* DIO (Digital Input Output): Is able to raise and accept a trigger signal by port TriggerIn
and TriggerOut
* ADS: Has config byte, outputs EEG Signals (with added offset of 3141592)
* CUR: More functions in future

## PC: paTrick

paTrick a PC with specialized hardware(Real-time Network Adapter) and the Programm TwinCat3
installed. It controls the PLC and can do scientific computations. 

# Software

## TwinCat3
TwinCat3 provides the real-time environment for the EtherCat-System which means that one
network adapter and one CPU-Core is completely reserved for real-time computation. TwinCat3 is based
on Microsoft Visual Studio 2013.  All programming is done in Stuctured Text. Many things have to be
controlled via GUI. 

## Python
The python environment runs all scripts for experiments and evaluation. This happens NOT in
real-time. It configures and commands the PLC 

## Connection of Python and PLC
The non-real-time environment of Python is connected via the ADS protocol with the TwinCat(real-time)
environment. We use a library called "pyads" for this. It enables us to access and change global
variables of TwinCat.

# Usage

Start paTrick, the password is 'welcome-12'.

Turn on the PLC(Spongebob) with the power switch.

## Start TwinCat
1. Open TwinCat by Rigth-Click on the icon in the taskbar. Ignore the error on start
page.

2. Open solution IMONAS.sln  It is saved at D:/workspace/IMONAS/IMONAS.sln

3. Restart TwinCat by clicking on the corresponding green button with a gear in it (left in
upper bar). Most of the time (if it is not the first start) you will see some errors (see Screenshot). 
Turn the PLC on and off. A warning will show that Device 1 missed the frame 10 times. Now you can continue
with step 4. 

4. Login by clicking on the corresponding button in the middle of the upper bar (green arrow
pointing in rectangle). You will see a Popup-Window that informs you *Application Port\_851 does not exist* 
and asks you if you want to create it. Click YES and wait 10 seconds.

5. Start by clicking the green play button next to the login button. (Alternative: press
F5) 

6. Check if any errors occur: 
If not: congratulations, you started the real-time
environment! Minimize the window and go on.

## Data streaming
To stream data to the Labstreaminglayer follow these steps:

1. Open desktop

2. Start streaming: Double click on start\_streaming.bat

IP-Adress: The IP of the system is 134.2.117.171

## Intervention
The protocol contains a startup sequence and an evaluation of MEP phase-dependency

0. Connect patient: Connect the EEG cables to the GND and channel 1 of spongebob.
1. Connect BNC: Connect the TriggerOut of spongebob to Sandy (Box with LED grid) and the TriggerIn
   of the TMS- 
2. Start the server: Double click on start\_paTrick\_server.bat
3. Start protocol on the control PC. It can be found on the desktop 'start\_acute\_120RMT.bat'
4. Enter name and RMT

### Explanation
During the Stimulation paTrick only works as server that recieves commands by an NMES-Computer
that controls the experiment. 

It accepts three commands: 

`command_trigger()`: paTrick instructs PLC to trigger in the next target phase.

`command_instant_trigger()`: paTrick instructs PLC to trigger instantly

`change_phase(phase)`: paTrick changes the target phase to phase

The Intervention-protocol will send these commands to the server. 

## TMS Protocol (Stroke Study)
The TMS protocol contains a startup sequence, a evaluation of MEP-phase-dependency 
and a Input-Output-Curve for a custom frequency.

0. Connect patient: Connect the EEG cables to the GND and channel 1 of spongebob.
1. Connect BNC
2. Open spyder by clicking on the corrospondig button in the taskbar.
3. Open protocol: D:/workspace/IMONAS/scientifics/stroke\_TMS\_protocol.py
4. Execute startup: Click anywhere in the first block(line 1 to 36). Press Shift+Enter to
execute the block.
5. Execute phase-dependency evaluation: 
Set the TMS to 100% RMT. Run the second codblock(line 37-60) with Shift+Enter. 
The script will split the 20 stimuli for 8 phases each in blocks of twenty stimuli of random phase.
6. Identify most-responding phase.
Either by the TMS-Device itself or with any software
that analyses the data of the Labstreaminglayer.
7. Record input output curve: Execute the third script(line 61 to end). It will tell you
what to do.

## Resting EEG

* Go to Control-Computer: Open the Desktop.
* Start markerserver: Execute "Marker Server.cmd" 

* Start Labrecorder: Execute "LabRecorder.exe". Start recording 

* Start resting EEG Make sure to record. Execute "resting\_state.cmd" 

# Troubleshooting
There are different ways to detect errors:

## Status-LEDs:
They are on the side of the PLC. 
When the PLC is fully started the EC-LINK LED should be green, the EC-DATA LED should flash red and
the Slave-Status LED should be green.

#### No lights:
Indicates missing connection for multiple reasons. 

* Is the PLC turned on? 
* Is the network cable plugged in? 
* Is there an error in the TwinCat-Enviroment?

#### Slave-Error LED red: 
Try turning it off and on. If this does not help look in TwinCat-Enviroment for Errors.

## TwinCat Errors

### Types:
Types of errors that are possible

#### Popup-Windows with errorg: 
Something is really broken. Look is Errorcode is in the manual.

#### Errors in Error-List: 
Try turning it off and on if the error is "INIT to PREOP failed, state change aborted"

#### Warnings in Error-List: 
Generally speaking: Ignore

### Error-Codes:
Error-Codes that show up in a Pop-Up Window

#### 1823(0x7f): "Fehler beim Senden des ADS-Kommandos"
Multiple reasons. Try the following

* Solution 1: Go to TwinCat. Select expand IO>Devices in "Solution Explorer" (left side).
Double-click "Device1" and select "Adapter", then "Compatible Devices...". 
Make sure that "Ethernet2 - TwinCat-Intel PCI Ethernet Adapter (Gigabit)" is under "Installed and ready to use
devices(realtime capable)". If not: Select the adapter, click "Disable", "Enable", "Install"

* Solution 2: 
Don't try if you do not know what you are doing! Shutdown the computer. Screw
open and remove lid. Touch metal case of computer to ensure you have no static electricity on you.
Unscrew network card. Remove network card carefully. Blow at the contacts. Insert network card
carefully. Close Computer. Start.

#### 4115(0x1013): RT system clock setup fails
Happened after Windows update. Follow the hint to execute win8settick.bat in "Twincat/3.1/System".
Execute multiple times then restart. Execute before starting TwinCat. Do that until it works. 

* Hint1: Make link to .bat file on Desktop -> makes it faster

* Hint2: It is possible to search the internet for the problem. Some bugfixes there: 

- Disable Hyper-V (in elevated Powershell: "Disable-WindowsOptionalFeature -Online -FeatureName

- Microsoft-Hyper-V-All" (Intel Core i7 specifically)

- Turn on Intel Virtualization

## paTrick-Server Errors

### Errors in cmd output

#### Error while executing command:
There was an error while executing the last command, send by the client.
Note it and contact Julian-Samuel Gebühr.
If it happens multiple times there is a major problem!

#### Server crashed:
Try starting it again. If this does not work something is really broken.

## Python-Errors

#### Failed to load module
Check if you are in the rigth working directory (D:/workspace/IMONAS/scientifics). You can change it in Spyder in the upper right corner. 

#### ConnectionError: 
No device connected at any port.

ON Control-Computer: Check USB cable tho Triggerbox. Unplug it and plug it back in.