## Setting up multiple Raspberry Pi's for a Workshop

This is a note section on setting up 15 Raspberry Pi's for our TEI workshop.

Here are some of the requirements we had:

1) Use our own built up image so no downloading needed for all our sample code
2) Have a custom hostname for each Pi
3) Pre configure the WiFi connection
4) Make RPi locatable without knowing IP

### Preparing the SD install on the RPi
To do this it looks like installing Adafruit's Occidentalis will allow us to edit the hostname and WiFi info when we create the images. It will also install some nice developer tools to allow for finding the Pi on a local network even though we run headless.

Occidentalis: https://github.com/adafruit/Adafruit-Occidentalis

PiFinder: https://github.com/adafruit/Adafruit-Pi-Finder

First we install Occidentatlis on the Pi that we are building our custom image on:

*Note: we are building images based on Raspbian Jessie, use Wheezy in the `echo` command if building of Wheezy*

```sh
sudo -s
echo "deb http://apt.adafruit.com/raspbian/ jessie main" >> /etc/apt/sources.list
wget -O - -q https://apt.adafruit.com/apt.adafruit.com.gpg.key | apt-key add -
apt-get update
apt-get install occidentalis
```

###  Installing `Flash`: a tool to help load images on SD cards
Now that we have Occidentalis, we can use this cool project, `Flash`, to flash our SD image with specific settings for the hostname, WiFi SSID, and password.

Flash: https://github.com/hypriot/flash

To setup `Flash` on the Mac we use the following:

*Note: This require `wget` if you don't have it, install with `Homebrew`*

```sh
wget https://raw.githubusercontent.com/hypriot/flash/master/$(uname -s)/flash
chmod +x flash
sudo mv flash /usr/local/bin/flash
```

### Backing up and creating the .img of your Raspbian install
Now that we have `Flash` installed, lets grab our built up SD image from the RPi and create a .img file.

To do this on the Mac, we will use `dd`

```sh
cd ~/Desktop
diskutil unmountDisk /dev/disk3
sudo dd if=/dev/rdisk3 of=IxE_101015.img
```

This will get an uncompressed image of the Raspbian install on the SD card with all of our source code. The transfer takes a few minutes, so sit back until the download is complete.

Note the `rdisk`. The r means raw file blocks, which will make the transfer much faster.

### Loading a single image to an SD card using `Flash`
With our custom image file in hand, we can load the a new SD card with new settings.

Using `Flash`, we can specify our hostname and wifi settings.

First, lets plug our SD card into the Mac and find out what disk it is using `diskutil list`

```sh
nik@Niks-MBP-2:~/Desktop$ diskutil list
/dev/disk0
   #:                       TYPE NAME                    SIZE       IDENTIFIER
   0:      GUID_partition_scheme                        *251.0 GB   disk0
   1:                        EFI EFI                     209.7 MB   disk0s1
   2:          Apple_CoreStorage                         250.1 GB   disk0s2
   3:                 Apple_Boot Recovery HD             650.0 MB   disk0s3
/dev/disk1
   #:                       TYPE NAME                    SIZE       IDENTIFIER
   0:                  Apple_HFS Macintosh HD           *249.8 GB   disk1
                                 Logical Volume on disk0s2
                                 CC2A5B4A-DAB5-4773-B38F-D195F42B9F1C
                                 Unencrypted
/dev/disk2
   #:                       TYPE NAME                    SIZE       IDENTIFIER
   0:     FDisk_partition_scheme                        *7.8 GB     disk2
   1:                 DOS_FAT_32 NO NAME                 7.8 GB     disk2s1
```

The SD card in this case is in `/dev/disk2`. **SUPER IMPORTANT: Make sure you know what disk you are going to write the image to! Writing to the wrong disk, liek you local drive, could mess up your system!**

Now that we are ready to go, we can use the command:

```sh
flash --hostname ixe-00 --ssid ChairBot --password chairbot@CDR IxE_091015.img
```
With the specific image, and settings we want to load.

The flashing will take some time (~10 - 15 min on USB 2 with a 7.8GB image).

Once the card is loaded, we can unmount and install in our RPi and discover it using the given hostname.

```sh
ping ixe-00.local
ssh pi@ixe-00.local
```
### Potential Troubles

If the wifi does not work, try to startup without the dongle plugged in or unplug and plug it.

One thing to note is the size of your image and the size of your SD card. The first time I tried this, I copied my expanded OS from a SanDisk 8GB SD card. When I went to load it on a Kingston 8GB SD card the image would not boot. The issue seems to have been that the two SD cards were slightly different sizes and specifically, the SanDisk was a little larger than the Kingston card. I rebuilt my image from the ground up on the Kingston and then was able to clone it to other identical cards without issue. In the future, I plan to expand the card size -1GB so that everything works on the similar size card.

### Helpful Hints
If you only want to backup a portion of the disk you can backup a specific number of bytes using

```sh
cd ~/Desktop
diskutil unmountDisk /dev/disk3
sudo dd if=/dev/rdisk3 of=IxE_101015.img bs=1M count=7000
```

Where `bs=1M` sets the blacok size to 1MB and `count=7000` means copy 7000 blocks, thus giving you 7000 x 1Mb = 7 Gb (~7.4GB)