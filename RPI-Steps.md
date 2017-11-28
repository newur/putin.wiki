# Required stuff
* Raspberry Pi 3 Model B 
* Power supply for RPi
* SD Card (minimum 4GB)
* any display to connect to RPi
* any usb keyboard

# Preparations

## Install Raspbian Stretch Lite
1. Get [Raspbian Stretch Lite](https://www.raspberrypi.org/downloads/raspbian/)
2. Flash the unzipped xxxx-xx-xx-raspbian-stretch-lite.img to an sd card using e.g. [Etcher](https://etcher.io/)
3. Put the sd card in your RPi and power on your RPi
4. Log in (user: pi, password: raspberry)


## [Optional] Change keyboard layout
1. Enter: sudo raspi-config
2. Choose Internationalization menu
3. Choose keyboard setup menu

## [Optional] Set up wifi via command line
1. Enter: wpa_passphrase "testing" "testingPassword"
2. Change wpa_supplicant.conf: sudo nano /etc/wpa_supplicant/wpa_supplicant.conf
3. Add the following to the end of the file
>  network={
>     ssid="testing"
>     psk="testingPassword"
> }
