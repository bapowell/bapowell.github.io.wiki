# Ref
<https://mosquitto.org/download/>

# Debian stretch

## Add repository
* <https://mosquitto.org/blog/2013/01/mosquitto-debian-repository/>

$ wget http://repo.mosquitto.org/debian/mosquitto-repo.gpg.key

$ sudo apt-key add mosquitto-repo.gpg.key

$ cd /etc/apt/sources.list.d/

$ sudo wget http://repo.mosquitto.org/debian/mosquitto-stretch.list

$ sudo apt-get update

## Install
$ sudo apt-get install mosquitto

