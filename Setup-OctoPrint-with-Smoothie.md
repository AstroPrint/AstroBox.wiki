The Smoothie firmware is designed to function with an SD card that appears as a USB mass storage device, and so with some basic setup, this can be used by OctoPrint. These instructions have been used on Raspbian and Ubuntu Server, and probably work on other similar distros as well.

1. Install OctoPrint on your server. The devel branch has been tested and works, presumably the master branch will work as well.

2. Flash Smoothie with a new build of the edge branch--the master branch and older copies of edge will fail.

3. Install usbmount on the server.
```bash
sudo apt-get install usbmount
```

4. Open /etc/usbmount/usbmount.conf as superuser.

5. In the MOUNTOPTIONS line, remove sync.
NOTE: this prevents extremely slow writes to the SD card, but can cause data loss if you do not perform a sync before removing or resetting your Smoothieboard.

6. replace the FS_MOUNTOPTIONS with the following line:
```bash
FS_MOUNTOPTIONS="-fstype=vfat,gid=<USER>,uid=<USER>,dmask=0002,fmask=0113"
```
Note that \<USER\> should be replaced with the groupid and userid of the user under whom OctoPrint runs. On a standard installation on Rasbian, \<USER\>=pi for both.

7. Attach your Smoothieboard to the server. Make sure that under /media/usb0 you see a config file, and it is owned and editable by you. If you have multiple USB devices attached, there may be issues if the numbering changes, I do not yet know a way to ensure that Smoothieboard is always usb0 if there are multiple mass storage devices.

8. Either through the Settings pop-up or through editing config.yaml, make sure OctoPrint has SD support enabled and set the Upload folder to /media/usb0.

9. Restart OctoPrint.

10. To upload a file, use the Upload button.
NOTE: DO NOT use the "Upload to SD" button--it won't break anything, but it won't work either.

11. Once the file is uploaded, click on the SD card icon, and click "Refresh SD". If the newly-uploaded file does not appear, wait a few seconds and try again. If it still does not appear, confirm that the upload folder is set correctly. If it is, perform the command "sudo sync" on your server to force a sync.

12. You can now print the file. Each file will appear twice, since the local file system and the SD card are the same thing, so either set the file tab to only show files stored on SD, or be sure to select the copy of the file with "n/a" as the size.


NOTE: the folks developing Smoothie do not recommend having the MSD mounted while printing from SD, which is what happens if you follow these directions. I ([TopherMan](https://github.com/TopherMan/)) have not had issues yet after a month of continuous use, though I do not upload or interact with the files in any way while printing.