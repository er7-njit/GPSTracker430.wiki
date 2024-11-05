# Logbook



# --Status as of 10-13--
 

## Device choices

**Raspberry Pi Zero WH** as the microcontroller of choice

**Waveshare R800C** as the GPRS device of choice

**Adafruit GPS Device** or the **SAM-M8Q** for our GPS device

Battery choices pending, but ultimately we will probably use a LiPo battery given our desire for a decent amount of recharge cycles.

## Software Choices

At this moment our software of choice seems to be [Nextcloud PhoneTrack](https://apps.nextcloud.com/apps/phonetrack) which is an addon app for nextcloud, which is an open source self-hosted Google Drive replacement. Benefits of this software are that it is easy to deploy, and is open source which means this section of the project doesn't immediately die if their project dies.


The Pi Zero will run a lite version of Pi-OS, which is a specialized Linux distro based on Debian

## Configuring the Pi

The R800C has a detailed documentation located [here](https://www.waveshare.com/wiki/R800C_GSM/GPRS_HAT#Hardware_Connection_2)

Also using these guides:

[this one](https://www.jeffgeerling.com/blog/2022/using-4g-lte-wireless-modems-on-raspberry-pi) by Jeff Geerling and
[this one](https://lozworld.com/lozwords/raspberry-pi-lte-router) by LozWorld

Jumpers will need to be soldered to the Pi to add the GPS on.

Method of pulling location from Pi and adding it to software is yet to be determined, although it will most likely end up being a python script.


## Tests for our Project

TBD

## Links to forum posts that helped

https://forums.raspberrypi.com/viewtopic.php?t=224355



