# What is the use of boocli.cfg?  
boocli.cfg contains very important data to the correct working of boocli. In particular:  
* connection of Jack ports of devices: devices outputs should be connected to other devices inputs  
* description of MIDI control surface (ie. your UI hardware device) keys to activate boocli functions  
* description of MIDI control surface leds as a visual feedback of boocli    

If your MIDI control surface device is different from mine (Novation Launchpad Mini; NOT Launchpad Mini MK3), then you will have to edit boocli.cfg to list midi events that correspond to your device.  

## connections
This part lists the Jack audio and midi connections between boocli and the external world.
If you configure this part properly, boocli will make all the connections with the other devices through Jack at startup.  

* input: is the audio input of boocli: there are 2 inputs, one for left and one for right channels. These should be connected to capture outputs of the system.
* output: is the audio output of boocli: there are 2 outputs, one for left and one for right channels. These should be connected to playback inputs of the system.
* midi_clock: midi clock input of boocli: you should connect this to midi output of your clock device. Note that clock is a standard MIDI message, so there is usually no "midi clock" output on devices. You only have "midi out" output, that should be connected to clock entry of boocli. boocli filters automatically clock messages (0xF8 clock and 0xF9 start) from the rest of midi messages.
* midi_in: midi input of boocli: you should connect this to the midi output of your surface control midi device (ie. you UI device). Every time a key is pressed on your UI device, the corresponding midi message is output and sent to the midi_in port of boocli.
* midi_out: midi output of boocli: you should connect this to the midi input of your surface control midi device (ie. you UI device). Every time boocli needs to light a led to indicate its processing, boocli outputs the corresponding midi message through its midi_out port.

