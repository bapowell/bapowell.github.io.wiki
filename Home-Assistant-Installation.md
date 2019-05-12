# Ref

<https://www.home-assistant.io/>


# Prerequisites (Debian stretch)

## MQTT server (mosquitto)

See: [[Mosquitto Installation (section: Debian stretch)|Mosquitto---Installation]]

## Other packages

$ sudo apt-get install python3 python3-dev python3-venv libffi-dev libssl-dev


# Installation

## Method: "Alternative/manual install using venv (as another user)"

See: <https://www.home-assistant.io/docs/installation/raspberry-pi/>

* Create a python virtual env for Home Assistant:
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


$ python3 -m pip install homeassistant

