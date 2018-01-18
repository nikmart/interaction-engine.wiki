Let's run the "Hello You" example to see how the webpage served from the IxE interacts with hardware connected to the IxE and visa versa.

###1. Build Arduino circuit on breadboard.

In this example, we will have a button connected to an Arduino attached to the IxE via a USB cable change the background color of our webpage. Then we can use a button on the webpage to turn an LED on the Arduino on and off.

For this example, we will need this circuit, with the button connected to `pin 2`. The LED is built in on the board and connected to `pin 13`.

[[images/metroCircuit.png]]

### 2.  Find Arduino sketch file
With the circuit built, we will need to program the Arduino. You can do this with your laptop and Arduino IDE if you want. But for now, we would like to show you a tool for compiling and uploading code from the command line called ArduinoMK. This is useful for doing over the air updates to your code and means you don't have to unplug or uninstall your Arduino each time you want to change the firmware. This is really nice when you have it embedded into a project.

For now, we will just upload prebuilt code.

In the `home` directory there is a `sketchbook` directory that is where the Arduino examples are. Let's change directories and list the contents.

```shell
pi@ixe05 ~ $ cd sketchbook/
pi@ixe05 ~/sketchbook $ ls
Arduino.mk  blink  helloYouSketch
```

Inside are directories for examples. Let's upload `blink` first to show you how ArduinoMK works.

Change directories to `blink` and list the contents.

```shell
pi@ixe05 ~/sketchbook/blink $ ls
blink.ino  build-uno  makefile
```

Inside you will see `blink.ino` and `makefile`. ArduinoMK uses `make` to compile and upload our projects. The `blink.ino` is the Arduino sketch we want to upload. The `makefile` has setting info to tell ArduinoMK what type of Arduino to compile for and what port the Arduino is on.

### 3.  Check port of Arduino board.

To see what port the Arduino is on we can us `ls /dev/tty*` (`*` is a wildcard, giving us al listings with anything after the `*`). In this case, the Arduino Uno we use is usually at `/dev/ttyUSB*` where `*` will be a number and most of the time is 0.

```shell
pi@ixe05 ~/sketchbook/blink $ ls /dev/ttyUSB*
/dev/ttyUSB0
```

This tells us that we have a port at `/dev/ttyUSB0`, which is our Arduino. We will need to remember this later.

### 4.  Check makefile.
For now, lets just check our `makefile` to make sure to settings are correct.

```shell
pi@ixe05 ~/sketchbook/blink $ cat makefile
BOARD_TAG = uno
ARDUINO_PORT = /dev/ttyUSB0
ARDUINO_LIBS =
ARDUINO_DIR = /usr/share/arduino
include ../Arduino.mk
```

Here we can see that board type is `uno` and the port is set correctly to `/dev/ttyUSB0`. We are now ready to compile an upload our code.

### 5. Compile Arduino Code
To compile code, use the command `make`.

```shell
pi@ixe05 ~/sketchbook/blink $ make
-------------------------
Arduino.mk Configuration:
- [AUTODETECTED]       CURRENT_OS = LINUX 
- [USER]               ARDUINO_DIR = /usr/share/arduino 
- [COMPUTED]           ARDMK_DIR = /usr/share/arduino (relative to Common.mk)
- [AUTODETECTED]       ARDUINO_VERSION = 105 
- [DEFAULT]            ARCHITECTURE =  
- [DEFAULT]            ARDMK_VENDOR = arduino 
- [AUTODETECTED]       ARDUINO_PREFERENCES_PATH = /home/pi/.arduino/preferences.txt 
- [DEFAULT]            ARDUINO_SKETCHBOOK = /home/pi/sketchbook 
- [BUNDLED]            AVR_TOOLS_DIR = /usr/share/arduino/hardware/tools/avr (in Arduino distribution)
- [COMPUTED]           ARDUINO_LIB_PATH = /usr/share/arduino/libraries (from ARDUINO_DIR)
- [COMPUTED]           ARDUINO_VAR_PATH = /usr/share/arduino/hardware/arduino//variants (from ARDUINO_DIR)
- [COMPUTED]           BOARDS_TXT = /usr/share/arduino/hardware/arduino//boards.txt (from ARDUINO_DIR)
- [DEFAULT]            USER_LIB_PATH = /home/pi/sketchbook/libraries (in user sketchbook)
- [DEFAULT]            PRE_BUILD_HOOK = pre-build-hook.sh 
- [USER]               BOARD_TAG = uno 
- [COMPUTED]           CORE = arduino (from build.core)
- [COMPUTED]           VARIANT = standard (from build.variant)
- [COMPUTED]           OBJDIR = build-uno (from BOARD_TAG)
- [COMPUTED]           ARDUINO_CORE_PATH = /usr/share/arduino/hardware/arduino//cores/arduino (from ARDUINO_DIR, BOARD_TAG and boards.txt)
- [ASSUMED]            MONITOR_BAUDRATE = 9600 
- [DEFAULT]            OPTIMIZATION_LEVEL = s 
- [DEFAULT]            MCU_FLAG_NAME = mmcu 
- [DEFAULT]            CFLAGS_STD = -std=gnu11 -flto -fno-fat-lto-objects 
- [DEFAULT]            CXXFLAGS_STD = -std=gnu++11 -fno-threadsafe-statics -flto 
- [COMPUTED]           DEVICE_PATH = /dev/ttyUSB0 (from MONITOR_PORT)
- [DEFAULT]            FORCE_MONITOR_PORT =  
- [AUTODETECTED]       Size utility: AVR-aware for enhanced output
- [COMPUTED]           BOOTLOADER_PARENT = /usr/share/arduino/hardware/arduino//bootloaders (from ARDUINO_DIR)
- [COMPUTED]           ARDMK_VERSION = 1.5 
- [COMPUTED]           CC_VERSION = 4.9.2 (avr-gcc)
-------------------------
mkdir -p build-uno
/usr/share/arduino/hardware/tools/avr/bin/avr-objcopy -j .eeprom --set-section-flags=.eeprom='alloc,load' \
	--no-change-warnings --change-section-lma .eeprom=0 -O ihex build-uno/blink.elf build-uno/blink.eep
```

This compiles the code and will give errors if there are some. This is actualy all the same output you would get if you used your Arduino IDE in verbose mode and looked at all the output in the bottom window.

### 6. Flash the Arduino hardware with the compiled Arduino Blink sketch
Now, lets upload the code using `make upload`.

```shell
pi@ixe05 ~/sketchbook/blink $ make upload
-------------------------
Arduino.mk Configuration:
- [AUTODETECTED]       CURRENT_OS = LINUX 
- [USER]               ARDUINO_DIR = /usr/share/arduino 
- [COMPUTED]           ARDMK_DIR = /usr/share/arduino (relative to Common.mk)
- [AUTODETECTED]       ARDUINO_VERSION = 105 
- [DEFAULT]            ARCHITECTURE =  
- [DEFAULT]            ARDMK_VENDOR = arduino 
- [AUTODETECTED]       ARDUINO_PREFERENCES_PATH = /home/pi/.arduino/preferences.txt 
- [DEFAULT]            ARDUINO_SKETCHBOOK = /home/pi/sketchbook 
- [BUNDLED]            AVR_TOOLS_DIR = /usr/share/arduino/hardware/tools/avr (in Arduino distribution)
- [COMPUTED]           ARDUINO_LIB_PATH = /usr/share/arduino/libraries (from ARDUINO_DIR)
- [COMPUTED]           ARDUINO_VAR_PATH = /usr/share/arduino/hardware/arduino//variants (from ARDUINO_DIR)
- [COMPUTED]           BOARDS_TXT = /usr/share/arduino/hardware/arduino//boards.txt (from ARDUINO_DIR)
- [DEFAULT]            USER_LIB_PATH = /home/pi/sketchbook/libraries (in user sketchbook)
- [DEFAULT]            PRE_BUILD_HOOK = pre-build-hook.sh 
- [USER]               BOARD_TAG = uno 
- [COMPUTED]           CORE = arduino (from build.core)
- [COMPUTED]           VARIANT = standard (from build.variant)
- [COMPUTED]           OBJDIR = build-uno (from BOARD_TAG)
- [COMPUTED]           ARDUINO_CORE_PATH = /usr/share/arduino/hardware/arduino//cores/arduino (from ARDUINO_DIR, BOARD_TAG and boards.txt)
- [ASSUMED]            MONITOR_BAUDRATE = 9600 
- [DEFAULT]            OPTIMIZATION_LEVEL = s 
- [DEFAULT]            MCU_FLAG_NAME = mmcu 
- [DEFAULT]            CFLAGS_STD = -std=gnu11 -flto -fno-fat-lto-objects 
- [DEFAULT]            CXXFLAGS_STD = -std=gnu++11 -fno-threadsafe-statics -flto 
- [COMPUTED]           DEVICE_PATH = /dev/ttyUSB0 (from MONITOR_PORT)
- [DEFAULT]            FORCE_MONITOR_PORT =  
- [AUTODETECTED]       Size utility: AVR-aware for enhanced output
- [COMPUTED]           BOOTLOADER_PARENT = /usr/share/arduino/hardware/arduino//bootloaders (from ARDUINO_DIR)
- [COMPUTED]           ARDMK_VERSION = 1.5 
- [COMPUTED]           CC_VERSION = 4.9.2 (avr-gcc)
-------------------------
mkdir -p build-uno
make reset
make[1]: Entering directory '/home/pi/sketchbook/blink'
/usr/bin/ard-reset-arduino  /dev/ttyUSB0
make[1]: Leaving directory '/home/pi/sketchbook/blink'
make do_upload
make[1]: Entering directory '/home/pi/sketchbook/blink'
/usr/share/arduino/hardware/tools/avr/../avrdude -q -V -p atmega328p -C /usr/share/arduino/hardware/tools/avr/../avrdude.conf -D -c arduino -b 115200 -P /dev/ttyUSB0 \
		-U flash:w:build-uno/blink.hex:i

avrdude: AVR device initialized and ready to accept instructions
avrdude: Device signature = 0x1e950f (probably m328p)
avrdude: reading input file "build-uno/blink.hex"
avrdude: writing flash (914 bytes):
avrdude: 914 bytes of flash written

avrdude: safemode: Fuses OK (E:00, H:00, L:00)

avrdude done.  Thank you.

make[1]: Leaving directory '/home/pi/sketchbook/blink'
```

If everything works, you should see the above output and your Arduino to should flash while programming and then start to blink the LED once per second.

### 7. Flash the Arduino hardware with the compiled Arduino helloYou sketch
Now that we know the Arduino is working and we can upload code (which also means our USB communication is working!) lets upload the `helloYou` sketch.

```shell
pi@ixe05 ~/sketchbook/blink $ cd ..
pi@ixe05 ~/sketchbook $ cd helloYouSketch/
pi@ixe05 ~/sketchbook/helloYouSketch $ ls
build-micro  helloYouSketch.ino  makefile
pi@ixe05 ~/sketchbook/helloYouSketch $ make upload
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
pi@ixe05 ~/sketchbook/helloYouSketch $ cd
pi@ixe05 ~ $ cd helloYou/
pi@ixe05 ~/helloYou $ ls
helloYouSketch.ino  package.json  public  README.md  server.js
pi@ixe05 ~/helloYou $
```

Then we will run the webserver using to command `node server.js /dev/ttyACM0`.

```shell
pi@ixe05 ~/helloYou $ node server.js /dev/ttyACM0
listening on *:8000
```

If everything is working, you should see a message in the terminal that the webserver is listening on port 8000.

Now, you can go to you web browser and type your '[hostname]:8000' in the address bar.

For me, the address is "ixe05.local:8000"

Now you should see a webpage that looks like this and changes from black to white when you press the button connected through the Arduino. You should also be able to click the LED on and off buttons on the webpage to turn the LED on and off!

At this point, you have hardware controlling the webpage, and the webpage controlling hardware!

[[images/helloYouScreens.gif]]

You should also be able to see the messages in the terminal, like this:

```shell
pi@ixe05 ~/helloYou $ node server.js /dev/ttyACM0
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
pi@ixe05 ~/helloYou $
```
