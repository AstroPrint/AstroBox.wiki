1. Install the current master branch of Octoprint on Raspbian using the instructions [here](https://github.com/foosel/OctoPrint/wiki/Setup-on-a-Raspberry-Pi-running-Raspbian)
2. Install Cura on your Raspberry Pi

*Hint: If you use a stable raspbian, you will have to update your gcc/g++ to a version from the testing repositories because CuraEngine uses -std=c++11.*
```
cd  
sudo apt-get install python-wxgtk2.8  
git clone https://github.com/daid/Cura.git  
cd Cura  
git clone https://github.com/Ultimaker/CuraEngine.git  
cd CuraEngine  
make  
cd ..  
{ echo '#!/bin/sh'; echo 'PYTHONPATH=. python2 -m Cura.cura $@'; } >> cura.sh 
chmod +x cura.sh
```
3. On another computer with Cura installed, adjust the settings as needed and save them as CuraConfig.ini by going to File > Save Profile.  
4. Copy CuraConfig.ini to the Raspberry Pi and save it as /home/Pi/Cura/config/CuraConfig.ini
5. Start Octoprint as normal
6. Open the Settings
7. Under "Features" there is now a "Cura" tab
8. You should see two settings that need to change  
    a. the location of Cura  
    b. the Cura configuration file you want to use when printing  
9. Set those to  
    a. `/home/pi/Cura/cura.sh`  
    b. `/home/pi/Cura/config/CuraConfig.ini`  
9.  Fire up Octoprint and upload an STL instead of GCODE and wait. It is still fairly slow compared to a faster machine (700MHz stock) but it will eventually complete. You'll get a popup in OctoPrint when it does.

There's also a YouTube video created by Ross Hendrickson explaining the steps above: http://www.youtube.com/watch?v=wDj19lJqJnY