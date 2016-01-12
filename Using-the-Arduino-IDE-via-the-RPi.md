##Running Arduino IDE via X forwarding
You can use the regular Arduino IDE served from the RPi. This is nice because it is the same environment that many developers are used to on your PC. This is done using X11 forwarding, which allows you to use graphical programs on the RPi and have the display on you PC, so you can remotely use these programs. To get this working requires a couple of steps.

###On Mac:
1. Install XQuartz from here: https://xquartz.macosforge.org/trac/wiki/X112.7.8 (XQuartz is the program that runs on your Mac to allow you to use X11. This does not come installed with Mac be default, but is an actively supported open source project.)
2. With Quartz installed, ssh into your RPi using the -X option, ex: `ssh -X pi@ixe-05.local`
3. Install the Arduino IDE using: `sudo apt-get install arduino`
4. Run Arduino by typing arduino into the command line. This should connect to your Mac and pop up a GUI for Arduino.
5. Now use Arduino like you normally would!

This method is nice for beginners as it is most like the standard Arduino workflow. However there are some things to consider. X forwarding requires a decent amount of bandwidth and the program can run a little slow. Also, if you use two monitors, I have found that the XQuartz windows can be a little hard to manage and sometime get to a state where you cannot move them.

One other benefit to this method is that you can now use all the GUI programs installed on the Raspberry Pi. For example, the RPi come preinstalled with Mathematica. You can run the GUI environment using to command `mathematica`.