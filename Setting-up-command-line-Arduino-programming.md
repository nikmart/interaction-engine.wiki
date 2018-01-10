### Setting up command line Arduino programming on RPi

Make sure the the Arduino IDE is installed, this is a requirement.
  
  ```shell
  sudo apt-get install arduino
  ```

You will also need Python Serial 

  ```shell
  pip install pyserial
  ```

More info here:

   [https://github.com/sudar/Arduino-Makefile]

This guide will show how to setup a toolchain to compile and upload Arduino programs using the command line

1. Install the `arduino-mk` package

  ```shell
  sudo apt-get install arduino-mk
  ```
2. Create a sketchbook and a demo sketch file

  ```shell
  mkdir ~/sketchbook
  cd ~/sketchbook
  ln -s /usr/share/arduino/Arduino.mk
  mkdir blink
  cd blink
  sudo nano blink.ino
  ```
3. We will code the basic `blink` sketch to test

  ```cpp
  // Blink sketch
  int led = 13;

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

4. Plug in your Arduino and see what port it is one using `ls /dev/tty*`. In my case the Arduino is `/dev/ttyACM0` for the Arduino Pro Micro I am using.

5. Create the makefile

  ```shell
  sudo nano makefile
  ```
  *** NOTE: You will need to check what Arduino type (uno, nano, micro, etc.) you are using as well as what tty port it is on ***
  ```cmake
  BOARD_TAG = uno
  ARDUINO_PORT = /dev/ttyUSB0
  ARDUINO_LIBS =
  ARDUINO_DIR = /usr/share/arduino
  include ../Arduino.mk
  ```
6. Run make and upload to the board using

  ```shell
  make
  make upload
  ```

Sources:

1. <http://www.linuxcircle.com/2013/05/15/programming-and-uploading-arduino-sketch-without-ide/>

2. <https://github.com/sudar/Arduino-Makefile>

3. <http://hackaday.com/2015/10/01/arduino-development-theres-a-makefile-for-that/>