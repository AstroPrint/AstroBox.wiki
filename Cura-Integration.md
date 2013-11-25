## This is highly experimental!

1. Install Cura on your Raspberry Pi
2. git clone the devel branch
3. Copy this patch to Cura to where you’ve installed Cura (you’ll have to edit cura.py using root)
   https://github.com/daid/Cura/pull/544
   * this step could be avoided if you just want to build Cura's `SteamEngine` branch as Daid pulled the patch in. Also, this could mess up your Cura installation.
4. Start Octoprint as normal
5. Open the Settings
6. Under "Features" there is now a "Cura" tab
7. You should see two settings that need to change
    a. the location of Cura
    b. the Cura configuration file you want to use when printing
8. Change those settings to match
    a. Cura should be installed here if you’re using a deb on raspbian: `/usr/share/cura`
9.  Fire up Octoprint and upload an STL instead of GCODE and wait. It is still fairly slow compared to a faster machine (700MHz stock) but it will eventually complete. You'll get a popup in OctoPrint when it does.

There's also a YouTube video created by Ross Hendrickson explaining the steps above: http://www.youtube.com/watch?v=wDj19lJqJnY