Nearly all printers come with no power switch included. In any case getting up from your desk just to turn your printer on is a hassle, so lets make a button on the webfrontend do the work for you:

## What you need:
* Raspberry Pi with Octoprint already installed
* a relay board ([Amazon](http://www.amazon.com/SainSmart-4-Channel-Relay-Module-Arduino/dp/B0057OC5O8/ref=sr_1_1?ie=UTF8&qid=1375974375&sr=8-1&keywords=relay+board) or  [DealExtreme](http://dx.com/s/relay+board) for example)
* a 3D-printer (of cause...)

The rest of this tutorial assumes that you bought the one from Amazon, as this is the one I have...

## Wiring:
**Always double-check your wiring.**

### To the RPI:

Lets first take a look at the GPIO-Pins:

![RPi GPIO](http://elinux.org/images/2/2a/GPIOs.png)

For this project we will need the 8 top pins.
* connect JD-VDD to 5 V 
* connect VDD to  3,3 V (these two power the relais)

* connect GND to Ground (surprise ;D)

* connect IN1-IN4 to the remaining pins

### To the printer:



## Configuring OctoPrint:

[This RPi-Wiki side](http://elinux.org/Rpi_Low-level_peripherals) describes all about using the GPIO. From my experience it is the easiest to install WiringPi ([instructions are here](https://projects.drogon.net/raspberry-pi/wiringpi/download-and-install/) and use its commands.

In our case we only need > gpio -g mode xx out/in> . For example:

    system:
     actions:
      - action: printer off
       command: gpio mode 7 in
       confirm: You are about to turn off the printer.
       name: Turn off printer
