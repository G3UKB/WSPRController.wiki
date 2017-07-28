# WSPRController Script Engine

All the programs that have been installed together with some optional external hardware and radios can be orchestrated from
a text file containing commands to be executed. The capabilities of this are quite extensive and will continue to expand in
the future. I can only give a fairly brief introduction in this article as the script file can be complex and there are many
possible permutations.

Firstly to run a script file simply do the following. You may want to put this in a shell script so you can do a one click
startup.

Move to the Projects/WSPRController/python/controller directory:  
\> cd Projects/WSPRController/python/controller  

Execute the program with a given script file (note - use python3):  
\> python3 wsprauto.py ../scripts/wspr-seq-1.txt  

There are a number of sample script files in the /scripts directory. One is a test script wspr-test.txt. This is a good file to try,
especially for initial testing as it contains a set of commands for each category. All the commands are commented out except
the final COMPLETE: so you can uncomment and try each command and combination. The commands are not intended to provide RX or
TX operation, although some do, but rather to test correct operation at the command level.

The other files wspr-seq-n.txt provide both RX and TX operation. See the top of the file for the rig, freq, antenna combinations used.
Comment lines start with a # and may be interspersed freely in the script. Blank lines are ignored.

The following is an extract from the source code describing the command reportoir of the script engine.
  
***
    Command lines are of this form:
        Major command: [Params | Minor command] [param, param, ...]
        Minor command/params are comma separated
        
    Comments start with # in the first column and can only extend over one line.
        
    Command types:
      Control commands:
        SEQ         # Start a sequence
        ENDSEQ      # End of loop
        TIME        # Start a time banded section
        ENDTIME     # End a time banded section
        PAUSE       # Pause the script file
        MSG         # Output a message to the console
        TIMESTAMP   # Output a timestamp to the console
        MODE:       # Current mode and antenna
        COMPLETE    # Script complete
      Hardware commands:
        LPF         # Commands related to the LPF filters
        ANTENNA     # Commands related to antenna switching
        LOOP        # Commands related to the loop switching and tuning
        RADIO       # CAT commands to external radios
      Software commands:
        WSPR        # Commands related to WSPR
        WSPRRYPI    # Commands related to WsprryPi        
        FCD         # Commands related to the FunCubeDonglePro+
    
    Command lines:
      Control commands:
        SEQ: n      # Iterate to END n times. If n is -1 iterate for ever.
        ENDSEQ:     # Loopback to last SEQ while iteration < n
        TIME: start, end
                    # The commands banded by TIME and ENDTIME to be executed only between start, end time in hours
                    # 24 hour clock.
        ENDTIME:     SKIP to ENDTIME if time criteria not met
        PAUSE: n.n  # Pause execution for n.n seconds
        MSG: message# Output the message
        TIMESTAMP:  # Output a timestamp
        MODE: TX|RX, antenna
                    # TX or RX on the antenna is imminent. Required to select correct frequency.
        COMPLETE:   # End of script
      Hardware commands:
        LPF: band   # Where band is LPF-160/LPF-80/LPF-40 etc. Mapping is involved to relay activation.
        ANTENNA: SWITCH, source, dest
                    # Sets up a route between an antenna and a destination TX or RX capability.
                    # e.g. 160-80m-loop, FCDPro+. Mapping is involved to relay activation.
                    # see defs.py ANTENNA_TO_INTERNAL for antenna constants
        ANTENNA: SWR
                    # Checks current antenna SWR using the VNA.
        LOOP: INIT, % low_setpoint, % high_setpoint, % motor_speed, driver max speed_factor
                    # Initialise the loop tuner with offsets etc
        LOOP: BAND, antenna, extension
                    # Switch the loop to band, and extend the actuator to % extension.
                    # see defs.py ANTENNA_TO_LOOP_INTERNAL for antenna constants
        LOOP: ADJUST
                    # Micro-adjust tuning for lowest SWR using VNA
        RADIO:  CAT, radio, com_port, baud_rate
                    # Supported radios IC7100 | FT817, baud-rate. Must be executed to initiate CAT control.
                BAND, MHz
                    # Set the radio frequency to the WSPR frequency for BAND using CAT
                MODE, LSB|USB|...
                    # Set the radio mode using CAT
      Software commands:
        WSPR:   INVOKE                  # Invoke WSPR if not running. Must be running before any other WSPR command.
                RESET                   # Reset
                IDLE, on|off            # Set idle on/off, i.e stop RX/TX
                IQ, on|off              # Set IQ mode on/off. Must match audio selection.
                AUDIOIN, <descriptor>   # Set audio in to value of <descriptor>
                                            Must be same as value in dropdown i.e. '4 Microphone (4- USB Audio CODEC)'
                AUDIOOUT, <descriptor>  # Set audio out to value of <descriptor>
                                            Must be same as value in dropdown i.e. '11 Speakers (4- USB Audio CODEC )'
                BAND, B_160 etc ...     # Set band for reporting
                TX, on|off              # Set TX to 20% or 0%
                POWER, nn.nn, nn.nn     # Available, required. Adjust power output when using external radio TX
                CYCLES, n               # Wait for n receive cycles
                SPOT, on|off            # Set spotting on/off.
        WSPRRY: WSPRRY_OPTIONS, option_list    # Selection of -p -s -f -r -x -o -t -n. Must be set before START.
                WSPRRY_CALLSIGN, callsign      # Set callsign for tx data. Must be set before START.
                WSPRRY_LOCATOR, locator        # Set locator for tx data. Must be set before START.
                WSPRRY_PWR, power              # Set Tx power in dBm for tx data. Must be set before START.
                WSPRRY_START, f1, f2, f3, ...  # Start WsprryPi with the given frequency sequence and settings.
                WSPRRY_WAIT                    # Wait for WsprryPi to terminate
                WSPRRY_KILL                    # Uncerimoneously kill WsprryPi (this may not work on Windows)
                WSPRRY_STOP                    # Stop WsprryPI if running.
        FCD:                            # Set FCDPro+ attributes using fcdctl program
                BAND, band              # Set the FCDPro+ frequency to the WSPR band + IF offset.
                LNA, gain               # Set the FCDPro+ LNA gain, 0 == off, 1 == on.
                MIXER, gain             # Set the FCDPro+ MIXER gain, 0 == off, 1 == on.
                IF, gain                # Set the FCDPro+ IF gain, 0-59 dB.
                STATUS                  # Show status

***

## Example Scripts

***

    #============================================
    # wspr-seq-1.txt
    # TX - 160m,            80m  
    # RX -      80m, 40m,  
    #============================================  
    
    MSG: Starting WSPR script
    
    MSG: Initialise WSPR program
    WSPR: INVOKE
    PAUSE: 5
    WSPR: IDLE, on
    WSPR: TX, off
    WSPR: POWER, 10.0, 0.1
    WSPR: SPOT, off
    PAUSE: 5
    
    MSG: Initialise WsprryPi
    WSPRRY: WSPRRY_OPTIONS, -s, -o
    WSPRRY: WSPRRY_CALLSIGN, G3UKB
    WSPRRY: WSPRRY_LOCATOR, IO92wf
    WSPRRY: WSPRRY_PWR, 10
    PAUSE: 3
    
    MSG: Initialise Loop Controller
    LOOP: LOOP_INIT, 100, 900, 40, 400
    PAUSE: 3
    
    MSG: Initialise FCDPro+
    FCD: LNA, off
    FCD: MIXER, off
    FCD: IF, 0
    PAUSE: 3
    
    MSG:
    MSG:
    
    MSG: Set up pre-conditions for sequence
    MSG: Set antenna route 'loop to RPi (WsprryPi TX output)'
    ANTENNA: SWITCH, A_LOOP, SS_WSPRRYPI
    MSG: Set antenna route 'EFD to FCDPro+ (FCDPro+ RX input)
    ANTENNA: SWITCH, A_EFD_80_10, SS_FCD_PRO_PLUS
    MSG: Put WSPR in run mode
    WSPR: IDLE, off
    
    MSG:
    MSG:
    
    MSG: Iterate sequence for ever, requires Ctrl C to terminate
    SEQ: -1
    MSG: -----------Starting sequence----------------
    MSG:
    MSG: **Run WsprryPi TX on 160m**
    MSG: Wait for WsprryPi completion if still running...
    WSPRRY: WSPRRY_WAIT
    MSG: WsprryPi not running/exited
    MSG: Tune loop for 160m WSPR frequency
    LOOP: LOOP_BAND, LOOP-160, 565
    LOOP: LOOP_ADJUST
    MSG: Set LPF to 160m
    LPF: LPF-160
    MSG: Run two TX sequences followed by 2 transmission gaps
    WSPRRY: WSPRRY_START, 160m, 0, 0, 160m, 0, 0
    PAUSE: 5
    
    MSG:
    MSG:
    
    MSG: **Run WSPR RX using FCDPro+ IQ on 80m**
    MSG: Set FCDPro+ frequency. The IF offset is automatic for the selected band WSPR frequency.
    FCD: BAND, B_80
    MSG: Set WSPR running on 80m. WSPR details and IQ input must be pre-configured.
    MSG: Switch band to 80m (wait for WSPR to be IDLE)...
    WSPR: BAND, B_80
    MSG: Band switch completed
    WSPR: SPOT, on
    MSG: Wait for 3 RX cycles
    WSPR: CYCLES, 3
    
    MSG:
    MSG:
    
    MSG: **Run WSPR RX using FCDPro+ IQ on 40m**
    MSG: Switch band to 40m (wait for WSPR to be IDLE)...
    WSPR: BAND, B_40
    MSG: Band switch completed
    MSG: Set FCDPro+ frequency. The frequency offset is automatic for the selected band WSPR frequency
    FCD: BAND, B_40
    MSG: Wait for 3 RX cycles
    WSPR: CYCLES, 3
    
    MSG:
    MSG:
    
    MSG: **Run WsprryPi TX on 80m**
    MSG: Wait for completion if still running
    WSPRRY: WSPRRY_WAIT
    MSG: WsprryPi not running/exited
    MSG: Tune loop for 80m WSPR frequency
    LOOP: LOOP_BAND, LOOP-80, 305
    LOOP: LOOP_ADJUST
    MSG: Set LPF to 80m
    LPF: LPF-80
    MSG: Run two TX sequences followed by 2 transmission gaps
    WSPRRY: WSPRRY_START, 80m, 0, 0, 80m, 0, 0
    PAUSE: 5
    
    MSG:
    MSG:
    
    ENDSEQ:
    COMPLETE:

***

Lets take a walk through this file as it does contain a good cross-section of commands.

First up is the MSG: command. This will print the message text, as its useful to know what the script is doing and
particularly when its waiting for 'something' and when that 'something' has occurred. To output a blank line to indicate
the start of a different section a MSG: command with no text can be used.

    MSG: Initialise WSPR program
    WSPR: INVOKE
    PAUSE: 5
    WSPR: IDLE, on
    WSPR: TX, off
    WSPR: POWER, 10.0, 0.1
    WSPR: SPOT, off
    PAUSE: 5

This section first invokes the WSPR program and waits 5s for it to establish. It then sets the WSPR initial condition by
setting IDLE on, TX off  and SPOT off, in other words in a ready but not running state. We have TX off because we are not
going to use WSPR to do the transmission. The POWER setting is actually not used as its only relevant if WSPR is transmitting
. What it would do in this case is tell WSPR that the transmitter is set for a maximum output of 10w but we only want to
output 0.1w. This will then set the drive level from WSPR appropriately to keep the output down to 0.1w. Its worth
mentioning that the modifications to WSPR include automatic level control such that when switching bands the receive level
will automatically adjust to around 0db and checked every second so manual intervention is not necessary. Finally we wait
5s just to make the output more readable.

    MSG: Initialise WsprryPi
    WSPRRY: WSPRRY_OPTIONS, -s, -o
    WSPRRY: WSPRRY_CALLSIGN, G3UKB
    WSPRRY: WSPRRY_LOCATOR, IO92wf
    WSPRRY: WSPRRY_PWR, 10
    PAUSE: 3

This section initialises the fixed parameters that will be sent by WsprryPI. In this case we ask for (-s) self-calibration
via NTP and (-o) add a random frequency offset to each transmission. I then set my callsign and locator and finally the
power which is 10dBm. We wait 3s just to make the output more readable.

    MSG: Initialise Loop Controller
    LOOP: LOOP_INIT, 20, 900, 40, 400
    PAUSE: 3

This above section initialises my loop controller.

    MSG: Initialise FCDPro+
    FCD: LNA, off
    FCD: MIXER, off
    FCD: IF, 0
    PAUSE: 3

This section initialises the FCDPro+ and simply sets all gains to minimum.

    MSG: Set up pre-conditions for sequence
    MSG: Set antenna route 'loop to RPi (WsprryPi TX output)'
    ANTENNA: A_LOOP, SS_WSPRRYPI
    MSG: Set antenna route 'EFD to FCDPro+ (FCDPro+ RX input)
    ANTENNA: A_EFD_80_10, SS_FCD_PRO_PLUS
    MSG: Put WSPR in run mode
    WSPR: IDLE, off

Getting ready to run a sequence of commands this section sets up the pre-conditions. The two ANTENNA commands set up routes
within my antenna switch between my loop controller and the RPi and between my 80-10m wire antenna and the FCDPro+. Finally
this starts WSPR receiving by turning off IDLE.

We now have 3 sections which are executed in a continuous loop between 'SEQ -1' and ENDSEQ. Taking each of these in turn.

    MSG: Iterate sequence for ever, requires Ctrl C to terminate
    SEQ: -1
    MSG: -----------Starting sequence----------------
    MSG:
    MSG: **Run WsprryPi TX on 160m**
    MSG: Wait for WsprryPi completion if still running...
    WSPRRY: WSPRRY_WAIT
    MSG: WsprryPi not running/exited
    MSG: Tune loop for 160m WSPR frequency
    LOOP: LOOP_BAND, LOOP-160, 33
    LOOP: LOOP_ADJUST
    MSG: Set LPF to 160m
    LPF: LPF-160
    MSG: Run two TX sequences followed by 2 transmission gaps
    WSPRRY: WSPRRY_START, 160m, 0, 0, 160m, 0, 0
    PAUSE: 5

This section, as the MSG indicates is a transmitting section on 160m. We first WSPRRY_WAIT which will wait for WsprryPi to
complete if running. Clearly the first time through it won't be but on subsequent iterations it could be so we don't want
to start a new transmission while the last one is still running.

Next we tell the loop controller to switch to the 160m loop and tune to a previously determined set point for the WSPR
frequency. The LOOP: LOOP_ADJUST switches the antenna to the VNA and does a fine tune for minimum SWR.Then we switch
in the 160m LPF and then start WsprryPi on 160m with two transmission gaps.

    MSG: **Run WSPR RX using FCDPro+ IQ on 80m**
    MSG: Set FCDPro+ frequency. The IF offset is automatic for the selected band WSPR frequency.
    FCD: BAND, B_80
    MSG: Set WSPR running on 80m. WSPR details and IQ input must be pre-configured.
    MSG: Switch band to 80m (wait for WSPR to be IDLE)...
    WSPR: BAND, B_80
    MSG: Band switch completed
    WSPR: SPOT, on
    MSG: Wait for 3 RX cycles
    WSPR: CYCLES, 3

While WsprryPi is transmitting on 160m we can receive on another band without risk of blocking as the TX power is very low
and the antennas are well separated. In this section then we set FDCDPro+ frequency to the 80m WSPR frequency. The 12KHz IF
offset is automatically subtracted. We then tell WSPR to switch to the 80m band. This switch will wait for the gap after a
receive cycle before switching and allowing the script to continue. We then turn on SPOT which tells WSPR to upload spots
to WSPRNet. Finally we wait for WSPR to complete 3 receive cycles before the script continues.

    MSG: **Run WSPR RX using FCDPro+ IQ on 40m**
    MSG: Switch band to 40m (wait for WSPR to be IDLE)...
    WSPR: BAND, B_40
    MSG: Band switch completed
    MSG: Set FCDPro+ frequency. The frequency offset is automatic for the selected band WSPR frequency
    FCD: BAND, B_40
    MSG: Wait for 3 RX cycles
    WSPR: CYCLES, 3

When WSPR completes its cycles on 80m we do the same on 40m and again wait for 3 cycles.

    MSG: **Run WsprryPi TX on 80m**
    MSG: Wait for completion if still running
    WSPRRY: WSPRRY_WAIT
    MSG: WsprryPi not running/exited
    MSG: Tune loop for 80m WSPR frequency
    LOOP: LOOP_BAND, LOOP-80, 18
    LOOP: LOOP_ADJUST
    MSG: Set LPF to 80m
    LPF: LPF-80
    MSG: Run one TX sequence followed by 2 transmission gaps
    WSPRRY: WSPRRY_START, 80m, 0, 0
    PAUSE: 5

In the final section we switch transmission to 80m as we know WSPR is now receiving on 40m so there is no conflict. Once
complete the whole thing repeats for ever. In this case we need to Ctrl+C to stop the script.

This was a fairly simple script but I think it can be seen the we could have many more bands involved as well as external
radio equipment on CAT control. We can set several iteration loops and nest loops if required. We can also have timed sections, for
example a 160m timed section could be run only during the evening. The main thing is to ensure that synchronisation is
included at appropriate points to avoid conflicts.

**Please be aware of your licensing conditions when running automated sequences.**
