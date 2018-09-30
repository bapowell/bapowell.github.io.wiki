# Credit
<https://www.rototron.info/raspberry-pi-esp32-micropython-tutorial>  
<https://boneskull.com/micropython-on-esp32-part-1>

# Prerequisites (Ubuntu)

* Ensure venv is installed:  
$ sudo apt-get install python3-venv

* Create a python virtual env for esp32-related work:  
$ python3 -m venv pyvenv_esp32

* Active the venv:  
$ source pyvenv_esp32/bin/activate

* Ensure using latest version of pip:  
$ python -m pip install pip --upgrade

* Install [ESPTool](https://github.com/espressif/esptool) :  
$ python -m pip install esptool

* Install [rshell](https://github.com/dhylands/rshell) :  
$ python -m pip install rshell
