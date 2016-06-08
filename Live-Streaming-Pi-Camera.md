We can use an open source image streamer to live stream the Pi Camera to a web page. This will allow you to embed a live camera stream into you web page apps.

1) Install `cmake` using `sudo apt-get install cmake`  
2) Install `libjpeg-dev` using `sudo apt-get install libjpeg-dev`  
3) Clone the mjpg-streamer repo from GitHub: https://github.com/jacksonliam/mjpg-streamer  
4) Follow instructions to build and install on the GitHub Page    
    
```
cd mjpg-streamer-experimental
make
sudo make install
```
5) Make sure the camera is installed and enabled using `raspi-config`: https://www.raspberrypi.org/documentation/usage/camera/README.md  
6) Start the image server by running the following from the mjpg-experimental folder

```
export LD_LIBRARY_PATH=.
./mjpg_streamer -o "output_http.so -w ./www" -i "input_raspicam.so"
```
7) Navigate to the image server by going to `http://<your-pi-hostname>.local:8080` in your browser  
**Note that the default is 5 frames per second**

```
pi@ixe11 ~/mjpg-streamer/mjpg-streamer-experimental $ ./mjpg_streamer -o "output_http.so -w ./www" -i "input_raspicam.so"
MJPG Streamer Version.: 2.0
 i: fps.............: 5
 i: resolution........: 640 x 480
 i: camera parameters..............:

Sharpness 0, Contrast 0, Brightness 50
Saturation 0, ISO 400, Video Stabilisation No, Exposure compensation 0
Exposure Mode 'auto', AWB Mode 'auto', Image Effect 'none'
Metering Mode 'average', Colour Effect Enabled No with U = 128, V = 128
Rotation 0, hflip No, vflip No
 o: www-folder-path...: ./www/
 o: HTTP TCP port.....: 8080
 o: username:password.: disabled
 o: commands..........: enabled
 i: Starting Camera
Encoder Buffer Size 81920
```


   
References:
https://github.com/jacksonliam/mjpg-streamer