## Description
[Android Open Accessory Bridge](https://github.com/chris-blay/android-open-accessory-bridge)  
This project allows PC to communicate with Android app through AOA. It is written in python  
We can use it for testing the Android application

## Set up
* Project set up
Install pyCharm as python IDE
Install Python
Create a python project
Set interpreter in pyCharm
Install pyUsb library
Add aoa_bridge.py file to the project with source code as in [android_open_accessory_bridge.py](https://github.com/chris-blay/android-open-accessory-bridge/blob/master/android_open_accessory_bridge.py)


### Windows configuration
For working on Windows, we need to configure the driver to USB:
* Install libusb
+ https://sourceforge.net/projects/libusb/?source=typ_redirect
+ http://stackoverflow.com/questions/33972145/pyusb-on-windows-8-1-no-backend-available-how-to-install-libusb

* Install driver
ZaDig
http://stackoverflow.com/questions/31960314/pyusb-1-0-notimplementederror-operation-not-supported-or-unimplemented-on-this