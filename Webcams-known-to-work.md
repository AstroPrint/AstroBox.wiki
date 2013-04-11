While OctoPrint doesn't directly support webcams, using a webcam together with [`mjpg-streamer`](http://sourceforge.net/apps/mediawiki/mjpg-streamer/index.php?title=Main_Page) is the recommended procedure to get visual feedback.

If you have webcam in use with `mjpg-streamer` that is not listed here already, please add it to help people get a grasp of what works.

# Tested and works

* Creative Live Cam Optia AF on Raspberry Pi, tested by [daprice](https://github.com/daprice) (only seems to work at 30fps and does not work with a USB hub)
* Logitech Quickcam E3500 on a Raspberry Pi, tested by [foosel](https://github.com/foosel)
* Logitech Webcam C270 on a Raspberry Pi, tested by [stoneburner](https://github.com/stoneburner)
* Microsoft Lifecam Cinema on Raspberry Pi, tested by [foosel](https://github.com/foosel)
* PlayStation Eye on Raspberry Pi, tested by [gluetolf](https://github.com/gluetolf) (use ./mjpg_streamer -i "./input_uvc.so **-q 75**" -o "./output_http.so" to start)