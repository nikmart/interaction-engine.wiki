# Problem
Ever get stuck trying to figure out the hostname, IP address, or MAC address of your Interaction Engine Pi without needing to use ethernet or plug in a monitor? Wouldn't it be nice if the Pi could just tell you it's info on it's own? Well, if we add some simple hardware and software we can make it so our Pi will tell you it's information (or anything else you might want)!

# Solution
We will use a tiny $5 I2C OLED display and a simple Python script to show us the Hostname, IP address, and MAC address.

## Parts
* 1 x [SSD1306 Compatible 128x32 OLED](https://www.amazon.com/gp/product/B0761LV1SD/ref=ppx_yo_dt_b_asin_title_o02_s00?ie=UTF8&psc=1): 
* 4 x M/F Jumper Wires OR a 4 socket header (to plug directly into the Pi)

## Instructions
1. Wire the Pi pins to the display as follows:
    * **(PI)**   -------   **(OLED)**  
    * Pin 3 (SDA) --- SDA  
    * Pin 5 (SCL) --- SCL  
    * Pin 7 (BCM4)--- VCC (+3.3V)  
    * Pin 9 (GND) --- GND  
We are using Pin 7 (BCM4) as our power source. From my testing, running the full screen fill on the OLED from Amazon draws 0.22mA. This is below the [recommended limit](https://raspberrypi.stackexchange.com/questions/9298/what-is-the-maximum-current-the-gpio-pins-can-output#9299) of about 16mA. Thanks to [Wendy Ju](http://wendyju.com/) for suggesting this!

1. Follow the instructions [here](https://www.raspberrypi-spy.co.uk/2018/04/i2c-oled-display-module-with-raspberry-pi/) to install the software packages, download the Adafruit SSD1306 library, and try the `stats.py` example.

1. Once you have the display working correctly, we will change the stats to show us the Hostname, IP address, and MAC address by downloading [`display_pi_info.py`](https://gist.github.com/nikmart/5f62efd1ee9d7cb4653dfcd3c14ed2b1) using  
```shell
wget https://gist.githubusercontent.com/nikmart/5f62efd1ee9d7cb4653dfcd3c14ed2b1/raw/9c3a8c1e40584ec844698bc299798ba0833ec19c/display_pi_info.py
```
3. Add a startup command to `rc.local` to run the program when you Pi boots up  
    1.`sudo nano /etc/rc.local`  
    1. Add `sudo python3 /home/pi/display_pi_info.py &` to the file before `exit 0`
    NOTE: Make sure you have the `&` at the end of the file since this script runs continuously and you want to run it in the background!
    1. `Ctrl-x` and `y` to save the file
    1. `sudo reboot` to try it out
1. Once you reboot, you should see that the data displays. The IP won't display immediately because it needs to connected to the network. Give it a few seconds and it should update. This will also update if you change the IP while you are using it.

## Advanced Option - scheduling with `cron`
If you feel like the script is using too much CPU and you would prefer to run once and then update, you can schedule the script to run as a `cron` job every minute. To do this:

1. Edit `display_pi_info.py` to not have a `while` loop and instead only run the code once. Then
1. Add the following line to your `cron` jobs using `crontab -e`  
    `* * * * * python3 /home/pi/display_pi_info.py >/dev/null 2>&1`

Now the screen should update every minute and only run the code once. This means that you will not use much CPU. It does however seem to have the side effect that screen will blink off every minute and then display. This can be a little annoying. I think this happens because you reload the library every time the file runs and this may drop BCM 4 low. You might prefer to use a bit of CPU and just let the screen update without turning off and using the `while` loop from the original setting. Setting a higher `sleep` time will lower CPU usage. I found that with 10 sconds sleep I only used 1.6% CPU every so often when monitoring with `top`. That was fine for me since I prefer that the display doesn't blink.


# References
1. OLED: [https://www.amazon.com/gp/product/B0761LV1SD/ref=ppx_yo_dt_b_asin_title_o02_s00?ie=UTF8&psc=1](https://www.amazon.com/gp/product/B0761LV1SD/ref=ppx_yo_dt_b_asin_title_o02_s00?ie=UTF8&psc=1)
1. Wiring and software instructions: [https://www.raspberrypi-spy.co.uk/2018/04/i2c-oled-display-module-with-raspberry-pi/](https://www.raspberrypi-spy.co.uk/2018/04/i2c-oled-display-module-with-raspberry-pi/)
1. Running a program on startup: [https://www.dexterindustries.com/howto/run-a-program-on-your-raspberry-pi-at-startup/](https://www.dexterindustries.com/howto/run-a-program-on-your-raspberry-pi-at-startup/)
1. Setting up a `cron` job: [https://www.raspberrypi.org/documentation/linux/usage/cron.md](https://www.raspberrypi.org/documentation/linux/usage/cron.md)

