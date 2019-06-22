# References

https://esphome.io  


# Prerequisites (Ubuntu)

* Python 2.7 installed (v2.7 because of platformio)

* Ensure pip (i.e. pip2) is installed  

$ sudo apt-get install python-pip

* Ensure virtualenv is installed:  

$ pip2 install virtualenv     # installed to ~/.local/lib/python2.7/site-packages

* Create a python2 virtual environment for ESPHome:  
$ python2 -m virtualenv --python=python2.7 <DIR>    # where <DIR> might be something like ~/esphome_pyvenv 

* Active the virtual environment:  
$ source <DIR>/bin/activate
Note: To deactivate it later, type deactivate\<enter\> at the command prompt.

* Ensure using latest version of pip:  
$ python -m pip install pip --upgrade

* Install [ESPTool](https://github.com/espressif/esptool):  
$ python -m pip install esptool

* Install [rshell](https://github.com/dhylands/rshell):  
$ python -m pip install rshell


# Initial Board Communication

* Determine serial port:  
$ dmesg --follow  
Watch the dmesg output as you plug in the USB cable. You should see a new device attached, e.g. ttyUSB0.

* Ensure board is working, using the ESPTool flash_id command:  
$ esptool.py --port /dev/ttyUSB0 flash_id  
If get a "Permission denied" error on the port (e.g. /dev/ttyUSB0), then may need to add your user to the group that the device is using.  
$ ls -l /dev/ttyUSB0  
For example, it might show /dev/ttyUSB0 assigned to the "dialout" group.  
Show the groups your user belongs to:  
$ groups userName  
If "dialout" isn't in the list, then add it:  
$ sudo usermod -a -G dialout userName  
Log out and log back in (might actually need to reboot) to see the new group added.


# Upload MicroPython firmware

* First erase the flash:  
$ esptool.py --chip esp32 --port /dev/ttyUSB0 erase_flash

* Get the firmware from LoBo's [repo](https://github.com/loboris/MicroPython_ESP32_psRAM_LoBo/tree/master/MicroPython_BUILD/firmware).
  * Extract the firmware zip file to a "firmware" folder, which will contain, among other files, the flash.sh utility as well as a subfolder with a MicroPython.bin file (and other bin files).
  * Change your working directory to the folder with the MicroPython.bin file. The flash.sh script should be in its parent folder.

* Flash the firmware, using the flash.sh utility:  
$ ../flash.sh -p <comm_port> -b <baud_rate>  
Note that the -p and -b options are optional. The default port is /dev/ttyUSB0. The default baud rate is 460800.
  * Might need to hard reset the device after flashing.

# Interact using rshell

* Start rshell  
$ rshell --port /dev/ttyUSB0

* Show the connected boards  
\> boards

* Enter the python REPL  
\> repl
  * Once in the repl, type help() to show intro help for MicroPython.
  * Exit the REPL with Ctrl-X
