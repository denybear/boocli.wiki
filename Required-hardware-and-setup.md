# Required hardware
My own hardware is the following:

* Raspberry PI : 3B headless
* a groovebox for MIDI CLOCK (and great drums!): Novation Circuit
* a launchpad connected to MIDI IN and MIDI OUT: Novation Launchpad Mini
* a soundcard connected to audio IN and OUT: Alesis IO2

Of course, any model of Raspberry greater or equal to 3B should work.
Similarly, any USB soundcard will work; any groovebox, provided it has a MIDI CLOCK output; and any MIDI control surface, as long it is MIDI.

Diagram of the setup:

![](https://github.com/denybear/boocli/blob/main/pictures/picture20.png)

  
For those who want to know what are the logical connections:

![](https://github.com/denybear/boocli/blob/main/pictures/picture21.png)

# Setup
## Installing OS and software
You need to do some setup to benefit from boocli:

1. Use Raspberry PI Imager ([link](https://www.raspberrypi.com/software/)) to install PI OS headless (aka "lite") on your raspberry.
2. Remember to click CTRL+SHIFT+X when in Imager to access the advanced options. There's no button or right clicking to get to these settings. It's kind of hidden. But just use this shortcut to enable SSH, WIFI, and set locales. I think you can also enable autologin from there, ie. PI will no longer ask for user and password at startup.
3. Boot your RPI and update current system:  

		sudo apt update  
		sudo apt upgrade


4. Install essential software: Jack audio, a2jmidid, ligconfig9  

		sudo apt install jackd2  
		sudo apt install a2jmidid  
		sudo apt install libconfig9


5. Create a boocli directory under /home/pi  

		mkdir boocli

6. Copy the 3 pieces files to your boocli folder:
* boocli.a
* boocli.sh
* boocli.cfg
7. Define crontab to automatically run boocli.sh at each boot  

		crontab -e

then add the following line at the end of the crontab table:  

	@reboot sh /home/pi/boocli/boocli.sh`  

remember to save (ctrl-O) and exit (ctrl-X).  

8. Just to make sure you did not mess with crontab, check what you have done  

		crontab -l

your line shoud be there.  

## Changing boocli.sh parameters to match your soundcard
boocli.sh is launched at startup, and runs jackd2, a2jmidid and boocli.  
But you need to configure jackd2 so it matches your hardware (your soundcard!).  
Type:  

	aplay -l

then, from the list, locate your soundcard and note the number associated to it. In my case, this is #1:  

	card 1: io2 [io|2], device 0: USB Audio [USB Audio]


note you can also use the below. It will also give list of audio devices:

	cat /proc/asound/cards

edit boocli.sh to match your soundcard:  

	cd /home/pi/boocli  
	nano boocli.sh

focus on the line:  
   
	jackd --realtime --realtime-priority 70 --port-max 20 --silent -d alsa --device hw:1 --nperiods 3 --rate 48000 --period 64 &  

You can change the following to match your own setup:  
* **--port-max 20**: I have limited the number of jack ports to 20 to save memory. Increase if you require more ports.  
* **--device hw:1**: instead of 1, put the card number retrieved from the `aplay -l`
* **--rate 48000**: sample rate; although you can change it, I would recommend to keep it to that value
* **--period 64**: this value is the number of samples (or frames) per Jack callback. could be 16, 32, 64, 128, 256, 512, 1024, 2048, 4096. The lower it is, the better it is, as latency will be low. But if the value is too low, this will require too much hardware performance and might create XRUNs (leading to audible cracks in your loops). 64 works fine on my RPI 4B (with graphic UI and 64-bit PI OS), and my headless RPI 3B is also set to 64: almost no latency and it works quite well on either 32-bit or 64-bit PI OS.  

The issue with the above is that audio hardware device number changes at each boot, making the audio soundcard not recognized at times. To avoid this, you can use hardware name instead of hardware number (retrieved from the `aplay -l`) for the `--device hw:` option. Below is an example with my io2 soundcard; this works all the time:  
   
	jackd --realtime --realtime-priority 70 --port-max 20 --silent -d alsa --device hw:io2 --nperiods 3 --rate 48000 --period 64 &  


I would recommend not to change the other parameters (other than the ones above).  
Once this is done, you can reboot your headless PI, everything should work fine... but you may require editing boocli.cfg to match your midi devices; please see next section.  
  
	sudo reboot now


## Software optimization
1. Use correct input power and Class 10 SD card
2. Reduce GPU RAM  

        sudo raspi-config

Go to Performance Options -> GPU Memory and set this value to the minimum (16).  

3. Turn off SWAP
In most cases, it's unnecessary. Turn it off by running this command:  

        sudo dphys-swapfile swapoff
        sudo dphys-swapfile uninstall
        sudo update-rc.d dphys-swapfile remove
        sudo apt purge dphys-swapfile -y

4. Disable Bluetooth Module  

        sudo nano /boot/config.txt  

and append at the end:  

    dtoverlay=disable-bt

Reboot your Raspberry Pi to apply these changes.  

5. Do not turn on the TV when the Raspberry Pi restarting  

        sudo nano /boot/config.txt

and append at the end:  

    hdmi_ignore_cec_init=1

6. Use Ramdisk for /tmp
This trick is helpful to extend the SD Card life. To activate, simply run these below commands:  

        sudo cp /usr/share/systemd/tmp.mount /etc/systemd/system/tmp.mount
        sudo systemctl enable tmp.mount
        sudo systemctl start tmp.mount

You can verify it with this command:  

    df  


## Non-headless installation
Of course, if you don't want an headless install, boocli works fine as well.  
On my side, I have configured qjackctl so a2jmidid is launched automatically.  
I won't go into details on the installation / configuration, I am just sharing my qjackctl setup and graph (assuming qjackctl and boocli are running; note that boocli should be started after qjackctl).  

![](https://github.com/denybear/boocli/blob/main/pictures/picture22.png)
![](https://github.com/denybear/boocli/blob/main/pictures/picture23.png)
![](https://github.com/denybear/boocli/blob/main/pictures/picture24.png)

