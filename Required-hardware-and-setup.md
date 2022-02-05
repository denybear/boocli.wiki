# Required hardware
My own hardware is the following:

* Raspberry PI : 3B headless
* a groovebox for MIDI CLOCK (and great drums!): Novation Circuit
* a launchpad connected to MIDI IN and MIDI OUT: Novation Launchpad Mini
* a soundcard connected to audio IN and OUT: Alesis IO2

Of course, any model of Raspberry greater or equal to 3B should work.
Similarly, any USB soundcard will work; any groovebox, provided it has a MIDI CLOCK output; and any MIDI control surface, as long it is MIDI.

Diagram of the setup:


For those who want to know what are the logical connections:


# Setup
You need to do some setup to benefit from boocli:

1. Use Raspberry PI Imager ([link](https://www.raspberrypi.com/software/)) to install PI OS headless (aka "lite") on your raspberry
2. Remember to click CTRL+SHIFT+X when in Imager to access the advanced options. There's no button or right clicking to get to these settings. It's kind of hidden. But just use this shortcut to enable SSH, WIFI, and set locales. I think you can also enable autologin from there, ie. PI will no longer ask for user and password at startup.
3. Boot your RPI and update current system:

`sudo apt update`

`sudo apt upgrade`

4. Install essential software: Jack audio, a2jmidid, ligconfig9

`sudo apt install jackd2`

`sudo apt install a2jmidid`

`sudo apt ligconfig9sudo toto`


