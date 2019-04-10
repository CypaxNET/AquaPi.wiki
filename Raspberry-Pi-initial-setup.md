# Raspberry Pi initial setup

## SD card preparation
1. Download the latest _Raspbian Lite_ image from https://www.raspberrypi.org/downloads/raspbian/
1. Write the Raspbian image to a SD card with at least 8GB size
   * Windows users might use [Win32DiskImager](https://sourceforge.net/projects/win32diskimager/files/latest/download) to write the image (run it with administrator priviledges)

## Initial setup
1. Plug the SD card into the RasPi, attach a keyboard, a HDMI monitor and a power supply which provides at least 2.5A (12.5W)
1. Login with user name `pi` and password `raspberry` - note that the default keyboard layout is qwerty so with a German keyboard the password would be `raspberrz`
1. In the console enter `sudo raspi-config`
1. To avoid any further trouble with keyboard layouts the first thing I usually do is to change the user password to `pi` (something which works with a qwerty keyboard as well as with a qwertz keyboard)  
Usually the password rules would prevent you from choosing such a short password, but in raspi-config you can do that.
1. Enter network options and set the host name to `aquapi`
1. Also in the network options, enter SSID and pass-phrase of the wifi the RasPi should log in
1. Select appropriate locale and keyboard layout in the localization options
1. Now go to the interface options and enable SSH so you will be able to access the RasPi remotely without HDMI monitor and keyboard in the future
1. Go to the advanced options and select _expand filesystem_
1. Also in the advanced options, reduce the amount of memory for the GPU to somewhat 32MB
1. Finally run the raspi-config update
1. Time for a reboot (`sudo reboot`)
1. Login again and run  
`sudo apt-get update` and  
`sudo apt-get upgrade`  
This might take a moment.