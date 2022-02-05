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
## Installing OS and software
You need to do some setup to benefit from boocli:

1. Use Raspberry PI Imager ([link](https://www.raspberrypi.com/software/)) to install PI OS headless (aka "lite") on your raspberry.
2. Remember to click CTRL+SHIFT+X when in Imager to access the advanced options. There's no button or right clicking to get to these settings. It's kind of hidden. But just use this shortcut to enable SSH, WIFI, and set locales. I think you can also enable autologin from there, ie. PI will no longer ask for user and password at startup.
3. Boot your RPI and update current system:  
`sudo apt update`  
`sudo apt upgrade`

4. Install essential software: Jack audio, a2jmidid, ligconfig9  
`sudo apt install jackd2`  
`sudo apt install a2jmidid`  
`sudo apt libconfig9`

5. Create a boocli directory under /home/pi  
`mkdir boocli`
6. Copy the 3 pieces files to your boocli folder:
* boocli.a
* boocli.sh
* boocli.cfg
7. Define crontab to automatically run boocli.sh at each boot  
`crontab -e`  
then add the following line at the end of the crontab table:  
`@reboot sh /home/pi/boocli/boocli.sh`  
remember to save (ctrl-O) and exit (ctrl-X)
8. Just to make sure you did not mess with crontab, check what you have done  
`crontab -l`  
your line shoud be there.

## Changing boocli.sh parameters to match with your soundcard
boocli.sh is launched at startup, and runs jackd2, a2jmidid and boocli.  
But you need to configure jackd2 so it matches your hardware (your soundcard!).  
Type:  
`aplay -l`  
then, from the list, locate your soundcard and note the number associated to it. In my case, this is #3:  
`card 3: io2 [io|2], device 0: USB Audio [USB Audio]`  


