# K1JT WSPR

The K1JT WSPR program is the default go-to program for most operators [Ref: 7].  If you install this program on Windows you
will end up with a Windows executable, however, this hides the fact that the program is actually a Python user interface
talking to a Python extension (C/C++) which does the heavy work like encoding and decoding. When built and installed on the
RPi the Python user interface can be run directly as a Python script and this is the approach I take. I have modified the
Python code such that all necessary WSPR functions can be controlled externally from my script over a protocol known as UDP,
but more on that later.

Building and installing WSPR takes the lions share of the commands. If you can achieve that the rest should be a breeze.
It does not matter if the following means nothing to you just type the commands in sequence into a command window.

**Install base packages:**  
\>sudo apt-get install python3-pil python3-pil.imagetk python3-tk  

**Install pillow build dependencies:**  
\>sudo apt-get install python3-pil python3-pil.imagetk python3-tk libwebpmux1 mime-support tcl8.6-dev tk8.6-dev zlib1g-dev  

Note: Sometimes installing so many packages at once misses some from the list or fails and skips the rest. Better to install
each package individually as its more obvious if something goes wrong and you know exactly where you are.

**Update Pillow using pip3:**   
\>sudo pip3 install --upgrade pillow  

**Install WSPR dependencies:**   
\>sudo apt-get install subversion libportaudio2 portaudio19-dev libsamplerate0-dev gfortran cl-fftw3 hamlib-utils  
 
Decide where you want to put WSPR. Do not make the install directory as svn will do that. I suggest moving to /home/pi and
then WSPR will be placed in /home/pi/wspr.

**Checkout WSPR version 2.1:**   
\>svn co http://svn.code.sf.net/p/wsjt/wsjt/branches/wspr  

**Change to the wspr directory:**  
\>cd wspr  

You may get some warnings running these commands but providing there are no errors you should be fine.

**Configure WSPR:**   
>./configure --with-portaudio-include-dir=/usr/include –with-portaudio-lib-dir=/usr/lib/arm-linux-gnueabihf  

**Build WSPR (ignore manpage errors):**  
\>sudo make  

Raspbian has two versions of Python installed, version 2 which is the default (just type python) and version 3 (type python3)
which must be explicitly invoked. The basic WSPR build should work with version 3. However, if not don't worry, later we
overwrite the Python script with the modified version and this is coded for version 3.

**Run WSPR:**  
\>python3 wspr.py  

At this point you should have a standard WSPR window running and this will do everything WSPR version 2.1 was designed to do.


