### Simple "Hello You" example

This tutorial will go over how to get the "Hello You" sample project working. It will go through how to get the sample code and run the example. This will give a cursory overview of the different parts of the system. More in depth explanations will be in different tutorials.

#### Downloading the sample code from GitHub

To get the sample code on your RPi, clone the repository located here: https://github.com/nikmart/interaction-engine

To get the code using the command line on the RPi, copy the clone link on the webpage: https://github.com/nikmart/interaction-engine.git while you are in a directory that you would like the repository to live (ex. /pi/home)

When you run the `git clone` command, you can name your repository yourself, for example, I will name this 'helloYou'

```shell
git clone https://github.com/nikmart/interaction-engine.git helloYou
```

Once the repository is checked out, you should have the code inside of a directory called `helloYou`

```shell
pi@cdrrpi0 ~ $ ls
Desktop    Downloads  Music         nodeTests  Public        sketchbook  Videos
Documents  helloYou   node_modules  Pictures   python_games  Templates
```

#### What's inside?
Now that you have the code, lets take a look at what is inside and go through what each of the code parts is.

```shell
pi@cdrrpi0 ~ $ cd helloYou/
pi@cdrrpi0 ~/helloYou $ ls
helloYouSketch.ino  npm-debug.log  public     server.js
node_modules        package.json   README.md  sketch.ino
```

`server.js` is the primary file for setting up the webserver and managing the serial communication between the Arduino and the server running on the RPi.

`helloYouSketch.ino` is the Arduino sketch that controls physical input and output to the real world and manages communication via serial with the node server.

Inside of the `public` folder, there are two file more file used for the user facing webpage.

`index.html` is the webpage code. It lays out the button controls used in this example and links these controls to the `client.js` functions that execute dynamic commands.

`client.js` executes dynamic functions based on either user input on the webpage, or messages to and from the `server.js` script.

#### Getting things working - installing libraries
In order for the software to work, we need to install some libraries. In this example, we use `express`, `serialport`, and `socket.io` within the node server. These libraries give us high level functionality for things like creating a web app, managing the serial communication, and allowing us to communicate event messages between files like `server.js` and `client.js`.

To install these libraries, go to your home directory and then, use `npm` to install. Note that these make take some time to install.

```shell
npm install express
npm install socket.io
npm install serialport
```
#### Load the Arduino code and build the circuit
For you to see anything happening in the real world, you will need to load the Arduino code and build the circuit. In this example, I am using the Adafruit Metro Mini which is basically a bread-boardable Arduino Uno (and serial capable Arduino should work through). It has an onboard LED on pin 13 which is used as the light. We will attach a button to pin 2 as our input.

#### Run the node server
With the circuit built and the Arduino connected to the RPi via a USB cable, we can run the node server.

```shell
pi@cdrrpi0 ~/helloYou $ nodejs server.js /dev/ttyUSB0
listening on *:8000
```
Note that you need to provide the serial port that the Arduino is on for this code to work.

Once the server is running, you will see console messages that may be useful for debugging.

To interact with the system, open up a web browser on you PC and navigate to the webpage being hosted on the RPi at port 8000. On my system I would go to:

http://192.168.1.187:8000

On the page, you will see two buttons `ledOn` and `ledOff`. These control the onboard LED on the Arduino. Try clicking them and see that the LED does turn on and off.

You will also notice that the page is black. The button connected to the Arduino controls the page color. Try pressing the button to turn the page white.

If all of this is working, then you are running the basic example code and all the communication channels are working. Now we can dive into the code in some other tutorials to see what is going on and how to add our own items.

Sources:
[1] https://git-scm.com/book/en/v2/Git-Basics-Getting-a-Git-Repository
