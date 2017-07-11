# Making the RPi Ready

The first thing to say is that I have targeted the RPi 3 as it it a little more capable than the RPi 2, has built in Wi-Fi
and stocks of RPi 2 are probably getting on the low side. If you do have an RPi 2 lying around which you would like to use
then these instructions may not work as there are differences. There are also instructions on the web for the RPi 2 but it
builds an older version of WSPR that pre-dates the IQ capability.

The version of Raspbian used for the prototype system was Raspbian Jessie With Pixel. Due to the time lag between writing
this and publication Raspbian will undoubtedly have moved on. Earlier versions again may not work with these instructions.
It is likely that later versions will work correctly even if some steps become unnecessary due to updates to the components
involved.

For the initial setup you will need to attach a monitor, keyboard and mouse to the RPi.
There are many resources on the web for setting up and doing basic configuration of the RPi such as imaging an SD card,
setting up the network etc. so I won't repeat those here. It is a good idea to change the default computer name to one that
makes sense for the application, especially if you run several RPi's at the same time. You may also want to give it a static
IP address rather than let DHCP allocate an address. Both these steps make remote access easier. 

The following assumes that your RPi starts off in a good operational state.

## Base image

I find it convenient to do a basic configure of the system and then create an image so if anything goes wrong I'm not
starting completely from scratch. Due to the way imaging works if you take an image of say a 16GB card you may not be able
to apply it to another 16GB card without shrinking the image first (again instructions on the web but its not entirely
straight forward). One easy way around this is to build the system on say an 8GB card, copy the image and then apply it to
a 16GB card. You can always expand the image using the RPi configurator once it is written.

If you use Windows then Win32DiskImager does a good job and is easy to use. Browse the web for instructions for Linux or you
can even use the RPi to image itself.
After basic configuration, updates should be applied. Type the following into a command window. These may take a little while
to cook.  

\>sudo apt-get update  
\>sudo apt-get dist-upgrade  
 
It is much more convenient to be able to access your RPi by remote access from a PC rather than having a monitor, keyboard
and mouse permanently attached, and essential if the RPI is to be deployed away from the operating position. If you run
Windows then Remote Desktop is probably the preferred method. Otherwise TightVNC or even TeamViewer are other options. If
you don't want a full desktop then SSH is the way to go.

I presently run Remote Desktop from my Windows 10 PC and run xrdp on the RPi.
To install xrdp type the following into a command window on the RPi.  

\>sudo apt-get install xrdp   

You can now connect from your PC (RPi may need a reboot) using either the computer name or the IP address. Depending on your
network the computer name may or may not be recognised. This is where having a static IP address helps as otherwise you will
need to determine the DHCP address which will change periodically. You can now put your RPi anywhere you have a network
connection or a decent Wi-Fi signal.

Hint: If, every time you run a sudo command it complains about your computer name if you changed it, then edit /etc/hosts
and change the computer name there from its default.
