# Ref

<https://www.home-assistant.io/>


# Prerequisites (Debian stretch)

## MQTT server (mosquitto)

See: [[Mosquitto Installation (section: Debian stretch)|Mosquitto---Installation]]

* Install mosquitto
$ sudo apt-get install python3-venv


# Installation - using the "alternative/manual install using venv (as another user)" method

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

