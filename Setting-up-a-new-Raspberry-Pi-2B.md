### Setting up a new Raspberry Pi 2B
*This is for headless configuration using the command line via SSH*

1. Load standard Raspbian Jessie image onto an SD card.
    - Download from here: [https://www.raspberrypi.org/downloads/raspbian/]
    - On Mac, use `dd` to load the image to the card

2. Connect the RPi into a local router and connect your PC to that router

- SSH into the RPi using ssh pi@raspberrypi (the default hostname for a new Rasbian install is raspberry)

- Run sudo raspi-config to:
    - Expand the file system
    - Setup the timezone
    - Change the hostname to something unique
    - Enable the camera (if you have one)
    - Change username and password
    - Force the audio to go through the headphone jack or HDMI

- Reboot to have the changes take effect

- Sign in with your new hostname, i.e. ssh pi@newhostname

- Run `sudo apt-get update` to update Raspbian packages

- Run `sudo apt-get upgrade` to upgrade the packages

With all of these steps, you should have a ready to go, updated, new RPi with your own hostname that you can connect to via Ethernet