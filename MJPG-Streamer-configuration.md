# Input plugins

This section describes the options available for input plugins for the suggested MJPG-streamer tool.

## input_uvc.so

`input_uvc.so` comes bundled with MJPG Streamer.

* `-d <device>`: The video device to use, e.g. `-d /dev/video0` 
* `-r <resolution>`: The resolution, e.g. `-r 640x480` for 640x480px
* `-f <framerate>`: The framerate in frames per second, e.g. `-f 10` for 10 fps
* `-q <quality>`: The quality of the JPG compression to use, e.g. `-q 85` for compression down to 85%
* `-y`: Use this if your camera doesn't support MJPG, pictures will be captured in YUVY

## input_raspi.so

`input_raspi.so` is included in [this MJPG Streamer fork](https://github.com/jacksonliam/mjpg-streamer) by [Jackson Liam](https://github.com/jacksonliam) which also supports the [Raspberry Pi Camera](http://www.raspberrypi.org/camera).

* `-d` or `--delay`: delay in ms between captures, default 1000
* `-x` or `--width`: width of frame capture, default 640
* `-y` or `--height`: height of frame capture, default 480
* `-sh`: Set image sharpness (-100 to 100)
* `-co`: Set image contrast (-100 to 100)
* `-br`: Set image brightness (0 to 100)
* `-sa`: Set image saturation (-100 to 100)
* `-ISO`: Set capture ISO
* `-vs`: Turn on video stablisation
* `-ev`: Set EV compensation
* `-ex`: Set exposure mode (see raspistill notes)
* `-awb`: Set AWB mode (see raspistill notes)
* `-ifx`: Set image effect (see raspistill notes)
* `-cfx`: Set colour effect (U:V)
* `-mm`: Set metering mode (see raspistill notes)
* `-rot`: Set image rotation (0-359)
* `-hf`: Set horizontal flip
* `-vf`: Set vertical flip
