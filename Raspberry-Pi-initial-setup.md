# Raspberry Pi initial setup

## SD card preperation
1. Download the latest _Raspbian Lite_ image from https://www.raspberrypi.org/downloads/raspbian/
1. Write the Raspbian image to a SD card with at least 8GB size
   * Windows users might use [Win32DiskImager](https://sourceforge.net/projects/win32diskimager/files/latest/download) to write the image (run it with administrator priviledges)

## Initial setup
1. Plug the SD card into the Pi, attach a keyboard, a HDMI monitor and a power supply which provides at least 2.5A (12.5W)
1. Login with username `pi` and password `raspberry` - note that the default keyboard layout is qwerty so with a German keyboard the password would be `raspberrz`
1. In the console enter `sudo raspi-config`