#Install The Script

    cd Documents
    git clone git://github.com/lgcproductions/GH-Automatic-Watering-System
    cd GH-Automatic-Watering-System
    cd code

#Auto Login Setup (optional)

The first step is to enable the Pi to login automatically without requiring any user intervention. This step is optional.
At the command prompt or in a terminal window type :

    sudo raspi-config

followed by Enter.

Select “Boot Options” then “Desktop/CLI” then “Console Autologin”
 
#Auto-run Script Setup

Now we need to tell the operating system to run the script for the Pi user. In the command prompt or in a terminal window type :

    sudo nano /etc/profile

Scroll to the bottom and add the following line :

    sudo python /home/pi/Documents/GH-Automatic-Watering-System/code/ghautowatering.py

where “/home/pi/myscript.py” is the path to your script.
Type “Ctrl+X” to exit, then “Y” to save followed by “Enter” twice.


#Reboot and Test

To test if this has worked reboot your Pi using :

    sudo reboot

