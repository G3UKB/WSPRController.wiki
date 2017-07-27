# Ancilliary and External Hardware

The Script Engine has commands relating to antenna switches, loop tuners and VNA's as well as external radio hardware.
Much of this is home brew equipment and software and therefore is probably of little relevance to others. However, if
you have similar hardware that can be computer controlled then the hardware interface modules are all in the \Common project
area as these are used by the relevent applications as well as the Script Engine. It should be possible to replace these
hardware interfaces with your own without changing their application programming interface (API) from the Script Engine.

The external radio control is worth discussing however. At present the CAT control is bespoke software in \Common\python\cat.py.
Although this only covers the required commands for the FT817ND and the IC7100 it should be easy to modify for other radios and
may well work for other Yaesu and ICOM radios.

The following script exercises just the IC7100 using K1JT's WSPR for both RX and TX. This script can be combined with others to
run different radio/antenna combinations using the internal or external hardware.

    #====================
    # wspr-seq-7.txt
    # TX IC7100 - 40m,
    # RX IC7100 -      40m
    #====================
    
    MSG: Starting WSPR script
    
    MSG: Initialise WSPR program
    WSPR: INVOKE
    PAUSE: 5
    WSPR: IDLE, on
    WSPR: TX, off
    WSPR: POWER, 10.0, 0.1
    WSPR: SPOT, off
    PAUSE: 5
    
    MSG:
    MSG: Set antenna route 'EFD to IC7100 Ant 1'
    ANTENNA: SWITCH, A_EFD_80_10, SS_IC7100
    PAUSE: 3
    MSG:
    MSG: Set the CAT parameters
    RADIO: CAT, IC7100, /dev/ttyUSB0, 19200
    PAUSE: 3
    MSG:
    MSG: Set the radio band and mode
    RADIO: BAND, B_40
    RADIO: MODE, MODE_USB
    PAUSE: 3
    MSG:
    MSG: Setup WSPR IQ off and audio in/out devices
    WSPR: IQ, off
    WSPR: AUDIOIN, "3 USB Audio CODEC: - (hw:2,0)"
    WSPR: AUDIOOUT, "3 USB Audio CODEC: - (hw:2,0)"
    MSG: Set band, TX on, power reduction and spot on
    WSPR: BAND, B_40
    WSPR: TX, on
    WSPR: POWER, 10.0, 0.1
    WSPR: SPOT, on
    WSPR: IDLE, off
    
    MSG:
    MSG: Waiting for cycles as WSPR is in charge now
    SEQ: -1
    WSPR: CYCLES, 1
    MSG: RX cycle completed 
    ENDSEQ:
    
    COMPLETE:
    
A lot of the above uses the same commands as the previously explained script. I will address the differences here.

    WSPR: POWER, 10.0, 0.1
    
The IC7100 has been set back to 10% power which should give a maximum power out of 10W. The first parameter
therefore tells the engine the power output. The second parameter tells the engine to adjust the audio level such
that the power output is reduced to 100mW. It then calculates the reduction required and sets WSPR to this level.

    MSG: Set the CAT parameters
    RADIO: CAT, IC7100, /dev/ttyUSB0, 19200
    PAUSE: 3
    MSG:
    MSG: Set the radio band and mode
    RADIO: BAND, B_40
    RADIO: MODE, MODE_USB
    PAUSE: 3
    
This next set of commands first connect to the radio over CAT. The parameters to connect will depend on your system but
for the RPi /dev/ttyUSB0 will usually be the correct port. Other parameters are the radio type and baud rate. Assuming
the connect was successful we set the band and the mode.

    MSG: Setup WSPR IQ off and audio in/out devices
    WSPR: IQ, off
    WSPR: AUDIOIN, "3 USB Audio CODEC: - (hw:2,0)"
    WSPR: AUDIOOUT, "3 USB Audio CODEC: - (hw:2,0)"
    
The final set of commands sets IQ mode off and sets the audio input and output devices. These names will depend on the
audio hardware. In this case these are the devices that my IC7100 direct USB connection shows. The format must be exactly
as in the drop down list in the WSPR program so run it manually to obtain these names. Note that the device number is part
of this string and due to the way WSPR parses this the spaces are important.

    MSG:
    MSG: Waiting for cycles as WSPR is in charge now
    SEQ: -1
    WSPR: CYCLES, 1
    MSG: RX cycle completed 
    ENDSEQ:
    
The last block just loops, putting out a message as each RX cycle completes. This is necessary as if the script falls off
the end the program will close the session.
