<-- back to [Understanding Hello You](Understanding-Hello-You)
## server.js

**_Variable declaration._** 
```javascript
var express = require('express'); // web server application
var app = express(); // webapp
var http = require('http').Server(app); // connects http library to server
var io = require('socket.io')(http); // connect websocket library to server
var serverPort = 8000;
var SerialPort = require('serialport'); // serial library
var Readline = SerialPort.parsers.Readline; // read serial data as lines
```
<p>Note:

* the invocation of `express`, which is a server application, 
* the attachment of the `http` library, which make it a webserver, 
* the attachment of the `websocket` library, which connects this server to our client,
* the use of the `serialport`, which connects the RPi to the Arduino and parses the input

**_Argument check._** 
When the server.js file is run from the command line, it needs to include an argument which is the serial port (e.g. '/dev/ttyUSB0' where the Arduino is found. This bit of code will cause server.js to exit with an error message if that argument is not provided. It does not check to make sure that the port works, or that the Arduino code is running properly, just that a file address is provided for the port. 

```javascript
// use express to create the simple webapp
app.use(express.static('public')); // find pages in public directory

// check to make sure that the user provides the serial port for the arduino
// when running the server
if (!process.argv[2]) {
  console.error('Usage: node ' + process.argv[1] + ' SERIAL_PORT');
  process.exit(1);
}
```

**_Arduino Serial Port connection._** 
This creates a serial port connection to the Arduino and specifies how to parse the lines.

```javascript

// start the serial port connection and read on newlines
const serial = new SerialPort(process.argv[2], {});
const parser = new Readline({
  delimiter: '\r\n'
});
```

**_Client connection._** 
This specifies what to do with connections and messages from client (e.g. you on the web browser!). 
 
```javascript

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
```

**_Arduino event handler._** 
This specifies what to do with connections and messages from Arduino. Here, it logs those messages to the console, with the tag 'data', and it passes those messages on to the client web-browsers, with the tag 'server-msg.'

```javascript
// Read data that is available on the serial port and send it to the websocket
serial.pipe(parser);
parser.on('data', function(data) {
  console.log('Data:', data);
  io.emit('server-msg', data);
});
```

**_Console output_**
This writes messages to the terminal where the server.js code was run, for local debugging, kind of like a 'printf()' statement.
 
```javascript
// start the server and say what port it is on
http.listen(serverPort, function() {
  console.log('listening on *:%s', serverPort);
});
```


<-- back to [Understanding Hello You](Understanding-Hello-You)