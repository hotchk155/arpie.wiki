# User Guide
## General
This Arpeggiator project is unashamedly inspired by the RPG-8 module in Propellerheads Reason. I wanted to be able to take the fun of the Reason arp and put it in a small portable box, and this is the result. 

The control surface is very minimal, but can be quick to use once you get familiar with it. Basically each of the 12 "mode" buttons is like an item in a menu and pressing it changes the function of the 16 LEDs and switches (data entry controls) accordingly. This is all explained below.

## HOLD Switch
When activated, the current chord continues to play when controller keyboard keys are released (and MIDI note off received). A new chord is triggered when all previous notes are release and a new key is pressed. When HOLD is not active, play will stop when keys are released and the active arp sequence contains only the notes currently held.

## Activity LEDs
* 1. RX - MIDI information received via the input port
* 2. SYNCH - MIDI beat clock (internal or external synch)
* 3. TX - MIDI information being sent via the output port

## PATN (Pattern Edit)
This is the default display, and the one to which the Arp returns when you don't press anything for a while. You can return to this mode immediately by pressing PATN at any time. 

In this mode the LEDs display a pattern of 16 "notes" (LED on) and/or "rests" (LED off). You can toggle the LEDs on and off by pressing the data buttons.

When the Arp is outputting notes, the current position in the pattern is indicated by a bright LED. The position will increase from 1 to the current Pattern Length (PLEN) and will cycle back to the start. 
The pattern "overlays" the Arp sequence and allows a rhythmic pattern of "notes" and "rests" to be defined. When there is a "note" at the current pattern position the current Arp note plays, when there is a "rest", the Arp note does not play.

## PLEN (Pattern Length)
Press the PLEN button to edit the pattern length. This allows you to change the active length of the rhythmic pattern defined on the PATN display by pressing one of the buttons. When the pattern position passes this length it returns to step 1

## TYPE (Arpeggio Type)
This mode allows you to select the basic way in which the Arp sequence is built from a chord. It also contains some buttons which can be used to initialise a pattern with a single keypress. Starting from the left, the buttons have the assignments listed below. LEDs 1 through 5 also indicate the current arpeggio type

* 1. **UP** - notes of the chord are sorted into ascending order of MIDI note when arpeggiated
* 2. **DOWN**- notes of the chord are sorted into descending order of MIDI note when arpeggiated
* 3. **UP/DOWN** - notes of the chord are sorted into ascending, then descending order of MIDI note. If the arp sequence spans multiple octaves, all octaves are spanned on the way "up" before returning "down". The highest note is not repeated.
* 4. **RANDOM** - notes of the chord are placed into a random order for arpeggiation. If the arp sequence spans multiple octaves, the chord is randomised separately on each octave (not repeated).
* 5. **MANUAL** - notes of the chord are not reordered, so will be in the order they were received by MIDI.
* 14. **PATTERN RANDOMISE** - The rhythmic pattern (PATN mode) is randomised and its length (PLEN) is set to a random number.
* 15. **PATTERN CLEAR** - The rhythmic pattern (PATN mode) is cleared (all rests) and set to default 16 step length.
* 16. **PATTERN FILL** - The rhythmic pattern (PATN mode) is filled (all notes on) and set to default 16 step length.

## SHFT (Octave shift)
Transposes the entire arp sequence by whole octaves. The button assignments are:
* 1. **-3 Octave**
* 2. **-2 Octave**
* 3. **-1 Octave**
* 4. **No transpose**
* 5. **+1 Octave**
* 6. **+2 Octave**
* 7. **+3 Octave**

## SPAN (Octave Span)
Determine the number of octaves the basic arp sequence will be extended over. Button assignments are:<br>
* 1. **Span 1 Octave**
* 2. **Span 2 Octaves**
* 3. **Span 3 Octaves**
* 4. **Span 4 Octaves**
* 5. **Span 5 Octaves**

## RATE (Sequencer Beat Rate)
Selects the rate at which arp sequence notes are played (also controls the pattern play rate). The actual BPM is determined by the SYNC settings. The button mappings are
* 1. **One beat**
* 2. **Dotted half beat**
* 3. **Half beat**
* 4. **Dotted quarter beat**
* 5. **Quarter beat**
* 6. **Dotted eighth beat**
* 7. **Half beat triplet**
* 8. **Eighth beat**
* 9. **Quarter beat triplet**
* 10. **Eighth beat triplet**
* 11. **Dotted sixteenth beat**
* 12. **Sixteenth beat**
* 13. **Thirty-second beat**
* 14. **Sixteenth beat triplet**

## VELO (MIDI Note Velocity)
Controls the MIDI velocity of the notes output by the sequencer, buttons map to 0, 15, 23, 32 ...steps of 8... 127

## GATE (MIDI Gate Length)
Controls the gate length of the notes output by the sequencer as proportion of the current note length. 
Data button 16 means that one note is "tied" to the next (The note is not stopped until the next note is started, with the MIDI note off message being sent after the next MIDI note on)

## INST (Note insertion)
Extends the length of the arp sequence by repeating notes from the chord according to specific modes as defined below. This screen also has some options for inserting chords without a keyboard for demo purposes. The "Hold" switch must be enabled for this to work.
* 1. **No note insertion**
* 2. **Repeat the highest note between each arp note**
* 3. **Repeat the lowest note between each arp note**
* 4. **Repeat arp notes using "three steps forward, one step back"**
* 5. **Repeat arp notes using "four steps forward, two steps back"**
* 11. **Create a randomised chord**
* 12. **Insert C minor 7 chord**
* 13. **Insert C major 7 chord**
* 14. **Insert C7 chord**
* 15. **Insert C minor chord**
* 16. **Insert C major chord**

## SYNC (MIDI Synch)
This screen controls the arp MIDI clock
* 1. **Toggle generate internal clock (bright) / Receive external MIDI clock via SYNCH input (dim)**
* 2. **Toggle send MIDI clock to MIDI Output (bright) / Do not send (dim)**
* 15. **Decrease BPM for internal clock**
* 16. **Increase BPM for internal clock**

Other LEDS display the internal clock BPM in Binary Coded Decimal... LED4 = hundreds (0 = Off, 1 = Dim, 2 = Bright), LED5-LED8 = tens (binary), LED10-LED13 = units (binary). For example XX-DDDDB-BDDB-XX means 119 BPM (X = don't care, D=dim, B=bright)
Note that the internally generated clock is approximate. External clock can only be used if the MIDI synch circuit (PIC) is present.

## CHAN (MIDI Output Channel)
Controls the MIDI channel for output (1 through 16)

## TRAN (MIDI Output Transpose)
Transpose the MIDI output. LED4 is no transpose, so buttons represent -3. -2, -1, 0, +1, +2 through +12

## MIDI Panic
Hold the CHAN button for longer than 2 seconds to send NOTE OFF for every note (0-127) on the selected output channel