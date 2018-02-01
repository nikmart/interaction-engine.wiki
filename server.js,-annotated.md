<-- back to [Understanding Hello You](Understanding-Hello-You)
#server.js
```javascript
var express = require('express'); // web server application
var http = require('http');				// http basics
var app = express();							// instantiate express server
var server = http.Server(app);		// connects http library to server
var io = require('socket.io')(server);	// connect websocket library to server
var serverPort = 8000;

var serialport = require('serialport');	// serial library
```
**_Variable declaration._** 
<p>Note:

* the invocation of 'express', which is a server application, 
* the attachment of the http library, which make it a webserver, 
* the attachment of the websocket library, which connects this server to our client,
* the use of the serialport, which connects the RPi to the Arduino

```javascript
// use express to create the simple webapp
app.use(express.static('public'));		// find pages in public directory

// check to make sure that the user calls the serial port for the arduino when
// running the server
if(!process.argv[2]) {
    console.error('Usage: node '+process.argv[1]+' SERIAL_PORT');
    process.exit(1);
}
```
**_Argument check._** 
When the server.js file is run from the command line, it needs to include an argument which is the serial port (e.g. '/dev/ttyACM0' where the Arduino is found. This bit of code will cause server.js to exit with an error message if that argument is not provided. It does not check to make sure that the port works, or that the Arduino code is running properly, just that an file address is provided for the port. 
```javascript

// start the serial port connection and read on newlines
var serial = new serialport.SerialPort(process.argv[2], {
    parser: serialport.parsers.readline('\r\n')
});
```
**_Arduino Serial Port connection._** 
This creates a serial port connection to the Arduino, and specifies how to parse the lines.
 
```javascript

// this is the websocket event handler and say if someone connects
// as long as someone is connected, listen for messages
io.on('connect', function(socket) {
    console.log('a user connected');

    // if you get the 'ledON' msg, send an 'H' to the arduino
    socket.on('ledON', function() {
        console.log('ledON');
        serial.write('H');
    });

    // if you get the 'ledOFF' msg, send an 'L' to the arduino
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
**_Client connection._** 
This specifies what to do with connections and messages from client (e.g. you on the web browser!). 
 
```javascript


// this is the serial port event handler.
// read the serial data coming from arduino - you must use 'data' as the first argument
// and send it off to the client using a socket message
serial.on('data', function(data) {
    console.log('data:', data);
    io.emit('server-msg', data);
});
```
**_Arduino event handler._** 
This specifies what to do with connections and messages from Arduino. Here, it logs those messages to the console, with the tag 'data', and it passes those messages on to the client web-browsers, with the tag 'server-msg.'
 
```javascript


// start the server and say what port it is on
server.listen(serverPort, function() {
    console.log('listening on *:%s', serverPort);
});
```
**_Console output_**
This writes messages to the terminal where the server.js code was run, for local debugging, kind of like a 'printf()' statement.

<-- back to [Understanding Hello You](Understanding-Hello-You)