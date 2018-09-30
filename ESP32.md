# Credits

<https://www.rototron.info/raspberry-pi-esp32-micropython-tutorial>  
<https://boneskull.com/micropython-on-esp32-part-1>  
[LoBo's MicroPython for ESP32 with psRAM support](https://github.com/loboris/MicroPython_ESP32_psRAM_LoBo)


# Prerequisites (Ubuntu)

* Ensure venv is installed:  
$ sudo apt-get install python3-venv

* Create a python virtual env for esp32-related work:  
$ python3 -m venv pyvenv_esp32

* Active the venv:  
$ source pyvenv_esp32/bin/activate  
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
Log out and log back in to see the new group added.
