This page explains how to use boocli with a Novation Launchpad Mini as UI device.  
A video demonstration of boocli can be viewed here:  [Youtube boocli demo](https://youtu.be/AFizSj3k2YI)

# Key layout
Key layout of boocli for my Novation Launchpad Mini is shown below. There are 3 main zones:  
* tracks: 6 rows, each representing a track. Each "key" (well, pad) corresponds to a function that applies to the track
* bars: 2 rows, indicating the number of bars to record. Each pad corresponding to a number of bar; as we have 16 pads, you can record upto 16 bars in that mode (and more if you don't use the bar mode)
* time signature: 1 pad to change the time signature.
* load: 1 pad to load the loops from disk.
* save: 1 pad to save the loops to disk.  

![](https://github.com/denybear/boocli/blob/main/pictures/picture1.png)

# Led Layout
Led layout provides you with a visual feedback of boocli's execution. Color and dimming are important here.  
As for colors:  
* bar are colored in yellow
* time signature is either strong green (new bar), or soft red (new beat)
* record, delete and save, as writing functions, are red
* play and load are green
* the rest of the functions are amber  

![](https://github.com/denybear/boocli/blob/main/pictures/picture19.png)

As for dimming:
* led off: function is non-operating
* led on (strong dimming): function is operating
* led pending on or pending off (soft dimming): function is about to start or to stop  

![](https://github.com/denybear/boocli/blob/main/pictures/picture18.png)


# Time signature
This pad changes the time signature. Press this pad to go sequentially from 4/4 to 2/2, 2/4, 3/4, 6/8, 9/8, 12/8 and 5/4, then back to 4/4.  
You can note how pressing the pad changes the succession of red an green lighting. Indeed, as time signature changes, the count of new beats (soft red) and new bars (strong green) changes.  

![](https://github.com/denybear/boocli/blob/main/pictures/picture3.png)

![](https://github.com/denybear/boocli/blob/main/pictures/picture4.png)

If you are using a groovebox (like I do), you will note that at startup, time signature led indicating beats and bars is not in sync with the groovebox rhythm. This is normal, as boocli as no indication when the groovebox actually starts. To get everything in sync, press the "PLAY" button on your groovebox. This will send a midi message (0xFA) to boocli that will force resynchronization.  
Also note that if you change tempo (BPM) on the groovebox, boocli should follow the new tempo!  

# Load
This pad allows to load loops from the disk (from a file called boocli.sav). Pressing this pad anytime will load previously saved tracks. This means the current tracks are overwritten by saved tracks. If a saved track does not exist (because it was empty when saved), then current track is kept (not overwritten). Pad turns strong green to indicate loading in progress.  

# Save
This pad allows to save loops on the disk (in a file called boocli.sav). Pressing this pad anytime will save the active, ie. non-empty tracks. Pad turns strong red to indicate saving in progress.  

# Track functions
## Mode
2 modes are possible:  
* BBT (bar-beat-tick) mode, when mode led is OFF: in this mode, record, play and delete are controlled by change of bars. Said differently, if you press RECORD at a point in time, record will actually start only at the next change of bar. Same for PLAY and DELETE. Similarly, when recording, pressing RECORD key will stop the recording at the next change of bar. All this in sync with the midi clock of the groovebox.  
* free mode, when led is ON: like any standard looper, you start and end your playing and recording whenever you want, without any sync with the midi clock.  

![](https://github.com/denybear/boocli/blob/main/pictures/picture13.png)


## Record
Record benefits from mode parameter described previously.  
In BBT mode, pressing RECORD will trigger a record-pending event, and led will be soft red.  

![](https://github.com/denybear/boocli/blob/main/pictures/picture7.png)
  

Record is pending the next bar change. When bar change occurs, led turns to strong red and record actually starts.  

![](https://github.com/denybear/boocli/blob/main/pictures/picture8.png)


To stop recording, there are 2 possibilities:
* Either no number of bars has been selected: recording carries on until RECORD key is pressed again. Note that in BBT mode, pressing RECORD again will stop the recording at the next bar change  
* Or a number of bars to be recorded has been selected in the "bar" zone of the UI (midi control surface): in BBT mode, RECORD will stop automatically when the right number of bars is reached  
  
Note that when Record stops, Play starts automatically!  

## Play
Play benefits from mode parameter described previously.  
In BBT mode, pressing PLAY will trigger a record-pending event, and led will be soft green.  

![](https://github.com/denybear/boocli/blob/main/pictures/picture5.png)


Play is pending the next bar change. When bar change occurs, led turns to strong green and play actually starts.  

![](https://github.com/denybear/boocli/blob/main/pictures/picture6.png)


To stop playing: playing carries on and automatically loops until PLAY key is pressed again. Note that in BBT mode, pressing PLAY again will stop the playing at the next bar change.  

## Delete
Delete erases a full track. It works in both free and BBT modes.   

![](https://github.com/denybear/boocli/blob/main/pictures/picture14.png)
![](https://github.com/denybear/boocli/blob/main/pictures/picture15.png)

## Mute, Solo
Mute and Solo are available anytime, and are not BBT-dependant.  

![](https://github.com/denybear/boocli/blob/main/pictures/picture9.png)
![](https://github.com/denybear/boocli/blob/main/pictures/picture10.png)

## Volume -, Volume +
Volume - and Volume + are available anytime, and are not BBT-dependant.  
Volume is per track, by default it is 100%.  
Pressing Volume - will decrease volume of 10%. Pressing Volume + increases volume of 10%.  
* When volume is at 100%, Volume + pad is lit. You cannot go above.  
![](https://github.com/denybear/boocli/blob/main/pictures/picture12.png)  
  
By default, volume is 100%; this is why at start of boocli, Volume + pads are lit.   
![](https://github.com/denybear/boocli/blob/main/pictures/picture2.png)  
  
* When volume is at 0%, Volume - pad is lit. You cannot go below.  
![](https://github.com/denybear/boocli/blob/main/pictures/picture11.png)


# Bar functions
Bars are only used for recording. This defines the number of bars the recording should be.  
To set a number of bar, just press the corresponding pad (it will switch on to yellow). Top row corresponds to 1 to 8 bars, bottom row to 9 to 16 bars.   
Below: record 4 bars:  
![](https://github.com/denybear/boocli/blob/main/pictures/picture16.png)  
  
Below: record 14 bars:  
![](https://github.com/denybear/boocli/blob/main/pictures/picture17.png)  

To unset a number of bar, just press the pad once again, if should switch off.  
If no bar number is set, then recording shall be stopped by pressing RECORD pad.  

