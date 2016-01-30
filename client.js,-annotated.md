<-- back to [Understanding Hello You](Understanding-Hello-You)
#index.html
```html
<!doctype html>
<html>
    <head>
        <meta charset="utf8"/>
        <title>Interaction Engine - Hello You!</title>
        <script src="/socket.io/socket.io.js"></script>
        <script src="client.js"></script>
    </head>
````
**_inclusion of socket.io.js and client.js_**

Most of the stuff here is standard html code, but the included javascripts are what enable live functions here.
````html

    <body>
        <body bgcolor="#000">
        <button onclick="ledON()">LED ON</button>
        <button onclick="ledOFF()">LED OFF</button>
```
ledON() and ledOFF() are defined in the client.js file below. They get called when someone clicks the associated button on the webpage.
````html
    </body>
</html>
```
#client.js
```javascript
var socket = io();
```
**_Variable declaration._** This library explains sets up the communication with the server on the RPi.

```javascript
// send out LedOn message over socket
function ledON() {
    socket.emit('ledON');
}

// send out ledOFF message over socket
function ledOFF() {
    socket.emit('ledOFF');
}
```
**_CLIENT OUTPUT._** These functions send 'ledON' and 'ledOFF' messages to the IxE server.
````
// read the data from the message that the server sent and change the
// background of the webpage based on the data in the message
socket.on('server-msg', function(msg) {
    console.log('msg:', msg);
    switch(msg) {
        case 'light':
            document.body.style.backgroundColor = 'white';
            console.log('white')
            break;
        case 'dark':
            document.body.style.backgroundColor = 'black';
            console.log('black');
            break;
    }
});
```
**_CLIENT INPUT. _** This changes the background color of the webpage based on messages from the IxE server.
<-- back to [Understanding Hello You](Understanding-Hello-You)