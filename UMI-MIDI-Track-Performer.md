# EMR MIDITRACK PERFORMER – Instruction Manual

**Electromusic Research**

For use with the BBC B 32K Microcomputer, EMR Interface Unit and MIDI-equipped musical instruments.

> Copyright 1984 by Electromusic Research. All rights reserved by Electromusic Research.
> No part of the Booklet or enclosed Cassette may be copied, reproduced or transmitted by any means whatsoever without the written permission of Electromusic Research, 14 Mount Close, Wickford, Essex SS11 8HG, England.

*Key notation used in this manual: `<KEY>` indicates a key pressed on the BBC micro. `<0>` is the number zero; `<O>` is the letter O.*

---

## Contents

- [Introduction to MIDITRACK](#introduction)
- [Hardware Requirements](#hardware-requirements)
- [Setting Up](#setting-up)
- [Operation](#operation)
- [Track Merge](#track-merge)
- [Punch-In](#punch-in)
- [Upper Screen Features](#upper-screen-features)
- [Lower Screen Features](#lower-screen-features)
- [Disk/Cassette Storage of Pieces](#diskcassette-storage-of-pieces)
- [Special Commands](#special-commands)
- [Getting Started](#getting-started)
- [Recording](#recording)
- [Playback](#playback)
- [Command Summary](#command-summary)
- [Expanding MIDITRACK](#expanding-miditrack)

---

## Introduction

Welcome to EMR MIDITRACK – an innovative and expansive system that enables music to be recorded step by step or played live on MIDI instruments. In addition, the total system embraces many of the requirements of today's musician – the **MIDI EDITOR** for modifying recordings or instrument voice programs, the **MIDIBANK** for instrument sound storage and retrieval, the **MIDI NOTATOR** for printed music notation, and **MIDI VU-MUSIC** for visual performance displays.

The combination of MIDITRACK PERFORMER software for use with the BBC B microcomputer and an EMR MIDI interface unit represents a major new direction for musicians – the use of a home computer to simulate the control of an 8-track digital tape recorder. In fact, the computer can provide exciting new areas of recording control when used with MIDI-equipped instruments such as keyboards, guitars, effects processors and rhythm units etc.

Even more significant is that all the subtle nuances of your playing, whatever your style from rock to classical, can be realised using MIDITRACK PERFORMER – previously restricted to systems costing thousands of pounds. Yet the control possibilities and music storage will enable full length pieces to be recorded, in exact timing with your rhythm unit.

There are several ways in which you can be using the PERFORMER system depending on the number of musical instruments you have and, apart from certain rhythm units and sequencers, these will need to be equipped with a new type of control called MIDI (meaning Musical Instrument Digital Interface). Already most musical instrument manufacturers have employed MIDI control and this has dramatically extended the music making possibilities of electronic instruments, from keyboards to guitar controllers, rhythm units, effects processors and sequencers.

The EMR MIDI interface connects between the BBC B and one or more MIDI-equipped instruments, passing the coded information back and forwards in order to record your music and play it back by means of the MIDITRACK PERFORMER software program on disk or cassette.

Also, since many rhythm units have an "external clock" output, this can be connected to the "Clock Start/Stop" input on the EMR interface to replace the BBC B's internal timing that normally runs the Performer system. By linking in this way, drums and your music can be recorded and played together, and started or stopped by the rhythm unit (or its footswitch). Alternatively, MIDI-controlled rhythm units can be run from the MIDI OUT socket on the interface, starting and stopping with the music automatically either from the BBC B or an external rhythm unit as described.

Each of the 8 tracks on the PERFORMER can take all the playing "information" from a MIDI instrument – this could be a home keyboard or polyphonic synthesiser, a guitar controller, a live drum solo on a MIDI rhythm unit, or even an effects unit for controlling echo or reverberation.

At the present time, the amount of coded information that can be transmitted or received by a MIDI instrument will vary from one instrument to another, even from the same manufacturer. In other words, your choice of MIDI instrument will be important if you want to use the full potential of a micro system like the PERFORMER. Some keyboards will only send notes played down the MIDI cable – a standard hi-fi cable with 5-pin DIN sockets at both ends – while others will allow most of the controls you would play in performance to be recorded as well, including key touch, preset sound changes, pitch bend, modulation wheel, portamento, key pressure etc. It is also possible that the specification of a particular instrument in terms of its permissible tempo range etc. may be exceeded by this software.

Once your piece is recorded with the PERFORMER, it can be played back over a large tempo range without changing pitch, started from any bar with your specified time signature and transposed track by track. A "metronome" note can be sounded on your instrument to keep track of the main beat for you to play along to. If the MIDI instrument has "Channel" assignment, you can send individual tracks to a particular channel to be played back only by the instrument(s) set to that channel. This enables a number of instruments to play their own parts, just as if you are controlling a whole band or orchestra!

The simplest way to use the Performer is to have one MIDI keyboard connected to the BBC B via the EMR interface. Each recorded track can then play as many notes at once as your keyboard will allow – this is usually 4, 6, 8 or 16 notes. Provided you don't exceed the number of notes available, you can share these amongst tracks, giving for example, a bass line on track 1, melody line on track 2, 4-note chords on track 3, and so on. During playback with the PERFORMER, you'll need a mixer if you're recording more than one instrument and a conventional tape or cassette recorder if you wish to make an audio recording of your performance. Of course, the full potential of MIDI is realised when you have several instruments connected – in the case of keyboards, you only need to have one "master" instrument with a music keyboard, while others could be instrument modules or anything able to be controlled by MIDI.

Then your home computer can become a major "control centre", taking on the role of a digital multitrack recorder and playback machine for a solo performance that can be stored or recalled on disk or cassette. With the BBC B, it is possible to record at least 10 minutes of music, from a dynamic drum solo to a classical sonata, or even a dramatic full orchestra of MIDI instruments in a concert hall environment. By making full use of the Performer's unique "Arrange" feature, parts of a piece can be recorded and then arranged to play up to 64 combinations of tracks – lasting an hour or more!

Recording studios benefit tremendously from this system as the musician can now come to the studio with a prepared piece, ready for further editing, adding other musicians' tracks and doing the final mixdown, saving considerable studio time.

On stage, the MIDITRACK PERFORMER comes into its own, not just as a versatile "realtime" performance tool, but as a quickly accessible system through its single screen control.

In education, the system gives the student, from primary level upwards, valuable practical experience of composing through multitracking, playing parts together, making accompaniments for instrumental rehearsal, musical form, transposition, time signatures and other important music theory elements, as well as the correct execution of performance techniques.

Finally, it is in the home that micro music will become a fascinating and creative way to enjoy using your BBC B..... with the aid of EMR's MIDITRACK PERFORMER.

---

## Hardware Requirements

The following hardware equipment is required to operate MIDITRACK PERFORMER:

- 1 BBC B 32K microcomputer with an operating system 1.2 (or higher).
- 1 Cassette Recorder suitable for use with the BBC B if you're using the Performer on cassette.
- 1 BBC B compatible Disk Drive able to handle 40 track disks if you're using the Performer on disk.
- 1 EMR BBC B MIDI Interface Unit IUB-1 for direct connection to the User port and 1MHz bus on the underside of the BBC B micro.
- MIDI-equipped instrument(s)
- 5-pin DIN to 5-pin DIN 45 degree connecting cables (but not "mirror-wired" type). These are obtainable ready-made from most shops selling hi-fi products or as individual parts from electronic component stores.

### Optional

- Roland/Korg Rhythm Units/Sequencers/Microcomposers with SYNC OUT, to connect to CLOCK START/STOP on the Interface Unit.
- MIDI-equipped Rhythm or Effects Units, connected to MIDI OUT 1 or 2 on the Interface Unit.
- Other programmable drum units and sync-to-tape can be utilised with an optional unit, the EMR MIDI SYNC-TAPE. Analogue synths can be controlled via the EMR MIDI-ANALOGUE converter.
- A low cost MIDILINK unit is also available that gives 6 MIDI THRU (OUT) sources from one MIDI IN.

The EMR MIDITRACK PERFORMER for the BBC B consists of two main items: a software pack, with this manual and a disk or cassette containing the operating program and demonstration pieces, and an EMR Interface Unit IUB-1.

---

## Setting Up

1. With the BBC B switched off, connect the EMR Interface Unit IUB-1 to the computer by means of its two cable plug sockets. Insert the sockets by lifting the front of the BBC B and inserting the connector on the small 20-way cable into the USER PORT and the connector on the 34-way cable into the 1MHz BUS – make sure that the coloured line on each cable is on the right. Avoid forcing the connection and present the socket squarely onto the pins. The interface should be positioned to the right of the BBC B by folding the cables twice at 90 degrees.

2. Use connecting cable with 5-pin DIN sockets at each end (as described earlier) to connect one or both of the MIDI OUT sockets on the Interface Unit to MIDI IN on MIDI-equipped instruments (including rhythm or effects units).

   Instruments may be linked in one "line" by connecting MIDI OUT on the Interface to MIDI IN on your first instrument. Then the next cable is taken from MIDI THRU on your second instrument (if provided) to MIDI IN on a further instrument, and so on. If more than 2 MIDI instruments are to be connected and no MIDI THRU sockets are available, then you'll need the EMR MIDILINK (1 IN, 6 THRU) unit.

3. For external clock timing control of the MIDITRACK PERFORMER during record and playback, connect a 5-pin DIN cable to CLOCK START/STOP (IN) on the Interface Unit and to SYNC OUT on Roland instruments (rhythm units, microcomposers, sequencers) or to Korg (DIN) SYNC.

   In this way, the whole system setup can be started and stopped from the external unit's footswitch! (The clock timing base is 24 clocks per quarter note and normal input is at TTL level.)

   For more professional applications, an economical add-on clock converter and Sync-to-tape unit is available from EMR as an option, handling clocks on Linndrum, Oberheim, Emulator etc as well as providing variable speed click track on Fostex or Teac multitrack machines.

4. For basic operation of the PERFORMER program, connect a MIDI-equipped keyboard to the Interface Unit with two 5-pin DIN leads: Keyboard MIDI IN to Interface MIDI OUT 1 or 2, and Keyboard MIDI OUT to Interface MIDI IN.

5. Re-check connections, then switch on instruments, followed by the BBC B micro. If the BBC B does not start up correctly or the Interface "DATA IN" LED does not light when you play a key on your instrument connected to MIDI IN, then you have almost certainly linked up incorrectly and should switch off immediately and re-check.

6. Insert the EMR Softmusic "MIDITRACK PERFORMER" disk or cassette into your disk drive (40 track) or cassette recorder respectively.

7. **CASSETTE USERS:** Load the program by typing: `CHAIN "EMR"` followed by `<RETURN>` key. Each side of the cassette contains the operating program, followed by 2 demonstration pieces. Loading time is around 4 minutes and is complete when the main screen display appears (titled "EMR MIDITRACK PERFORMER V1.1"). Stop the tape at this point.

8. **DISK USERS:** The program and demonstration pieces are contained on Drive 0 and the disk is formatted for 40 tracks. Drives 1-3 may also be used for saving and loading your music pieces from the main program, but do not attempt to save any further music on the program disk – use another disk for this purpose. To access these other drives, you must first call them with CATALOGUE (`*` on the display).

   The MIDITRACK PERFORMER program is loaded automatically by typing `*EMR` followed by `<RETURN>`. (Notice the use of `< >` to indicate a micro key pressed with this name.)

> **Warning:** Avoid pressing the `<BREAK>` key as this will definitely erase your music. Always take care of your PERFORMER program disk – in the event of damage contact EMR for replacement.

---

## Operation

All the control operations are carried out using the main screen display on completion of loading. The upper section of the screen shows the settings for TRACK 1-8 during recording and playback from left to right: PLAY, CHANNEL, PITCH, LOOP, CONTROL and MODE. Any of the locations on this 8 x 7 "window" may be accessed by means of the BBC B cursor keys (LEFT, DOWN, UP, RIGHT). Some locations also require the use of the `<0>` (zero) key to make an entry.

The middle "window" display has various commands that are simply called by pressing the capital letter indicated. In the blue section these are:

- **G** = time siGnature
- **Y** = no. of plaYs
- **C** = Count-in beats
- **T** = Tempo set for playback or record
- **M** = Metronome output (Yes or No)
- **K** = clocK setting (E = External clock and I = Internal clock)
- **B** = start Bar on playback only
- **X** = teXt input or display

Also shown in this section in red is **Z** = ZAP or system reset.

The green section also has commands you can call:

- **S** = Save
- **L** = Load
- **V** = Verify
- **D** = Delete
- **A** = Arrange
- **\*** = Catalogue
- **N** = auto Note correction (0 = off, 1-24)

The white section in between shows the final stop bar number reached during recording of the last (or latest) track or during playback and the actual number of memory storage "events" still FREE (maximum 15904). Both these are not user-accessible. It also contains the command Editor and by pressing `<E>` calls the EMR EDITOR program (available separately). This enables MIDITRACK COMPOSER and PERFORMER tracks to be linked, played, notated, edited step by step, etc.

Playback can be called from most screen positions immediately by pressing `<P>`, but record can only take place with the cursor positioned on a track number. When a jump to the upper window is required, it can be done by simply pressing the "UP" cursor control key. Punch-in is also available on record by pressing `<P>` instead of `<Y>`(Yes) or `<N>`(No).

Finally, during record or playback, the `<` key will slow down the tempo and the `>` key will speed up the tempo, either by tapping or holding down (the use of the `<SHIFT>` key is not required). Recording or playback is stopped at any time by pressing the SPACE BAR (and the screen will update automatically).

When a command is made, the bottom window prompts your entry and more than single character entries require the `<RETURN>` key to be pressed afterwards. If you make a mistake during typing in of an entry, you can use the `<DELETE>` key in the normal way to make a correction. This area also shows that you are "PLAYING" back or "RECORDING", as well as LOADING, SAVING, VERIFYING or DELETING.

At the top of the screen a horizontal row of red squares is shown and during recording indicates how much memory you're using up. Initially, the squares will turn off from left to right and when the BBC B has no memory left to hold your "music", the last square will have disappeared and recording will stop automatically.

This visual indication is particularly useful when using instruments with pressure or modulation control as these and other rapidly varying parameter controls can use up a lot of memory. Once you start to re-record tracks, you'll see that the bar separates into blocks as it re-uses the memory, but still indicates a full memory when joined up once again. Provided enough memory remains, there is no restriction on the way you fill up tracks. So a short track can become a much longer track if required and vice versa.

---

## Track Merge

An additional feature of the system is TRACK MERGE. By taking a MIDI connecting lead from MIDI OUT 1 or 2 to MIDI IN on the EMR Interface, track merging is possible.

Provided enough memory remains, this will allow you to select up to 7 tracks for playback and then go into record on the 8th spare track in the usual way. The result will be a merging (or combining) of all selected play tracks onto the spare track. During TRACK MERGE, turn off the metronome and set count-in to 0 to avoid these being copied over.

Now you can regain memory used on the original play tracks by removing the IN/OUT connector lead, linking MIDI IN to an instrument as usual, and re-recording on these tracks. If no immediate use of the 'redundant' tracks is planned, simply record on each one in turn for one or two metronome counts (after count-in) without playing and then stop by pressing the space bar. Memory FREE will show the extra memory gained for each track. To show a track has been cleared, you can turn off the relevant "P" in the PLAY tracks row.

---

## Punch-In

The PERFORMER makes the editing of tracks in realtime easy by means of its "PUNCH-IN" facility. This is called on record and allows you to jump into the music at the point you wish to change, simply by starting to play, and then continue to record to the end of the track. Record `<R>` is selected on the desired track and option `<P>` is chosen. Punch-in may occur at any point or may be abandoned by allowing the track to play partly or right through and pressing space bar to stop as usual.

---

## Upper Screen Features

These are selected by using the cursor control keys to position the cursor on the appropriate square. Each vertical column is a numbered track 1 to 8 and so any changes made within one of these columns will not affect any of the other tracks. Any of the squares below the TRACK numbers may be altered at any time and, apart from RECORD and PLAYBACK, are changed by pressing key `<0>` (zero) and entering the new instruction using the appropriate BBC B keys.

Various prompts will appear in the lower window for you to make your entry. If you make a mistake during typing, you can use the `<DELETE>` key in the usual way to correct errors. Some entries (more than one character) may need to be followed by the `<RETURN>` key. Once the entry is completed, the new instruction will appear in the upper window square.

The purpose of the seven horizontal rows is as follows:

### TRACK

This row of numbers from 1 to 8 refers to a particular track within the PERFORMER's digital recording system. This resembles the track of a multitrack tape recorder, except that it will store information transmitted from a MIDI IN on the EMR Interface unit. This will be mainly note playing information, but it could be voice changes, modulation, or more or less anything that comes down the MIDI cable. What makes the system so powerful is that no degradation of these signals can occur as they are digital (instead of audio) and so the final quality depends on the way you do your instrument "mix".

The cursor is only positioned over a TRACK number 1 to 8 for RECORDING (see section on [Recording](#recording)). Once a recording has taken place on a particular track, the track number will appear highlighted.

### PLAY

One or more tracks that have already been recorded can be switched off during playback. First, position the cursor over the track to be edited in this row. Press key `<0>`, then enter the letter `<O>` to turn OFF or `<P>` to PLAY the track on playback.

### CHANNEL

Place the cursor over the required channel to be changed, press `<0>` and enter a channel number from 1 to 16, followed by `<RETURN>`.

The channel is normally set to Channel 1 as this is the channel that most MIDI instruments receive information on at power-up. It is an important feature of the system as it allows you to specify a channel 1-16 so that only specific MIDI instruments set to the assigned channels will respond to data from one or more tracks with the same channel number. To put it more simply, if you've recorded a bass line on TRACK 1, you could be sending that to, say, a Korg Poly 800 synth set to Internal Voice 16, and so on, to make a distinct ensemble of different instruments playing from different tracks.

Several or all of the tracks could of course be set to the same channel. Remember to set the MIDI instrument channel number as well as the PERFORMER channel number.

### PITCH

Transposition of a recorded track (polyphonic or monophonic) is made easy using this feature. Simply locate the cursor over the "0" of the track to be transposed in pitch – this can be up or down a maximum of 12 semitones in one go, but can be repeated. Having pressed `<0>`, enter a number from 1 to 12 for transposing a recorded track up the required number of semitones (eg. from standard C to E pitch would be 4). To transpose down enter a semitone interval of -1 to -12. Complete your entry with `<RETURN>`.

Some care has to be taken when doing large pitch jumps (several octaves consecutively up or down) as it is possible to exceed the range limits of a particular MIDI instrument. This can result in loss of data and some notes exceeding the limit may sound as the last playable note or simply repeat the highest (or lowest) note of the same name available. The MIDI specification allows for notes 5 octaves above or below Middle C (to be exact, they are coded such that 60 = Middle C over a range of 0 to 127).

Note that only the last pitch jump value will be entered in the PITCH square selected. If several pitch jumps are made, the value shown will only be relative to the previous pitch change. Nevertheless, it does enable concert pitch music to be played at the correct transposition to accompany an orchestral instrument such as clarinet, saxophone or trumpet easily. Using TRACK MERGE, you could be playing the same part a parallel interval apart for an interesting effect.

### LOOP

Once a track is recorded, it can have LOOP set by locating the cursor, pressing `<0>`, followed by `<L>` to loop or `<0>` to turn off loop. There are two ways of using this feature. First, ALL tracks set to play in the UPPER WINDOW or in an ARRANGE number can be set to LOOP so that music repeats indefinitely. But, a much more useful way to use loop is to have one or more tracks set to loop on a sequence of bars, whilst a longer "melody" track plays right through – at this point the looping will stop. This, combined with ARRANGE, can open up your recording tremendously to easily produce intricate Tangerine Dream style sequencer pieces.

### CONTROL

This is a useful memory-saving feature that enables tracks to be set to F, V, P or N.

| Setting | Meaning |
|---------|---------|
| **F** | Full Control setting, and all your performance controls (including voice changes) operated on a MIDI instrument during the recording of a music track will be stored, along with the actual music data. |
| **V** | Velocity (or loudness control) Out, whilst retaining other control. |
| **P** | Pressure Out, whilst retaining other control. |
| **N** | No Control of pressure or velocity (but still retaining other performance controls). |

In general, the MIDI control codes comprise: MODULATION WHEEL, PITCH BEND, VOICE CHANGE, PORTAMENTO, SUSTAIN, BREATH CONTROL, AFTER TOUCH (PRESSURE), JOYSTICK CONTROL, PEDAL VOLUME, plus various other parameters, according to the MIDI-equipped instrument(s) used. Currently, only a few instruments have pressure control and since it is operated from key touch as a rapidly varying effect, it can use up significant amounts of memory. Consequently, it is advisable to restrict the use of pressure to as few tracks as possible.

### MODE

Enter `<P>` for POLYPHONIC mode or `<M>` for MONOPHONIC mode. The mode is normally set to "P" as most MIDI keyboards are POLYPHONIC. Some instruments will make use of MONOPHONIC mode for a solo part as they can put all of their available sound generators onto each note to make a much richer sound. It can also make specially-designed instruments multi-timbral, playing solo parts on different voices.

Unpredictable note-jumping effects may result if you play back a polyphonic recorded track set afterwards to monophonic. OMNI mode is not available as instruments only able to function in this mode will simply respond to all tracks without discrimination of channels assigned in POLYPHONIC mode.

---

## Lower Screen Features

Most of the commands in the middle window are user-accessible by pressing the capital letter indicated. This can be done from any cursor position on the screen at any time except during record or playback. To jump back to the upper screen window, simply press the "UP" arrow cursor key (the cursor will be conveniently positioned back on Track 1 square in anticipation of recording). A prompt will appear in the lower window for your entry.

To record another track or carry out editing, you'll have to reposition the cursor as before. Playback can be carried out at any position of the cursor by pressing `<P>`, followed by `<Y>` (Yes). If using an external clock (connected to Clock Start/Stop on the EMR Interface unit), you will then need to press the start button on the controlling unit.

Tempo changes can be made during playback (and record) by using the external unit's tempo control or (internal clock only) by using the `< >` keys on the BBC B.

### START BAR `<B>`

Enter the START BAR required for playback of one or more tracks. Make sure you enter a valid bar (ie. do not enter a bar number above the final bar of the piece – the latter will always be equivalent to the last bar of the LONGEST track present. The total number of bars can be checked by playing your piece once through and observing the value shown in STOP BAR (see next paragraph). The default setting is BAR 1 and the possible range is 1-999.

### STOP BAR

This is not user-accessible. It shows the BAR reached during record of the current track or during playback. Before saving a piece onto disk or cassette, it is useful to play it right through once so that the total number of bars will be stored with the music data.

### TIME SIG `<G>`

A time signature can be set here to enable correct bar counting in your piece. Since no music notation is used in this software, the base value is unimportant, and you should enter a number from 2 to 8 to set the number of beats in a bar (or bar division as you need). In general, a rhythm unit's quarter note (crotchet) and the PERFORMER metronome will be placed on these main beats. The default signature is 4/4.

### METRONOME `<M>`

You can select whether you wish to have a beat to record or playback with. After pressing `<M>`, enter `<Y>` for Yes or `<N>` for No. When a rhythm unit is connected (either via Clock Start/Stop IN or MIDI OUT), it is not usually needed. When turned off, the metronome will still be heard during the count-in (and a MIDI drum unit will then start after count-in).

During recording of several tracks, it may only be necessary to have it on for the first few tracks. However, in order for the bar count to be accurate, you must keep to the metronome output – not an easy task for most users at first! The metronome is created by sending a brief pitched note (6th octave C) to any MIDI instrument set to Channel 1.

### TEMPO `<T>`

The tempo (or speed) of record or playback can be set by pressing `<T>` and entering a value 40 to 500, approximating to beats per minute, from largo to presto.

Tempo is also variable during record and playback (ie. in "real time") by simply tapping or holding down key `<` to slow down or key `>` to speed up. Unlike a conventional tape recorder, no change in pitch will result, making this a powerful editing facility. You can use it to achieve a rallentando or accelerando during your audio recording mix (or use the EMR sync-to-tape accessory to do this automatically). The default tempo is 100.

### CLOCK `<K>`

First press `<K>`, followed by `<I>` if you wish to use the micro's INTERNAL clock, or `<E>` if you wish to use an EXTERNAL clock. The latter will then need an input of type `<1>` or `<2>`. The correct choice can be found by checking that both external unit and PERFORMER run together on start of the external unit. If one starts when the other stops, you'll need to use the other type. This enables the whole system to be controlled by the external SYNC OUT of a rhythm unit, sequencer or microcomposer via the Clock Start/Stop 5-pin DIN input socket on the EMR Interface (Pin 1 is clock start/stop, pin 3 is clock and pin 2 is ground).

### COUNT `<C>`

When recording a track, it is desirable to have a count-in of a few beats prior to actual record. On pressing `<C>`, enter a value from 0 to 8 to give the required number of beats as a count-in. Zero count is useful with an externally-clocked programmed rhythm unit playing a set accompaniment to your piece (and is essential during TRACK MERGE), otherwise the default count is 8 (for 2-bar count-in of 4/4 time). An external rhythm unit will start from the first beat of the count-in. A MIDI rhythm unit will start after the count-in.

### PLAY `<Y>`

This call sets the number of plays through your piece, from entry of 1 to 254 for counted repeats, or by entering 255 will continuously loop until play is stopped by pressing the SPACE BAR key. In order to achieve a satisfactory loop every time, over the length of the longest track, the PERFORMER will pad out your last note to equal a whole beat (usually a quarter note/crotchet). The stop point is particularly important when using LOOP and ARRANGE to ensure that everything keeps in time – most often, you will need to stop in the last beat of the bar.

### ZAP `<Z>`

To remove (or ZAP!) a piece completely from memory in order to start a new recording session, press `<Z>`. If you wish to proceed, enter `<Y>` for YES. To leave without ZAP taking place, type `<N>` for NO. On ZAP, the system will be reset and the screen will adopt its original default values. **Use this command with care!**

### FREE

Not user-accessible. Unlike the horizontal bar display that gives indication in "real time" (as it happens) during record, FREE is updated after record to show the precise amount of memory remaining.

### TEXT `<X>`

Once you start recording, you will find it necessary to keep note of details about your pieces. Press `<X>` to display previously entered text in the lower window. If you wish to enter new text, type it in at this point and it will replace existing text. The whole window can be filled with text (avoid pressing `<RETURN>` during input). Press `<RETURN>` when you have finished to get back to the program. You can use the `<DELETE>` key to make corrections. The text will be saved along with the music data.

### EDITOR `<E>`

This command will call the EMR MIDITRACK EDITOR program which can be purchased separately. If the program is not present, a return to the main program will occur.

---

## Disk/Cassette Storage of Pieces

### Cassette users

Before commencing, ensure that you have your cassette recorder connected correctly to the BBC B, with a blank or previously recorded cassette inserted. Pieces will be stored as digital data in the same way as normal BBC B programs.

### Disk users

Before commencing, ensure that you have a suitable disk in your drive unit. Selection of the required drive is done by calling Catalogue `<*>` and entering the drive number at the prompt. Under no circumstances should you select a drive (from 0 to 3) that is not present, otherwise the program may not be able to continue.

All the screen information present at the time of saving will be stored along with the complete track recordings. This makes performance playback very easy as correct tempo, channel, pitch, etc will be set on loading the piece. Of course, you can edit a parameter prior to playback at any time or before saving. When recording, it is good practice to save your piece at regular intervals in case you decide to return to an earlier version.

All the filing commands are shown in the green section in the middle window:

### SAVE `<S>`

To save a recording press `<S>`. At the bottom of the screen appears: "Enter your choice". Type a name for your piece (up to 7 characters), followed by `<RETURN>`. Two files will be saved using your file name, each preceded by `M.` or `P.` respectively.

### LOAD `<L>`

To load a recording press `<L>`. At the bottom of the screen appears: "Enter your choice". Type the name of your piece, followed by `<RETURN>`. (Both files: `M.name` and `P.name` will be loaded.)

### VERIFY `<V>`

To verify a recording press `<V>`. At the bottom of the screen appears: "Enter your choice". Type the name of the piece to be verified, followed by `<RETURN>`. If the piece was saved incorrectly, an error message will be displayed. A correct save will put you back into the main screen control again.

### DELETE `<D>`

To delete a recording press `<D>`. At the bottom of the screen appears: "Enter your choice". Type the name of the piece to be deleted, followed by `<RETURN>`.

### CATALOGUE `<*>`

To catalogue your disk press `<*>` (without using the `<SHIFT>` key), followed by the drive number (0-3) and `<RETURN>`. The catalogue will appear in the lower window and can be scrolled by pressing `<SHIFT>` briefly until all the files are displayed. Under no circumstances should you select a drive number that is not present, as the program may not be able to continue. The normal drive number is 0 (zero).

---

## Special Commands

In the green section are also two special commands:

### ARRANGE `<A>`

Pressing `<A>` will allow you to make up to 64 arrangements of the recorded tracks. You are prompted for a new arrangement in the lower window after the existing arrangement (if any).

Enter the track numbers to be played in the arrangement number indicated – this first arrangement 1 will always FOLLOW the PLAY tracks set on the screen. This is done so that whilst composing tracks, you will only be playing back what you see set to PLAY `<P>` on the screen.

Enter `12345678` (or the required combination of tracks) without spaces as shown, followed by `<RETURN>`. To complete your arrangements, enter a `<0>` (zero) after the last arrangement, and `<RETURN>`. Then on the next "New Arrangement?" prompt, enter `</>` followed by `<RETURN>`.

To examine your arrangements at any time press `<A>`, followed by `<RETURN>`'s. Enter a `</>` followed by `<RETURN>` as before to exit ARRANGE at any point without losing any further arrangements made.

The ARRANGE feature should be made use of as much as possible as it greatly increases the playback time of your pieces.

### AUTO CORRECT (NOTE) `<N>`

It is possible to correct your note playing by using this special auto timing correction feature. When you record several tracks of music, you may find that your timing is not perfectly on the main beat. By pressing `<N>` you can enter a note "timing correct" setting from 1 to 24, followed by `<RETURN>`. Normally it is shown as NOTE 0 (this is the default setting 0 which turns off auto correct).

You must always ensure that the number chosen will accommodate your fastest-played notes as follows:

| Value | Note length |
|-------|-------------|
| 3 | 32nd notes |
| 6 | 16th notes |
| 8 | triplet 8th notes |
| 12 | 8th notes |
| 16 | triplet quarter notes |
| 24 | quarter notes |

Other values between 1 and 24 may be chosen. Because realtime playing can sometimes not be as exacting as required in terms of timing, it is advisable to record a track with NOTE 0 and then do a note correct by using TRACK MERGE to copy to another track.

---

## Getting Started

The easiest way to get started is try out the two demonstration pieces provided on the PERFORMER disk/cassette after the main program. Both pieces will work on MIDI keyboards and play in time with a rhythm machine (if connected).

Playing a demonstration piece is done as follows (after loading the main program):

1. Ensure your cassette recorder or disk drive is set up correctly. Also check that a MIDI-equipped keyboard is connected to the EMR Interface and set to Channel 1.
2. Press `<L>` to load.
3. Type the keys `DEMO1` or the keys `DEMO2`, followed by the `<RETURN>` key.
4. If using cassette, start the tape to PLAY.
5. Once the piece has been loaded correctly, the main screen will be updated with all the parameters set on save. Each TRACK number is highlighted to show that they contain data.
6. Press `<P>` followed by `<Y>` to play back. During playback the data out LED on the interface unit will flash, indicating transmission is taking place. The horizontal colour bar in the lower window will also flash different colours according to the MIDI data sent.
7. Press the `<SPACE BAR>` key to stop at any time or let the piece play right through and stop automatically. You can adjust playback tempo by tapping the key `<` to slow down or `>` to speed up as described in the [TEMPO](#tempo-t) section earlier.

> **Note:** If any difficulty is found in loading from cassette, check the cassette level and refer to your BBC B user manual. Always clean the cassette record/playback head regularly.

Once you have tried out these pieces in straight playback, you can try out the different editing features available – turning off various tracks, transposing the pitch, starting from a different bar, and so on. (Note that "sustain" was used on the 2nd piece and may produce shortened notes on MIDI-instruments without this feature.)

---

## Recording

1. Check before recording that the DATA IN LED on the EMR Interface unit is receiving data from your MIDI instrument (via its MIDI OUT socket connected to MIDI IN on the interface). As you play notes on the keyboard, the LED will flash. The channel for transmit is unimportant as all data will be received. This is then sent out on the channel(s) selected. The next steps 2-4 are optional and are carried out on the track to be recorded on.
2. Set Mode to Polyphonic (P) or Monophonic (M).
3. Set Control to F, V, P or N. (See "[Upper Screen Features](#upper-screen-features)" for explanation of these.)
4. Set Time Signature `<G>`, Metronome `<M>`, Tempo `<T>`, Internal or External Clock `<K>` + `<I>` or `<E>` (then `<1>` or `<2>`), Count-in `<C>`.
5. Locate the cursor over the TRACK number to be recorded on.
6. Press `<R>` to enter RECORD mode. Enter `<Y>` for YES to proceed, `<P>` to punch-in, or `<N>` for NO to leave record mode, followed by `<RETURN>`.
7. Recording will commence with the required count-in. Play from the start of the first beat after the count-in (unless you want empty bars prior to recording). By observing the horizontal bar above the main screen title, you can see how much memory is left for your recording. The track being recorded on will be indicated in the lower window.
8. Tempo (or record speed) may be adjusted during record by pressing `<` or `>` keys to slow down or speed up.
9. Press the `<SPACE BAR>` key to stop record. The track recorded on will show its blue square above changed to a green square to remind you that it contains music/control information. The PLAY square for the track will also show "P" to indicate it is set to play back. If you intend to loop the track or piece using LOOP or PLAY, make sure you stop during the last beat required.
10. To record another track, carry out the above procedures 2-4 as necessary for the required track and continue from step 5. Track recording can be done in any order and any other previously recorded tracks set to "P" in the PLAY row will be heard in sync with each other. A track's length will be up to the point that you stop record and you may re-record on a track at any time (provided memory is available).
11. Most music has some parts repeated and can therefore make use of LOOP or ARRANGE if you plan your recording beforehand.
12. As soon as you find a mistake on a recorded track, you can employ the professional technique of PUNCH-IN. In most cases, this will be the ideal way to correct your music, especially as tempo can be changed as you record. Specific note pitches or lengths, dynamics, voice selection, and other MIDI control information can also be changed by calling the optional EDITOR program.
13. In order to set the required voice (or some other control) to occur at the exact start of a track, simply make the selection during count-in and start playing after the count-in as usual. On playback, this will then all take place on the first beat.

---

## Playback

1. Check that one or more MIDI instruments are connected (from MIDI OUT 1 or 2 on the EMR Interface to MIDI IN on the instrument(s)). Also check that MIDI receive channels are correct. The next steps 2-6 are optional.
2. Set PLAY tracks on (P) or off (O).
3. Set CHANNELs required for each track (1-16).
4. Set PITCH for transposing over range -12 to +12 semitones.
5. Set STARTBAR `<B>`, METRONOME `<M>`, TEMPO `<T>`, CLOCK `<K>`, number of PLAYs `<Y>`.
6. Set ARRANGE.
7. Press `<P>` for PLAY, followed by `<Y>` if using internal clock (and by starting the rhythm unit start switch afterwards if using external clock). There may be a short delay after pressing `<Y>` before the word PLAYING shown at the bottom of the screen starts to flash. This will vary according to how far into the piece you have set the START BAR before starting (over a few seconds).
8. Tempo (or playback speed) may be adjusted during playback by pressing `<` or `>` keys to slow down or speed up.
9. Press the `<SPACE BAR>` key to stop.
10. Remember to add information about your piece prior to saving by using TEXT.
11. Also, make changes to screen parameters until you have all the required settings for a future performance, including playing the piece right through to show the final stop bar. Then SAVE the piece and all these settings will be retained along with the music.

---

## Command Summary

| Command | Description |
|---------|-------------|
| **TRACK** | 8 fully polyphonic tracks available to record and playback all current MIDI performance data. |
| **PLAY** | Sets individual tracks to play. P=PLAY, otherwise track is off. |
| **CHANNEL** | MIDI Channel selection from 1 to 16, reassignable at any time. |
| **PITCH** | Transposition over range -12 to +12 semitones repeatedly. |
| **MODE** | Polyphonic or Monophonic playback modes (setting connected MIDI keyboards automatically). |
| **CONTROL** | Full control on record, without pressure, velocity, or both. |
| **STOP BAR** | Shows stop bar of latest record or playback. |
| **START BAR** | Start bar range 1 to 999. |
| **TIME SIG.** | 2-8 beats per bar. |
| **METRONOME** | Y (YES) or N (NO). Provides pitched metronome output via MIDI. |
| **TEMPO** | Tempo range 40 to 500. |
| **CLOCK** | I (INTERNAL) or E (EXTERNAL) type 1 or 2. Allows use of Roland/Korg SYNC OUT to control system via Clock Start/Stop input on EMR Interface. |
| **COUNT** | Provides a range of 0 to 8 beat metronome count-in on record. |
| **SAVE** | Cassette or disk save of data. |
| **LOAD** | Cassette or disk load of data. |
| **VERIFY** | Verification of cassette or disk save. |
| **DELETE** | Deletion of a file on disk. |
| **\*** | CATALOGUE of files on disk (drives 0-3). |
| **ZAP** | Deletes all existing music data on recorded tracks and then provides basic settings for immediate record. |
| **TEXT** | Allows text "scratch pad" input, to display information on each music piece saved. |
| **EDITOR** | Calls EMR EDITOR program available separately. |
| **FREE** | Shows current memory free. |
| **PLAY** (`<Y>`) | No. of plays from 1 to 254. 255 = Continuous loop. |
| **ARRANGE** | Allows up to 64 arrangements of recorded tracks to be played continuously. |
| **NOTECO** | Auto timing correction of notes recorded. |
| **RECORD** | Recording of up to 8 separate polyphonic data tracks. |
| **PLAYBACK** | Playback of up to 8 tracks set to play. |
| **TRACK MERGE** | Allows one or more tracks to be combined onto another track. |
| **<** | Slow down tempo during playback or record. |
| **>** | Speed up tempo during playback or record. |
| **PUNCH-IN** | Allows traditional punch-in recording on a track instead of whole track recording. |

---

## Expanding MIDITRACK

This software is part of a series of packages designed to operate with the BBC B and the EMR Interface IUB-1. Further hardware and software developments are in progress to expand your MIDI studio as far as possible. Details from EMR or your local dealer.

### Additional Notes

**USER UPDATE: EMR MIDITRACK PERFORMER V1.1S** *(2/86)*

**Additional control of start and stop**

A standard games joystick may be connected to the rear analogue port for Internal Clock mode START and STOP from Joystick 1 Fire button, in addition to the spacebar. If more convenient, a simple push-to-make footswitch can be connected across pins 13 (ground) and 6 of a 15-pin D-type connector to fit into this port on the BBC B.

In EXTERNAL clock mode, only the external unit (eg. drum machine, sequencer) will operate start and stop. If this mode is selected in error, you can return by pressing the spacebar.

STARTBAR can be used in either EXTERNAL or INTERNAL clock mode. In External mode, wait for "PLAYING" to flash before starting the external unit. In Internal mode, wait for "PLAYING" to flash before pressing the spacebar (or joystick/footswitch).

Please note also that both PLAYBACK and RECORD functions require the spacebar, or joystick (or footswitch), to be pressed after "PROCEED Y".

---

### Support and Policy

If for any reason your MIDITRACK PERFORMER should fail to operate, please return in original package to EMR, 14 Mount Close, Wickford, Essex SS11 8HG, and state clearly the problem. If the product has been damaged inadvertently or otherwise, a repair charge may be payable. No responsibility for damage through the post will be accepted.

General operating enquiries should be made to your local supplier. Information on MIDI implementation for a particular MIDI-equipped instrument should be in the owners manual. Otherwise, contact your music dealer for further details.

Our policy is one of continuous development. EMR therefore reserve the right to alter or amend this SOFTMUSIC MIDITRACK (TM) package in any way it may feel necessary.
