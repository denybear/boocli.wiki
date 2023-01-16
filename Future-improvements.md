One future improvement could be to go back to the source of boocli, that is:
* no synthi anymore; boocli would only work with an external groovebox
* better/more ergonomic usage with a guitar    


To allow the above, on could think of:
* 4/4 mode only, BBT mode only, no tricky UI
* Use RASPI zero instead of standard RASPI
* RASPI zero could use PWM sound, or a PCM soundcard
* Have a "guitar pedal" form factor
* Do no use external soundcard to capture sound, but dedicated ADC ([pedal pi from electrosmash](https://www.electrosmash.com/pedal-pi)) so form factor is smaller
* use DIN serial midi format instead of USB midi (optional)
* 2 switches on the Pedal : select track (1 press to change track, with eg. 4 tracks in cycle) and overdub/stop (1st press: record track and empty track -it is a bit of overdub while playing a blank file-, 2nd press: play, 3rd press: play + overdub, etc. Pressing pedal twice in 1 sec to stop. Long press means erase track.
