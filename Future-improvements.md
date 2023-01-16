One future improvement could be to go back to the source of boocli, that is:
* no synthi anymore; boocli would only work with an external groovebox
* better/more ergonomic usage with a guitar    


To allow the above, on could think of:
* Use RASPI zero instead of standard RASPI
* RASPI zero could use PWM sound, or a PCM soundcard
* Have a "guitar pedal" form factor
* Do no use external soundcard to capture sound, but dedicated ADC ([pedal pi from electrosmash](https://www.electrosmash.com/pedal-pi)) so from factor is smaller
* use DIN serial midi format instead of USB midi
* 2 switches on the Pedal : select track (1 press to change track, with eg. 4 tracks) and overdub/stop (1st press: play+record track -aka overdub-, 2nd press: stop, long press: erase).
*