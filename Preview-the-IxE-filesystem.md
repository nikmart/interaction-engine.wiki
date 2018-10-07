### 1. Overview 
   Here's an overview of the file structure within the RPi where we're working.

Type `tree -L 3`


```shell
pi@ixe00:~ $ tree -L 3
.
├── Desktop
│   ├── image.jpg
│   └── VideoStream.avi
├── Documents
│   ├── match5.wav
│   ├── memorypuzzle_obfuscated.py
│   ├── memorypuzzle.py
│   ├── pentomino.py
│   ├── pinkgirl.png
│   ├── Plain_Block.png
│   ├── princess.png
│   ├── RedSelector.png
│   ├── Rock.png
│   ├── Selector.png
│   ├── simulate.py
│   ├── slidepuzzle.py
│   ├── squirrel.png
│   ├── squirrel.py
│   ├── Star.png
│   ├── starPusherLevels.txt
│   ├── starpusher.py
│   ├── star_solved.png
│   ├── star_title.png
│   ├── tetrisb.mid
│   ├── tetrisc.mid
│   ├── tetrominoforidiots.py
│   ├── tetromino.py
│   ├── Tree_Short.png
│   ├── Tree_Tall.png
│   ├── Tree_Ugly.png
│   ├── Wall_Block_Tall.png
│   ├── Wood_Block_Tall.png
│   └── wormy.py
├── sketchbook
│   ├── Arduino.mk -> /usr/share/arduino/Arduino.mk
│   ├── blink
│   │   ├── blink.ino
│   │   ├── build-uno
│   │   └── makefile
│   └── helloYou
│       ├── build-uno
│       ├── helloYouSketch.ino
│       └── makefile
├── Templates
└── Videos

42 directories, 127 files
```
### 2. Home directory

Let's look at what is in the home directory

Type `ls`

```shell
pi@ixe00 ~ $ ls
helloYou  node_tests  sketchbook
```

### 3. helloYou pokearound

   Let's look at what is in our main example code directory.

Type `cd helloYou` and then `ls`

```shell
pi@ixe00 ~ $ cd helloYou/
pi@ixe00 ~/helloYou $ ls
helloYouSketch.ino  node_modules  package.json  public  README.md  server.js
pi@ixe00 ~/helloYou $ 
```
The heart of the IxE is in server.js, so let's look at that, quickly for now.

Type `cat server.js`


```shell
pi@ixe00 ~/helloYou $ cat server.js
/*
server.js

Author: Nikolas Martelaro (nmartelaro@gmail.com)

Purpose: This is the server that runs the web aplicaiton and the serial
communication with the microcontroller. Messaging to the microcontroller is done
using serial. Messaging to the webapp is done using WebSocket.

Usage: node server.js SERIAL_PORT (Ex: node server.js /dev/ttyUSB0)

Notes: You will need to specify what port you would like the web app to be
served from. You will also need to include the serial port address as a command
line input.
*/

var express = require('express'); // web server application
var app = express(); // webapp
var http = require('http').Server(app); // connects http library to server
var io = require('socket.io')(http); // connect websocket library to server
var serverPort = 8000;
var SerialPort = require('serialport'); // serial library
var Readline = SerialPort.parsers.Readline; // read serial data as lines

//---------------------- WEBAPP SERVER SETUP ---------------------------------//
// use express to create the simple webapp
app.use(express.static('public')); // find pages in public directory

// check to make sure that the user provides the serial port for the arduino
// when running the server
if (!process.argv[2]) {
  console.error('Usage: node ' + process.argv[1] + ' SERIAL_PORT');
  process.exit(1);
}

// start the server and say what port it is on
http.listen(serverPort, function() {
  console.log('listening on *:%s', serverPort);
});
//----------------------------------------------------------------------------//


//---------------------- SERIAL COMMUNICATION --------------------------------//
// start the serial port connection and read on newlines
const serial = new SerialPort(process.argv[2], {});
const parser = new Readline({
  delimiter: '\r\n'
});

// Read data that is available on the serial port and send it to the websocket
serial.pipe(parser);
parser.on('data', function(data) {
  console.log('Data:', data);
  io.emit('server-msg', data);
});
//----------------------------------------------------------------------------//


//---------------------- WEBSOCKET COMMUNICATION -----------------------------//
// this is the websocket event handler and say if someone connects
// as long as someone is connected, listen for messages
io.on('connect', function(socket) {
  console.log('a user connected');

  // if you get the 'ledON' msg, send an 'H' to the arduino
  socket.on('ledON', function() {
    console.log('ledON');
    serial.write('H');
  });

  // if you get the 'ledOFF' msg, send an 'H' to the arduino
  socket.on('ledOFF', function() {
    console.log('ledOFF');
    serial.write('L');
  });

  // if you get the 'disconnect' message, say the user disconnected
  socket.on('disconnect', function() {
    console.log('user disconnected');
  });
});
//----------------------------------------------------------------------------//
pi@ixe00 ~/helloYou $ 
```
Let's peek at the client files.

Type `cd public`, then `ls`, then `cat index.html`

```shell
pi@ixe00 ~/helloYou $ cd public
pi@ixe00 ~/helloYou/public $ ls
client.js  index.html
pi@ixe00 ~/helloYou/public $ cat index.html
<!doctype html>
<html>
    <head>
        <meta charset="utf8"/>
        <title>Interaction Engine - Hello You!</title>
        <script src="/socket.io/socket.io.js"></script>
    </head>
    <body>
        <body bgcolor="#000">
        <button onclick="ledON()">LED ON</button>
        <button onclick="ledOFF()">LED OFF</button>
        <script src="client.js"></script>
    </body>
</html>
```

Type `cat client.js`

```shell
pi@ixe00 ~/helloYou/public $ cat client.js
/*
client.js

Author: Nikolas Martelaro (nmartelaro@gmail.com)

Purpose: This run the interactivity and communication for the web app. This file
is served to the users web browser and executes on the browser.

Usage: This file is called automatically when the webpage is served.
*/

// WebSocket connection setup
var socket = io();

// send out LedOn message over socket
function ledON() {
  socket.emit('ledON');
}

// send out ledOFF message over socket
function ledOFF() {
  socket.emit('ledOFF');
}

// read the data from the message that the server sent and change the
// background of the webpage based on the data in the message
socket.on('server-msg', function(msg) {
  msg = msg.toString();
  console.log('msg:', msg);
  switch (msg) {
    case "light":
      document.body.style.backgroundColor = "white";
      console.log("white")
      break;
    case "dark":
      document.body.style.backgroundColor = "black";
      console.log("black");
      break;
    default:
      //console.log("somthing else");
      break;
  }
});
pi@ixe00 ~/helloYou/public $ 
```
Let's go back out to the home directory and look at our Arduino sketchbook.

Type `cd`, then `cd sketchbook`, then `ls`, then `cd helloYouSketch`, and so on... 


```shell
pi@ixe00 ~/helloYou/public $ cd
pi@ixe00 ~ $ cd sketchbook
pi@ixe00 ~/sketchbook $ ls
Arduino.mk  blink  helloYouSketch  libraries  newProject  potSense
pi@ixe00 ~/sketchbook $ cd helloYouSketch/
pi@ixe00 ~/sketchbook/helloYouSketch $ ls
build-uno  helloYouSketch.ino  makefile
pi@ixe00 ~/sketchbook/helloYouSketch $ 
```
### 4. Hello World with Node

Let's try a Hello World with Node.js
```shell
pi@ixe00 ~/sketchbook/helloYouSketch $ cd 
pi@ixe00 ~ $ ls
helloYou  node_test  sketchbook
pi@ixe00 ~ $ cd node_test
pi@ixe00 ~/node_test $ ls
test.js
pi@ixe00 ~/node_test $ node test.js 
Hello World
```

If you try to run a file in the wrong folder, it'll give you an error. 

```shell
pi@ixe00 ~/node_test $ cd 
pi@ixe00 ~ $ node test.js 
module.js:338
    throw err;
          ^
Error: Cannot find module '/home/novice/test.js'
    at Function.Module._resolveFilename (module.js:336:15)
    at Function.Module._load (module.js:278:25)
    at Function.Module.runMain (module.js:501:10)
    at startup (node.js:129:16)
    at node.js:814:3
pi@ixe00 ~ $ node node_tests/test.js 
Hello World
pi@ixe00 ~ $ 
```