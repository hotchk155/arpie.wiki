### OK I built it - so what now? How do I know if its working?
If you wish to run on a PP3 battery: Insert the battery and ensure nothing is connected to the DC input socket.

If you wish to run on a DC suppy: Ensure the supply is a centre-positive 2.1mm barrel with a voltage of between 7 and 15V

Switch on power using the switch on the left edge of the lower board. Slide the switch towards the back to switch on.

* Power indicator LED3 should light immediately
* Within a couple of seconds all blue LEDs should illuminate and the CLK indicator LED should start blinking
* Diagnostic indicators LED1 and LED2 on the lower board should blink occasionally
* Press each of the data buttons below the blue LEDs in turn (don't press any other buttons yet). You should be able to toggle each blue LED on and off by pressing the button below it.
* Press and release the HOLD switch. The HOLD LED should toggle on and off. 
* Switch HOLD on and press the INST switch. The display on the blue LEDs should change so some LEDs are off some are dimmer or brighter than usual. Within a couple of seconds of pressing INST, press the data button below rightmost LED. The TX button should start blinking.
* Press each menu button PLEN, MODE, SHFT, SPAN, RATE, VELO, GATE, INST, SYNC, CHAN, TRAN in turn. Each time you press a button the display on the blue LEDs should change.
* Press PLEN then PATN - pressing PATN should toggle back to the default display

If all the above tests work, things are looking pretty good! Now we just need to check out the MIDI side of things...

* Connect a MIDI keyboard to the DIN socket below the RX (receive) LED.
* Ensure HOLD is off and press some keys on the MIDI keyboard. Assuming the keyboard is configured to send MIDI notes, and it is connected correctly, the RX light should blink as notes are pressed and release. While notes are held, the TX light should blink and the pattern display should show a moving pointer (brighter blue LED)
* Connect a synth or sound module to the DIN socket below the TX (transmit) LED. Assuming default settings, ARPIE transmits on channel 1, so make sure you are set up to receive on this channel.
* Hold a chord on the MIDI keyboard and ARPIE should arpeggiate this to the synth

All good? Excellent. The one last test is of the MIDI synch input (the DIN socket below the CLK LED)

* Connect a device which can send MIDI synch to the CLK socket on ARPIE and ensure the device is set up to send MIDI clock messages.
* Hold down the SYNCH button for 5 seconds. Ensure the fifth blue LED is showing brightly on. If not, press the button below it to toggle it (default settings will have this setting on). Wait a few seconds for ARPIE to revert back to the main display
* Press SYNCH again and now press the button below the leftmost LED. The LED should light brightly and the CLK LED should stop blinking
* Now start up your MIDI clock source device. ARPIE's CLK LED should blink while the external clock is running and stop when it is not running

If all the above works - congratulate yourself - you just built your own MIDI arpeggiator!

### Troubleshooting
coming shortly..