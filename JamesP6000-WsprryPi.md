# JamesP6000-WsprryPi - WSPR RPi Transmitter

For the TX side this option currently uses the JamesP6000 branch of WsprryPi. This clever piece of software uses the RPi PWM
peripheral to time the frequency transitions. It outputs around 10mW (+10dBm) and if you have never tried such low power you
will be surprised how far it can get, as always of course, dependent on the antenna you use. There are some dos and dont's
around the usage and a good read of the information on the site is a must before attempting to transmit. In essence the most
important points are to use a good quality adequate power supply, and to always use a blocking capacitor, and a low pass
filter for every band you intend to use.

If using the authors WSPRController script engine then this as coded uses the relay module to select filters on the
SotaBeamsLPF board. The connections for this are given in the following table. Connect the numbered relay outputs
across the input and output links for each band and connect the GPIO pins to the relay board according to the table. The
relays do not take much current and they are 5v (if you have the 5v module) so the board can be powered from the RPi. The
link to the far side of the board should be set for internal power and VDD and GND connections made to the RPi. The
connections are arranged to give minimum cable lengths as ideally these relays should be much closer to the switching points.

<
Band   Relay ID   GPIO pins  
160m   3, 6       13, 21  
80m    2, 5       6, 20  
40m    1, 4       5, 26  
>

**Installing the software:**

**Move to the Project directory:**  
\> cd Projects

**Get the WsprryPi software:**  
\> git clone https://github.com/JamesP6000/WsprryPi.git

**Move to the WsprryPi directory:**  
\> cd WsprryPi

**Build and install the software:**  
\> make  
\> sudo make install  

**Run the program to test the installation:**  
\> wspr – help

Feel free to play with the transmission side. The help should be sufficient to figure out the correct commands. Select the
appropriate filter, manually if using the SotaBeams board, attach an antenna and try a few TX cycles. Checkout WSPRNet to
see where your signal is getting to.
