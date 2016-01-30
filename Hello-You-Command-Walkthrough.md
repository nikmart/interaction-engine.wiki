# Hello You Walkthrough

Welcome to the "Hello, You!" Interaction Engine Project Walkthrough. In this walkthrough you will learn how to prototype a simple connected device. Specifically, we will have physical button control a webpage and a digital web button control an LED light.

[[images/IxE_Explanation.gif]]

The animation above shows all of the messages that get sent and the actions that happen to get your the physical and digital talking to each other.

This walkthrough will give you a set of the terminal commands to get you through the "Hello You" example.

_(Note: This Walkthrough assumes that you have a laptop and an Interaction Engine, and that they [are already on the same wifi network.](Getting-an-IxE-based-Pi-on-your-Wi-Fi)
)_

## Log on to your Interaction Engine
With the IxE connected to the WiFi, we will ssh into the system so that we can control the computer via your local terminal.

### 1. Verify IxE is online
First, `ping` the system to make sure it is online. (If not, [troubleshoot](Getting-an-IxE-based-Pi-on-your-Wi-Fi#troubleshooting) to get it online). Remember your IxE will be named something like `ixe##` where the number corresponds to the number on the SD card (ex: ixe01, ixe04, ixe11). You can use `control + C` to exit the ping (this looks like `^C` in the terminal).

```shell
nik@DN51sk9s:~$ ping ixe-05.local
PING ixe-05.local (192.168.2.2): 56 data bytes
64 bytes from 192.168.2.2: icmp_seq=0 ttl=64 time=0.467 ms
64 bytes from 192.168.2.2: icmp_seq=1 ttl=64 time=0.471 ms
64 bytes from 192.168.2.2: icmp_seq=2 ttl=64 time=0.550 ms
64 bytes from 192.168.2.2: icmp_seq=3 ttl=64 time=0.670 ms
64 bytes from 192.168.2.2: icmp_seq=4 ttl=64 time=0.720 ms
^C
--- ixe-05.local ping statistics ---
5 packets transmitted, 5 packets received, 0.0% packet loss
round-trip min/avg/max/stddev = 0.467/0.576/0.720/0.103 ms
```

### 2.  Ssh into the IxE.
Password: `raspberry`

```shell
nik@Nikolass-MacBook-Pro:~$ ssh pi@ixe-05.local
pi@ixe-05.local's password:

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.

Interaction Engine for RPi v0.0.1

Hello, you!

Welcome to the Interaction Engine, a Linux system to help you
prototype interactive and connected hardware.

See the built in examples to start your project today!
Last login: Thu Jan 21 06:35:13 2016 from fe80::e4d:e9ff:fe98:f384%eth0
pi@ixe-05 ~ $
```

Once you are signed in, your terminal will now be the terminal for the IxE. You can tell this by looking at the user and hostname at the beginning of each line, which should now look like:

```shell
pi@ixe-05 ~ $
```

## Moving around the filesystem

Let's go over a couple of basic commands to help you move around the Linux filesystem. Right now, you are in your `home` directory. Directories are basically the UNIX name for a Folder. We will take a look at the file structure for our example "Hello You" project.

### 1. List directory
To see what is in the directory you can type `ls`

```shell
pi@ixe-05 ~ $ ls
audio      helloYou             node_modules      Public        Videos
Desktop    ixe-creator-webpage  node_tests        python_games
Documents  ixe-project-base     Pictures          sketchbook
Downloads  Music                processingJSTest  Templates
```

All of the listings in the `home` directory are other directories. Lets take a look inside one.

```shell
pi@ixe-05 ~/helloYou $ ls helloYou
helloYouSketch  node_modules  package.json  public  README.md  server.js
```
This shows us what is in the helloYou directory, but our working directory is still the 'home' directory.

### 2. Change directory
To change the working directory, type `cd directory-name`

```shell
pi@ixe-05 ~ $ cd helloYou/
pi@ixe-05 ~/helloYou $
```

The heading of the line (`~/helloYou`) tells us what directory we are in.

We can see what is in the `helloYou` directory using `ls` again.

```shell
pi@ixe-05 ~/helloYou $ ls
helloYouSketch  node_modules  package.json  public  README.md  server.js
```

Here we see a mix of directories (`public`) and files (`server.js`). `server.js` will be the webserver we will run with node.js. Inside the `public` directory are the files we will serve as our webpage.

Lets look in the `public` directory and see what is there. (Pro-tip: Use the `tab` key to autocomplete listings).

```shell
pi@ixe-05 ~/helloYou $ cd public/
pi@ixe-05 ~/helloYou/public $ ls
client.js  index.html
```
We can see two files here, `client.js` and `index.html`. `client.js` will control the interactivity and messaging for our webpage. `index.html` is the webpage markup or content of the page.

### 3. Return to higher level directory

To move up 1 level in the directory use `cd ..` where the `..` means up one level. You can list the files to check you are in the correct directory.

```shell
pi@ixe-05 ~/helloYou/public $ cd ..
pi@ixe-05 ~/helloYou $

pi@ixe-05 ~/helloYou $ ls
helloYouSketch  node_modules  package.json  public  README.md  server.js
```


### 4. Jump to arbitrary directory

Though we often traverse the directory structure by going into and out of directories one level at a time, we can actually jump to any directory if we know the complete path or the path relative to the 'home' directory.

```shell
pi@ixe-05 ~/helloYou $ cd sketchbook/blink
pi@ixe-05 ~/sketchbook/blink $ ls
blink.ino  build-micro  makefile
```
### 5. Show absolute path

If you get lost, you can type 'pwd' to get a listing of your absolute path in the directory structure.

```shell
pi@ixe-05 ~/sketchbook/blink $ pwd
/home/pi/sketchbook/blink
```
### 6. Show what is in a file

You can type 'cat [filename]' to look into a text file.

```shell
pi@ixe05 ~/sketchbook/blink $ cat blink.ino
// Blink sketch
int led = 10;

void setup(void) {
  pinMode(led, OUTPUT);
}

void loop() {
  digitalWrite(led, LOW);
  delay(1000);
  digitalWrite(led, HIGH);
  delay(1000);
}
```
### 7. Change to home directory
To get back to the home directory no matter where you are in the file structure, you can just type `cd` without a `path` (the location of the directory you would like to change to) or `cd ~`

```shell
pi@ixe-05 ~/sketchbook/blink $ cd
pi@ixe-05 ~ $

pi@ixe-05 ~ $ ls
audio      helloYou             node_modules  processingJSTest  Templates
Desktop    ixe-creator-webpage  node_tests    Public            Videos
Documents  ixe-project-base     oldconffiles  python_games
Downloads  Music                Pictures      sketchbook  
```

###8. Other Unix commands
[Here](https://ubuntudanmark.dk/filer/fwunixref.pdf) is a Unix cheatsheet that shows other basic commands worth knowing about.

## Running the "Hello You" example
Let's run the "Hello You" example to see how the webpage served from the IxE interacts with hardware connected to the IxE and visa versa.

###1. Build Arduino circuit on breadboard.

In this example, we will have a button connected to an Arduino attached to the IxE via a USB cable change the background color of our webpage. Then we can use a button on the webpage to turn an LED on the Arduino on and off.

For this example, we will need this circuit, with the button connected to `pin 5` and the LED connected to `pin 10`.

[[images/helloYouCircuit.png]]

### 2.  Find Arduino sketch file
With the circuit built, we will need to program the Arduino. You can do this with your laptop and Arduino IDE if you want. But for now, we would like to show you a tool for compiling and uploading code from the command line called ArduinoMK. This is useful for doing over the air updates to your code and means you don't have to unplug or uninstall your Arduino each time you want to change the firmware. This is really nice when you have it embedded into a project.

For now, we will just upload prebuilt code.

In the `home` directory there is a `sketchbook` directory that is are Arduino sketchbook. Let's change directories and list the contents.

```shell
pi@ixe-05 ~ $ cd sketchbook/
pi@ixe-05 ~/sketchbook $ ls
Arduino.mk  blink  helloYouSketch  libraries  potSense
```

Inside are directories for examples. Let's upload `blink` first to show you how ArduinoMK works.

Change directories to `blink` and list the contents.

```shell
pi@ixe-05 ~/sketchbook/blink $ ls
blink.ino  build-micro  makefile
```

Inside you will see `blink.ino` and `makefile`. ArduinoMK uses `make` to compile and upload our projects. The `blink.ino` is the Arduino sketch we want to upload. The `makefile` has setting info to tell ArduinoMK what type of Arduino to compile for and what port the Arduino is on.

### 3.  Check port of Arduino board.

To see what port the Arduino is on we can us `ls /dev/tty*` (`*` is a wildcard, giving us al listings with anything after the `*`). In this case, the Arduino Micro we use is usually at `/dev/ttyACM*` where `*` will be a number and most of the time is 0.

```shell
pi@ixe-05 ~/sketchbook/blink $ ls /dev/ttyACM*
/dev/ttyACM0
```

This tells us that we have a port at `/dev/ttyACM0`, which is our Arduino. We will need to remember this later.

### 4.  Check makefile.
For now, lets just check our `makefile` to make sure to settings are correct.

```shell
pi@ixe-05 ~/sketchbook/blink $ cat makefile
BOARD_TAG = micro
ARDUINO_PORT = /dev/ttyACM0
ARDUINO_LIBS =
ARDUINO_DIR = /usr/share/arduino
include ../Arduino.mk
```

Here we can see that board type is `micro` and the port is set correctly to `/dev/ttyACM0`. We are now ready to compile an upload our code.

### 5. Compile Arduino Code
To compile code, use the command `make`.

```shell
pi@ixe-05 ~/sketchbook/blink $ make
-------------------------
Arduino.mk Configuration:
- [AUTODETECTED]       CURRENT_OS = LINUX
- [COMPUTED]           ARDMK_DIR = /usr/share/arduino (relative to Common.mk)
- [USER]               ARDUINO_DIR = /usr/share/arduino
- [AUTODETECTED]       ARDUINO_VERSION = 105
- [AUTODETECTED]       ARDUINO_PREFERENCES_PATH = /home/pi/.arduino/preferences.txt
- [AUTODETECTED]       ARDUINO_SKETCHBOOK = /home/pi/sketchbook (from arduino preferences file)
- [BUNDLED]            AVR_TOOLS_DIR = /usr/share/arduino/hardware/tools/avr (in Arduino distribution)
- [COMPUTED]           ARDUINO_LIB_PATH = /usr/share/arduino/libraries (from ARDUINO_DIR)
- [DEFAULT]            ARDUINO_CORE_PATH = /usr/share/arduino/hardware/arduino/cores/arduino
- [COMPUTED]           ARDUINO_VAR_PATH = /usr/share/arduino/hardware/arduino/variants (from ARDUINO_DIR)
- [COMPUTED]           BOARDS_TXT = /usr/share/arduino/hardware/arduino/boards.txt (from ARDUINO_DIR)
- [DEFAULT]            USER_LIB_PATH = /home/pi/sketchbook/libraries (in user sketchbook)
- [DEFAULT]            PRE_BUILD_HOOK = pre-build-hook.sh
- [USER]               BOARD_TAG = micro
- [COMPUTED]           OBJDIR = build-micro (from BOARD_TAG)
- [ASSUMED]            MONITOR_BAUDRATE = 9600
- [DEFAULT]            OPTIMIZATION_LEVEL = s
- [DEFAULT]            MCU_FLAG_NAME = mmcu
- [DEFAULT]            CFLAGS_STD = -std=gnu99
- [COMPUTED]           DEVICE_PATH = /dev/ttyACM0 (from MONITOR_PORT)
- [AUTODETECTED]       Size utility: AVR-aware for enhanced output
- [COMPUTED]           BOOTLOADER_PARENT = /usr/share/arduino/hardware/arduino/bootloaders (from ARDUINO_DIR)
-------------------------
mkdir -p build-micro
```

This compiles the code and will give errors if there are some. This is actualy all the same output you would get if you used your Arduino IDE in verbose mode and looked at all the output in the bottom window.

### 6. Flash the Arduino hardware with the compiled Arduino Blink sketch
Now, lets upload the code using `make upload`.

```shell
pi@ixe-05 ~/sketchbook/blink $ make upload
-------------------------
Arduino.mk Configuration:
- [AUTODETECTED]       CURRENT_OS = LINUX
- [COMPUTED]           ARDMK_DIR = /usr/share/arduino (relative to Common.mk)
- [USER]               ARDUINO_DIR = /usr/share/arduino
- [AUTODETECTED]       ARDUINO_VERSION = 105
- [AUTODETECTED]       ARDUINO_PREFERENCES_PATH = /home/pi/.arduino/preferences.txt
- [AUTODETECTED]       ARDUINO_SKETCHBOOK = /home/pi/sketchbook (from arduino preferences file)
- [BUNDLED]            AVR_TOOLS_DIR = /usr/share/arduino/hardware/tools/avr (in Arduino distribution)
- [COMPUTED]           ARDUINO_LIB_PATH = /usr/share/arduino/libraries (from ARDUINO_DIR)
- [DEFAULT]            ARDUINO_CORE_PATH = /usr/share/arduino/hardware/arduino/cores/arduino
- [COMPUTED]           ARDUINO_VAR_PATH = /usr/share/arduino/hardware/arduino/variants (from ARDUINO_DIR)
- [COMPUTED]           BOARDS_TXT = /usr/share/arduino/hardware/arduino/boards.txt (from ARDUINO_DIR)
- [DEFAULT]            USER_LIB_PATH = /home/pi/sketchbook/libraries (in user sketchbook)
- [DEFAULT]            PRE_BUILD_HOOK = pre-build-hook.sh
- [USER]               BOARD_TAG = micro
- [COMPUTED]           OBJDIR = build-micro (from BOARD_TAG)
- [ASSUMED]            MONITOR_BAUDRATE = 9600
- [DEFAULT]            OPTIMIZATION_LEVEL = s
- [DEFAULT]            MCU_FLAG_NAME = mmcu
- [DEFAULT]            CFLAGS_STD = -std=gnu99
- [COMPUTED]           DEVICE_PATH = /dev/ttyACM0 (from MONITOR_PORT)
- [AUTODETECTED]       Size utility: AVR-aware for enhanced output
- [COMPUTED]           BOOTLOADER_PARENT = /usr/share/arduino/hardware/arduino/bootloaders (from ARDUINO_DIR)
-------------------------
mkdir -p build-micro
make reset
make[1]: Entering directory '/home/pi/sketchbook/blink'
/usr/bin/ard-reset-arduino --caterina  /dev/ttyACM0
make[1]: Leaving directory '/home/pi/sketchbook/blink'
make do_upload
make[1]: Entering directory '/home/pi/sketchbook/blink'
/usr/share/arduino/hardware/tools/avr/../avrdude -q -V -D -p atmega32u4 -C /usr/share/arduino/hardware/tools/avr/../avrdude.conf -c avr109 -b 57600 -P /dev/ttyACM0 \
		-U flash:w:build-micro/blink.hex:i

Connecting to programmer: .
Found programmer: Id = "CATERIN"; type = S
    Software Version = 1.0; No Hardware Version given.
Programmer supports auto addr increment.
Programmer supports buffered memory access with buffersize=128 bytes.

Programmer supports the following devices:
    Device code: 0x44

avrdude: AVR device initialized and ready to accept instructions
avrdude: Device signature = 0x1e9587
avrdude: reading input file "build-micro/blink.hex"
avrdude: writing flash (4776 bytes):
avrdude: 4776 bytes of flash written

avrdude: safemode: Fuses OK (E:FB, H:D8, L:DE)

avrdude done.  Thank you.

make[1]: Leaving directory '/home/pi/sketchbook/blink'
```

If everything works, you should see the above output and your Arduino to should flash while programming and then start to blink the LED once per second.

### 7. Flash the Arduino hardware with the compiled Arduino helloYou sketch
Now that we know the Arduino is working and we can upload code (which also means our USB communication is working!) lets upload the `helloYou` sketch.

```shell
pi@ixe-05 ~/sketchbook/blink $ cd ..
pi@ixe-05 ~/sketchbook $ cd helloYouSketch/
pi@ixe-05 ~/sketchbook/helloYouSketch $ ls
build-micro  helloYouSketch.ino  makefile
pi@ixe-05 ~/sketchbook/helloYouSketch $ make upload
-------------------------
Arduino.mk Configuration:
- [AUTODETECTED]       CURRENT_OS = LINUX
- [COMPUTED]           ARDMK_DIR = /usr/share/arduino (relative to Common.mk)
- [USER]               ARDUINO_DIR = /usr/share/arduino
- [AUTODETECTED]       ARDUINO_VERSION = 105
- [AUTODETECTED]       ARDUINO_PREFERENCES_PATH = /home/pi/.arduino/preferences.txt
- [AUTODETECTED]       ARDUINO_SKETCHBOOK = /home/pi/sketchbook (from arduino preferences file)
- [BUNDLED]            AVR_TOOLS_DIR = /usr/share/arduino/hardware/tools/avr (in Arduino distribution)
- [COMPUTED]           ARDUINO_LIB_PATH = /usr/share/arduino/libraries (from ARDUINO_DIR)
- [DEFAULT]            ARDUINO_CORE_PATH = /usr/share/arduino/hardware/arduino/cores/arduino
- [COMPUTED]           ARDUINO_VAR_PATH = /usr/share/arduino/hardware/arduino/variants (from ARDUINO_DIR)
- [COMPUTED]           BOARDS_TXT = /usr/share/arduino/hardware/arduino/boards.txt (from ARDUINO_DIR)
- [DEFAULT]            USER_LIB_PATH = /home/pi/sketchbook/libraries (in user sketchbook)
- [DEFAULT]            PRE_BUILD_HOOK = pre-build-hook.sh
- [USER]               BOARD_TAG = micro
- [COMPUTED]           OBJDIR = build-micro (from BOARD_TAG)
- [DETECTED]           MONITOR_BAUDRATE = 9600  (in sketch)
- [DEFAULT]            OPTIMIZATION_LEVEL = s
- [DEFAULT]            MCU_FLAG_NAME = mmcu
- [DEFAULT]            CFLAGS_STD = -std=gnu99
- [COMPUTED]           DEVICE_PATH = /dev/ttyACM0 (from MONITOR_PORT)
- [AUTODETECTED]       Size utility: AVR-aware for enhanced output
- [COMPUTED]           BOOTLOADER_PARENT = /usr/share/arduino/hardware/arduino/bootloaders (from ARDUINO_DIR)
-------------------------
mkdir -p build-micro
make reset
make[1]: Entering directory '/home/pi/sketchbook/helloYouSketch'
/usr/bin/ard-reset-arduino --caterina  /dev/ttyACM0
make[1]: Leaving directory '/home/pi/sketchbook/helloYouSketch'
make do_upload
make[1]: Entering directory '/home/pi/sketchbook/helloYouSketch'
/usr/share/arduino/hardware/tools/avr/../avrdude -q -V -D -p atmega32u4 -C /usr/share/arduino/hardware/tools/avr/../avrdude.conf -c avr109 -b 57600 -P /dev/ttyACM0 \
		-U flash:w:build-micro/helloYouSketch.hex:i

Connecting to programmer: .
Found programmer: Id = "CATERIN"; type = S
    Software Version = 1.0; No Hardware Version given.
Programmer supports auto addr increment.
Programmer supports buffered memory access with buffersize=128 bytes.

Programmer supports the following devices:
    Device code: 0x44

avrdude: AVR device initialized and ready to accept instructions
avrdude: Device signature = 0x1e9587
avrdude: reading input file "build-micro/helloYouSketch.hex"
avrdude: writing flash (5092 bytes):
avrdude: 5092 bytes of flash written

avrdude: safemode: Fuses OK (E:FB, H:D8, L:DE)

avrdude done.  Thank you.

make[1]: Leaving directory '/home/pi/sketchbook/helloYouSketch'
```

Now that the Arduino code is uploaded, you should see your LED is off (because it isn't running the Blink sketch anymore). Now, let's connect it to the webserver and our webpage.

## Running the webserver with node.js
For this project we are using node.js to create a webserver. Node.js is basically how you run javascript on the server, or server-side javascript. There is a wide community building lot of great open source add on for node.js that make it really easy to do lots of interactive things. For now we will run the webserver and see how our projects works.

First we will navigate to the `helloYou` directory that hosts our project.

```shell
pi@ixe-05 ~/sketchbook/helloYouSketch $ cd
pi@ixe-05 ~ $ cd helloYou/
pi@ixe-05 ~/helloYou $ ls
helloYouSketch.ino  package.json  public  README.md  server.js
pi@ixe-05 ~/helloYou $
```

Then we will run the webserver using to command `node server.js /dev/ttyACM0`.

```shell
pi@ixe-05 ~/helloYou $ node server.js /dev/ttyACM0
listening on *:8000
```

If everything is working, you should see a message in the terminal that the webserver is listening on port 8000.

Now, you can go to you web browser and type your '[hostname]:8000' in the address bar.

For me, the address is "ixe-05.local:8000"

Now you should see a webpage that looks like this and changes from black to white when you press the button connected through the Arduino. You should also be able to click the LED on and off buttons on the webpage to turn the LED on and off!

At this point, you have hardware controlling the webpage, and the webpage controlling hardware!

[[images/helloYouScreens.gif]]

You should also be able to see the messages in the terminal, like this:

```shell
pi@ixe-05 ~/helloYou $ node server.js /dev/ttyACM0
listening on *:8000
a user connected
a user connected
data: light
data: dark
data: light
data: dark
data: light
data: dark
data: light
data: dark
data: light
data: dark
ledOFF
ledON
ledOFF
ledON
ledOFF
ledON
```

To shut down the server, type `control + C` in the terminal.

```shell
ledOFF
ledON
^C
pi@ixe-05 ~/helloYou $
```
# Code Explanation
We can look at a visual explanation of how the system is working in the diagram below.

[[images/IxE_Explanation.gif]]

## Shutting Down your IxE

It is important that you shut down your IxE properly to avoid damaging the filesystem. To shutdown, use the `halt` command.

```shell
sudo halt
```