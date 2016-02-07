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

## Build libwebsockets

### Download and extract the libwebsockets source code.
* http://git.libwebsockets.org/cgi-bin/cgit/libwebsockets/snapshot/libwebsockets-1.6.2.tar.gz
* Build notes at https://github.com/warmcat/libwebsockets/blob/master/README.build.md
* Extracted to c:\temp\libwebsockets-1.6.2

### Create folder for the build.
* c:\temp\libwebsockets-1.6.2\build\

### Use cmake (or cmake-gui) to generate the Visual Studio project solution, which should be generated to c:\temp\libwebsockets-1.6.2\build\ 
* See this link to find out the version number corresponding to your Visual Studio edition: http://superuser.com/a/194065
* * Generator for Visual Studio Express 2015 is "Visual Studio 14 2015".
* After Configure step, errors indicated couldn't find OpenSSL-related items:
* * Added OPENSSL_ROOT_DIR, pointed to c:\temp\OpenSSL-Win32\
* Changed CMAKE_INSTALL_PREFIX to c:\temp\libwebsockets (although not sure this really mattered)
* Generated again.

### Open and build solution in Visual Studio.
* C:\Temp\libwebsockets-1.6.2\build\libwebsockets.sln
* Before building, in Visual Studio menu bar I selected "Release" and "Win32".

  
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

