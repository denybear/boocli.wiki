# Project files
Development has been done on a Raspberry PI (P400), using GEANY as an IDE. Geany project file is provided in the "code" section of Github.  

## cfg folder
contains .cfg files that are used by boocli to connect to Jack and to support UI device. These files are provided as examples:  
* boocli.boocliUI.cfg: cfg file for use with test boocliUI python program
* boocli.launchpadmini.cfg: cfg file for use with Novation Launchpad Mini (not Mini MK3!)  
## pictures folder
contains pictures for this wiki.
## src folder
contains sources, includes and makefile.  
* config.c: functions to read config (cfg) file and set the internal structures according to the configuration described in .cfg file
* config.h: prototypes for config.c
* disk.c: functions to load/save loops
* disk.h: prototypes for disk.c
* globals.h: prototypes of global variables
* led.c: functions to light on/off the leds of the hardware UI (midi control surface)
* led.h: prototypes for led.c
* main.c: initialization of global variables, of jack connection, call to config file reading, and main loop (while 1)
* main.h: definition of global variables
* process.c: callback of jack: this is where the processing is done. This callback is called each time midi events and audio samples are received by boocli. Audio and midi processing occurs here.
* process.h: prototypes for process.c
* time.c: functions for handling time signature and BBT (bar-beat-tick)
* time.h: prototypes for time.c
* types.h: constants and types definition
* utils.c: some general-purpose util functions 
* utils.h: prototypes for utils.h

## test folder
contains the test UI program developed in python. It is of no use if you are using a hardware midi control surface.  

# How is boocli software structured?
From a general functioning perspective:

* main () is mostly used to init, connection to Jack and reading of config file. From there, Jack callback is set to process (), which is a function found in process.c
* process () is the key function you should focus on. It does 90% of the work
* the rest of the functions are really used as a support for process ()  
  
  
process () is called automatically every time Jack has received "--period" samples (called _frames_ in Jack language). On my RPI 3B, I have set --period to 64, that is process is called every time 64 samples (or frames) have been received.  
process () does 3 things sequentially:
* process incoming midi messages (or events): first midi-in events coming from UI: these correspond to functions that should be activated/deactivated; and then midi clock messages that are used to be in sync with the main external clock (24 clock messages every quarter note, so 96 clock messages every bar)
* process outgoing midi messages, ie. send midi messages to UI to switch on/off leds of the pads
* process audio, ie. perform processing on audio samples that have been received: store samples in memory in case of RECORD, read sample from memory in case of PLAY, erase samples in case of DELETE
  
  
The main difficulty of the looper is to stick to BBT. To that end, some states have been introduced: ON, OFF, and PENDING_ON/PENDING_OFF. The "pending" states indicate that the state will become true only at next bar; eg. if record is PENDING_ON, it will become active (ON) only at the next bar.  
There is a state for each function (PLAY, RECORD, etc...) of a track.  
process (), based on the actual state of each function of each track, and on the incoming messages, determines what should be processed.  

# Key structures
Two key structures are in type.h. These are key to understand the main functioning of boocli:
* track_t: describing a track of the looper
* bar_t: describing a bar of the looper, ie. the area where you specify the number of bars that should be recorded  
  
2 arrays are defined: array of 6 track_t (as there are 6 tracks), and array of 2 bar_t (as there are 2 bars areas).  

Spend some time understanding **track_t**, this is crucial but hopefully straightforward. track_t contains the midi message of keypress and leds of the midi control surface (to determine which pad refers to which track and which function), all the record and play indexes (indexes in memory where samples should be read from/written to), BBT indexes, volume information for the track, as well as audio buffer (where the samples are stored/read!). And of course, track_t contains the status (state) for each function of the track, as explained earlier.  
  
Feel free to write comments and to ask questions!

