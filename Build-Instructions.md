When soldering a PCB, it generally helps to solder lower height components first. This stops the taller components getting in the way while we are working, and it lets us hold components in place for soldering by turning the board upside down on a flat surface and letting gravity be our third hand!

We will start with the base PCB (Printed Circuit Board), as shown below
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/DSC01828.JPG?raw=true">

Lets solder resistors R1, R2, R3 and R4. These are 220 ohm resistors which have a colour code of red-red-brown. In your kit the tape holding each set of resistors has been labelled with the resistor value.
Lets start by separating the four resistors from their tape and bending the legs as shown
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01830.jpg?raw=true">

Take a 220 ohm resistor and pass the legs through the holes in the board for resistor R1 (Resistors do not have a specific polarity and can be soldered "either way round"). 
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/DSC01833.JPG?raw=true">

Push the resistor flush to the board and bend the legs out slightly to hold it in place while you turn the board over to solder them.
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01834.jpg?raw=true">

Before you start soldering, make sure the tip of your iron is clean and up to temperature. Melt a little solder on to the tip to "tin" it. Use a soldering sponge or wire wool tip cleaner to remove excess solder leaving a thin bright silvery coating on the tip. 

Bring the tip of the iron to where the leg of the resistor emerges from the hole and, at the same time, bring the end of your solder wire to where the iron tip,resistor leg, and PCB hole all meet each other. Don't melt the solder directly on to the tip of the iron but rather melt it at the point where the iron tip touches the component leg. This should not longer than about 2-3 seconds. After applying the solder, remove the solder wire and continue to apply heat to the joint for about 1 second. You should see that the molten solder gets "sucked" into the plated PCB hole, forming a good  connection. Now remove heat and allow the joint to cool naturally for a few seconds (don't blow on it). The final joint should be bright and shiny, not dull or grey.

Use your wire wool tip cleaner or sponge to keep the tip of the iron clean. Clean excess solder from the tip every time you make a solder joint and re-tin it frequently. A clean, well tinned tip is the key to making good consistent solder joints.
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01835.jpg?raw=true">

Lets continue solder all the resistors that are fitted flat to the board. These are 
* R1, R2, R3, R4 - 220 Ohm (red-red-brown code) resistor
* R5, R6, R7, R8 - 1.5 kOhm (brown-green-red code) resistor
* R9, R10 - 10 kOhm (brown-black-orange code ) resistor
* R11, R12, R19, R20 - 1 kOhm (brown-black-red code) resistor

Your board should now look like this
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01839.jpg?raw=true">

Now lets add the diodes. Unlike resistors, diodes DO have a polarity and need to be soldered a specific way around. Both the diode and the symbol representing its location on the PCB show a thick line marking one end of the diode (the Cathode)
* D1 and D2 are small signal diodes in a tiny orange and black glass package. There is a black stripe on the cathode end which aligns with the stripe shown on the diode symbol on the board. Solder the diodes as you have resistors. Please note that diodes are a bit more heat sensitive than resistors - so don't cook them too long with the iron.
* D3 is a larger rectifier diode in a black and silver package. The same principle applies for aligning and fitting it.
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01841.jpg?raw=true">

Next we will add the crystal (X1) and the two 33pF ceramic capacitors C5 and C6 (These are marked with the code "33")
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01846.jpg?raw=true">

Solder the four 100nF ceramic capacitors (C1, C2, C3, C4). These have a "104" code. 
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01847.jpg?raw=true">

**NOTE:** An additional 100nF capacitor is provided that can optionally be soldered into position C9. This capacitor allows certain types of programmer to automatically reset the microcontroller for firmware uploads (so the RESET button does not need to be pressed manually). However not all programmers implement auto-reset and those that do can reset the microcontroller at inopportune times (such as when another USB device is plugged in to the computer). If in doubt, leave C9 off the board... you can always add it later.

Next we'll solder the power switch. I recommend placing it in the holes and turning the board upside down on a flat surface so that the weight of the board holds the switch in place. Solder just the middle pin, turn the board back over and ensure the switch is flush to the board and parallel to the edge (if not, re-heat the joint while pressing the switch down to the board). Finally solder the remaining 2 pins.
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01849.jpg?raw=true">

Now we will solder the diagnostic LEDs (LED1, LED2, LED3) to the board. I used green LEDs on the base board  and red LEDs on the control surface but feel free to mix and match the red and green LEDs as you like (but I advise against mixing them with the blue LEDs since those have quite different characteristics).

LEDs have two legs, one of which is longer than the other. The longer leg is the anode (+) terminal. 
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01852.jpg?raw=true">

Note the symbol printed on the PCB clearly marks which hole is for the anode (+) leg. Like other diodes, LEDs do have a polarity and will not work if they are soldered in the wrong way around. They will also be a bitch to desolder, so make sure you get them right first time :) Once again avoid cooking LEDs for too long as they can be damaged by excessive heating.
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01853.jpg?raw=true">

Solder the LEDs nice and flush to the board as shown.
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01854.jpg?raw=true">

Now we will add the IC (integrated circuit) sockets. These have a little notch at one end which indicates "this way up". You will also see the IC symbol on the board show a similar notch marking. Place the socket in the holes, aligning the notches. Strictly speaking a socket will work either way round, but the notch is a convention, there to help you when you come to insert the IC's into the sockets.
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01856.jpg?raw=true">

I recommend fitting the IC sockets one at a time. Turn the board over and solder two opposite corner pins of the socket. Now check the socket is flush against the board (you can re-heat the solder and press down if you need to adjust it). Once the socket is flush on the board, solder the remaining pins.
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01859.jpg?raw=true">

Solder the three 8 pin sockets and the large 28 pin socket. Note that sockets are not strictly essential since we could solder the ICs directly to the board. However sockets allow us to easily replace an IC and also save them from the soldering heat (IC's can be heat sensitive). Since IC's tend to be the most expensive and sensitive components of a circuit, it is always a good idea to invest in sockets for them.
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01860.jpg?raw=true">

We still have some resistors to solder. We have left them until now because we will solder them in a vertical arrangement. The remaining resistors are

* R18 - 220 Ohm (red-red-brown code) resistor
* R13 - 10 kOhm (brown-black-orange code ) resistor
* R14, R15, R16, R17 - 1 kOhm (brown-black-red code) resistor

We prepare them by bending one leg as shown below
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01861.jpg?raw=true">

Use the outlines printed on the board as a guideline to put the longer leg through the hole marked for the body of the resistor as shown below.
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01864.jpg?raw=true">

The component outlines alternate the orientation of each vertical resistor. This helps prevent the legs of the resistors touching each other.
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01865.jpg?raw=true">

Now we'll solder the transistor TR1. This is a small black component with three legs, and a D-shaped case, which helps us to correctly orient the legs. Start by slightly bending out the centre leg as shown.
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01867.jpg?raw=true">

The symbol on the PCB aligns with the D-shape package. Make sure you align it correctly - a transistor has a polarity and won't work if soldered in the wrong way around.
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01868.jpg?raw=true">

The transistor will stand a few mm above the board when soldered. Avoid overheating the transistor when soldering it.
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01870.jpg?raw=true">

Now solder one of the 6mm tactile switches to the RESET button position making sure its flush to the board (once again it helps to start by soldering just 2 opposite corner legs then checking position and adjusting if needed before soldering the other legs)
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01871.jpg?raw=true">

**NOTE** A 6-pin right angle header strip is provided that can be soldered to position ICSP1 (next to the reset switch). This allows a programmer to be plugged in to the board to upload new firmware to ARPIE without removing the control surface or microcontroller IC. However the header protrudes a few mm from the right edge of the board so attaching it is optional. If you dont have a programmer you may want to leave it off - you can always come back and add it later.

Next up, its the two electrolytic capacitors (C7 and C8). These have a specific polarity to observe. The anode (+) is the longer leg and also the capacitor package has a white band marking the cathode. 
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01877.jpg?raw=true">

The symbol on the board indicates the anode hole with a + symbol.
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01878.jpg?raw=true">

Next we'll solder the 20 way socket. Again it helps to use gravity to hold the part in place while soldering. 
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01879.jpg?raw=true">

Start with soldering just 1 centre pin, then turn the board over and ensure the socket is flush to the board and parallel to the bottom edge of the board. This is vital for it to mate up correctly with the connector on the control surface board.
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01881.jpg?raw=true">

Now solder the DC power socket, starting by soldering just one pin then checking and adjusting the position before soldering the remaining two pins
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01883.jpg?raw=true">

Place the 3 MIDI sockets in their holes and turn the board over. 
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01886.jpg?raw=true">

Start by soldering just the 2 centre pins of each socket so you can ensure it is flush to the board (Its important the the sockets are flat to the board to reduce strain on the solder connections when plugging/unplugging cables). When you are happy the sockets are flush, solder all remaining pins.
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01887.jpg?raw=true">

Now add the voltage regulator, as shown
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01891.jpg?raw=true">

Fit the battery holder, passing the three M2.5 bolts through the holes in the battery holder and corresponding holes in the board.
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01894.jpg?raw=true">

Fit nuts to the bolts and tighten before soldering the battery connections and trimming the legs
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01896.jpg?raw=true">

Now the fun starts! Our first sanity check is to insert a battery and ensure the power LED lights when we turn the slide switch on
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/DSC01899.JPG?raw=true">

Before we insert the ICs it is good to check the supply voltage to each. If you have a voltmeter, check the voltage between each pair of points shown below. Red is positive, Green is ground. In each case the voltage should be 5V when the battery power is on. You may see a small variation (e.g 5.02V) which is not a concern.
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01901.jpg?raw=true">

Turn off the power and carefully insert the PIC microcontroller (IC2) into its socket. Pay special attention to the notch on the end of the package, which should align with the corresponding notch on the board and socket. Switch on the power. LED2 next to the IC should blink rapidly 3 times, then settle into a cycle of one blink every 2-3 seconds.
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01904.jpg?raw=true">

Turn off power and insert the ATMega microcontroller (IC1) and the two 6N138 opto-isolators (IC3, IC4). The opto-isolators may have a "dimple" on their case in place of the the notch. Align the dimpled end of the IC with the notched end of the socket.
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01910.jpg?raw=true">

Turn on the power. LED1 should start a steady blinking. LED2 should blink as before.
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01915.jpg?raw=true">

Now use four M3 bolts to attach the four 25mm threaded pillars to the four corners of the board
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01917.jpg?raw=true">

Attach the rubber feet to the underneath of the board as shown. These are important to stop ARPIE scratching surfaces on which it is placed.
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01919.jpg?raw=true">

And so, on to the control surface! You will notice the the underside of the control surface board contains two pre-soldered surface-mount ICs and two small surface-mount capacitors. If these are missing or damaged let me know!
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01920.jpg?raw=true">

Turn the board over and start by inserting the sixteen 6x3mm tactile switches 
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01921.jpg?raw=true">

Turn over the board and solder a single pin of each switch. Ensure that each switch is completely flat against the board before soldering the second pin. Re-heat and press down with a thumb if you need to re-seat a crooked switch.
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01922.jpg?raw=true">

Now insert the 6x6mm tactile switches in their holes
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01924.jpg?raw=true">

Turn the board over and solder two opposite corners of each switch. Again the idea is to hold the component to the board while still giving us an opportunity to adjust it before we solder the other two pins and commit ourselves. Getting components totally flat to the board gives them mechanical stability and just looks a hell of a lot better!
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01925.jpg?raw=true">

After switches are completely soldered, use side cutters to trim the legs nice and short
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01928.jpg?raw=true">

Now insert the blue LEDs in the holes. PLEASE remember to check the polarity carefully. The longer LED leg is the (+) terminal and should pass through the hole in the board labelled +
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01929.jpg?raw=true">

I suggest that you bend the cathode LED flat to the back of the board while you solder the anode
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01931.jpg?raw=true">

Then trim the anode leg. Before you solder the cathode leg check the LEDs are flat to the board. WARNING: Getting the blue LEDs aligned consistently and flush to the board is probably the most important thing for making your ARPIE look cool vs it looking a bit of a mess! It is really worth spending time on this part. Believe me I speak from experience :-\
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01932.jpg?raw=true">

When the blue LEDs are soldered, add the four red indicator LEDs (or green if you took that road) 
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01934.jpg?raw=true">

Now the exciting bit.. start the drum roll... insert the 20 way long pin header strip into the socket on the base board. Orient it so the plastic support strip is at the bottom and push it down as far as it will go.
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01936.jpg?raw=true">

Place the control surface board on top of the standoff pillars so that the 20 way pin header emerges through the set of holes in the lower right of the control surface
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01938.jpg?raw=true">

Insert two of the M3 bolts to hold the board in the correct orientation
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01939.jpg?raw=true">

Solder the pins from the top and trim the excess legs with side-cutters (Wear eye protection - those bits of legs fly off like bullets!) 
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01941.jpg?raw=true">

Turn on the power - after a couple of seconds boot-up time, the blue LEDs should light up. This is a good time to ensure the LEDs are straight. If not you might still be able to reseat them with patience and care, but be careful of overheating the LEDs.
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01943.jpg?raw=true">

And finally - we are done. Get some MIDI gear plugged in an make some sounds!
<img src="https://github.com/hotchk155/arpie/blob/master/docs/images/Dsc01945.jpg?raw=true">
