Here is the link to the image for the Interaction Engine Image: microSDHC image for the RPi2.

1. Download the IxE image
2. Uncompress the IxE image
3. Prep target microSD card

* In Terminal, type 'df' at the command prompt to see your disk filesystem

* Insert blank microSD card into your computer

* Run the 'df' command again to see the new file address for the blank microSD card.
4. Unmount the partition for the microSD card
```shell
Wendys-MacBook-Air:~ wendyju$ diskutil unmountDisk [name of your file, e.g. /dev/disk2s1]
```
5. Write the IxE image to your microSD card
```shell
sudo dd if=IxE.dd of=[SDcard file, e.g. /dev/disk2s1] bs=1m
```
 This will take a while. Once finished, the SD card will generally only be fully readable by Linux computers.

