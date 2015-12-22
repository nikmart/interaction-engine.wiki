### Setting up WiFi on RPi via command line
To set up your wifi via the command line take the following steps

*Note: I am using the Eidmax N150*

1. Plug the USB wifi adapter into a USB port on the RPi (you should see an LED light up on the dongle if it has one)

2. Log in to the RPi while it is connected via ethernet

3. Scan WiFi networks to get your correct SSID using

  ```shell
  sudo iwlist wlan0 scan
  ```

4. Add the network details to `wpa_supplicant.conf`

  ```shell
  network={
      ssid="The_ESSID_from_earlier"
      psk="Your_wifi_password"
  }
  ```

5. Restart the wifi interface using:

  ```shell
  sudo ifdown wlan0
  sudo ifup wlan0```

6. Check the WiFi interface has an IP using `ifconfig`

7. You should now be able to reconnect to the RPi via WiFi using the hostname of the device, i.e. `ssh pi@hostname`
