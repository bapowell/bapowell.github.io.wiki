# Build Mosquitto (with websockets) on Windows - Visual Studio

## Install prerequisite software

### Download and install Visual Studio Express 2015 for Windows Desktop.
* Note: This took several hours to install.

### Download and unzip cmake (v3.4.3-win32-x86).
* https://cmake.org/files/v3.4/cmake-3.4.3-win32-x86.zip

### Download and install Win32 OpenSSL.
* https://slproweb.com/products/Win32OpenSSL.html
* Tested with v1.0.2e Light.
* Installed to c:\temp\OpenSSL-Win32\

### Download and unzip pthreads-win32.
* ftp://sourceware.org/pub/pthreads-win32/pthreads-w32-2-9-1-release.zip
* Unzip to c:\pthreads\   (cmake/make won't find it otherwise)

## Build libwebsocket

### Download libwebsocket source
wget http://git.libwebsockets.org/cgi-bin/cgit/libwebsockets/snapshot/libwebsockets-1.6.2.tar.gz  
(also tested with http://git.libwebsockets.org/cgi-bin/cgit/libwebsockets/snapshot/libwebsockets-1.6.0-chrome48-firefox42.tar.gz)  
tar xzvf libwebsockets-1.6.2.tar.gz  
cd libwebsockets-1.6.2  

### Run cmake (note the "..")
mkdir build  
cd build  

RHEL:   cmake .. -DLIB_SUFFIX=64  
Ubuntu: cmake .. -DLIB_SUFFIX=64  
RasPi:  cmake ..  
  
### Compile and install libwebsocket
sudo make install  
  
RHEL:   sudo ln -s /usr/local/lib64/libwebsockets.so.6 /lib64/libwebsockets.so.6  
Ubuntu: sudo ln -s /usr/local/lib64/libwebsockets.so.6 /lib/libwebsockets.so.6  
RasPi:  sudo ldconfig   #rebuild the library cache  
  
cd ../..  
  
## Build Mosquitto

### Download mosquitto 1.4.7 source
wget http://mosquitto.org/files/source/mosquitto-1.4.7.tar.gz  
tar xzvf mosquitto-1.4.7.tar.gz  
cd mosquitto-1.4.7  

### Edit config.mk
* To enable websockets, modify WITH_WEBSOCKETS:=yes
* If don't want to install dependencies, modify WITH_TLS:=no, WITH_TLS_PSK:=no, WITH_UUID:=no, WITH_SRV:=no

### Compile mosquitto
* If encounter problems running make, and need to re-do some steps, run "make clean" before running make again.  

make  

* Compiled mosquitto and mosquitto_passwd executables will be located in the src subdirectory.  
* Compiled mosquitto_pub and mosquitto_sub executables will be located in the client subdirectory.  
* Compiled libmosquitto.* will be located in the lib subdirectory.  

### Install (if desired)
sudo make install

### Add mosquitto user (if desired)
groupadd mosquitto  
useradd -s /sbin/nologin mosquitto -g mosquitto -d /var/lib/mosquitto  


## Test


### Create mosquitto_ws.conf
<pre>
listener 1883
protocol mqtt

listener 9001
protocol websockets
http_dir /home/johndoe/mqtt/ws/http   # note that this folder needs to exist; otherwise mosquitto will choke upon startup
</pre>

### Run
* Before running, kill any processes using port 1883 or 9001.  

src/mosquitto -v -c mosquitto_ws.conf  

* To use mosquitto_sub/pub clients, in separate terminal session (and from the folder where you built mosquitto):  

  LD_LIBRARY_PATH=./lib/ client/mosquitto_sub -v -t test  
  LD_LIBRARY_PATH=./lib/ client/mosquitto_pub -t test -m "hello"

### Paho websockets javascript utility
* Copy the four files found here: http://git.eclipse.org/c/paho/org.eclipse.paho.mqtt.javascript.git/plain/utility into /home/johndoe/mqtt/ws/http
* Copy the http://git.eclipse.org/c/paho/org.eclipse.paho.mqtt.javascript.git/plain/src/mqttws31.js file into that same folder.
* Edit index.html, removing the "../src/" path prefix in the \<script> tag for including mqttws31.js.
* After starting mosquitto (specifying conf file shown above), open browser and navigate to http://mosquitto-host:9001/

