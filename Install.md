#Install The Script

    cd Documents
    git clone git://github.com/lgcproductions/GH-Automatic-Watering-System
    cd GH-Automatic-Watering-System
    cd code

#Required Modules
There are a few modules required before the Greenhouse Watering System will function.

##Moister Sensor
 Simply run the following commands from an appropriate location (ex. "/home/pi"):
   
    git clone https://github.com/adafruit/Adafruit_Python_DHT.git
    sudo apt-get update
    sudo apt-get install build-essential python-dev python-openssl
    cd Adafruit_Python_DHT
    sudo python setup.py install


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

