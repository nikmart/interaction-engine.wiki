Here's an overview of the file structure within the RPi where we're working.

```shell
novice@ixe04 ~ $ tree -L 3
.
├── helloYou
│   ├── helloYouSketch.ino
│   ├── node_modules
│   │   ├── express
│   │   ├── media
│   │   ├── node-pre-gyp
│   │   ├── serialport
│   │   └── socket.io
│   ├── package.json
│   ├── public
│   │   ├── client.js
│   │   └── index.html
│   ├── README.md
│   └── server.js
├── node_tests
│   └── test.js
└── sketchbook
    ├── Arduino.mk -> /usr/share/arduino/Arduino.mk
    ├── blink
    │   ├── blink.ino
    │   ├── build-micro
    │   └── makefile
    ├── helloYouSketch
    │   ├── build-micro
    │   ├── helloYouSketch.ino
    │   └── makefile
    ├── libraries
    │   └── readme.txt
    ├── newProject
    │   ├── build-micro
    │   ├── makefile
    │   └── newSketch.ino
    └── potSense
        ├── build-micro
        ├── makefile
        └── potSense.ino

19 directories, 17 files
novice@ixe05 ~ $ 
```