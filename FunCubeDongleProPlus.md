# Building and Installing the HID program

The FCDPro+ is controlled by HID (Human Interface Device) commands in the same way that other devices like keyboards and the
mouse are controlled. This means that no special device drivers are required. 

In order to be able to configure the FCD it has to be sent appropriate commands using the HID interface. There are a few
programs capable of doing this but I chose to use fcdctl. This is the command line program that is integrated into
WSPRController. There are a few steps to take in order to build the program and configure the HID interface rules for the
FCD.

**Install dependencies:**
If you don't have 'git' on your system then -
\> sudo apt-get install git
Install the USB driver -
\> sudo apt-get install libusb-1.0-0-dev

Set up dev rules for Funcube dongle pro and pro+ -  
\> wget https://raw.github.com/csete/qthid/master/funcube-dongle.rules  
\> sudo cp funcube-dongle.rules /etc/udev/rules.d/  
\> wget https://raw.github.com/csete/qthid/fcdpp/funcube-dongle-proplus.rules  
\> sudo cp funcube-dongle-proplus.rules /etc/udev/rules.d/  

**Move to the Projects directory:**  
\>cd Projects  

**Get the fcdctl source:**  
\>git clone https://github.com/csete/fcdctl.git fcdctl

**Move to the fcdctl directory:**  
\>cd fcdctl  

**Build fcdctl:**  
\>make fcdpp  

**Run fcdctl to establish correct installation:**  
Don't forget the ./ needed in Linux to run from the current directory.  
\>./fcdctl (should give usage)  

# Updating the Firmware

By default the FCDPro+ runs with a 192KHz bandwidth. This is just too much for the poor old RPi and it will fail to
initialise. There is unfortunately no way to change this without installing new firmware. This isn't nearly as painful
as it sounds. You need to do the following on a PC, not on the RPi. Insert the FCD into any USB port on your PC.

From http://www.funcubedongle.com/?page_id=1225 download FCD+ Frequency Control Program v2.002 (Executeable).  
From http://www.funcubedongle.com/?p=1647 download bootloader/upgrade program.  
From  http://www.funcubedongle.com/?p=1647 download the 48KHz firmware.

Run FCHID2.002.exe, insert FCDPro+. When this is recognised click on bootloader mode.  
The  FCHID2.002.exe should now not recognise the FCD as its in bootloader mode.  
Run FCHIDBL2.001.exe which should find the FCD. Click on open file and point to the firmware file for 48KHz.  
Click on write and ensure it finishes with 'verified'.  

You can also download the 192KHz file to revert as and when required. 
The FCD should now be happy to run up on the RPi and you can test fcdctl to make sure it is listening. From the usage output
when you ran fcdctl as above try some of the commands, such as setting the frequency.
