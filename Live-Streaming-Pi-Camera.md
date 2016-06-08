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

   
References:
https://github.com/jacksonliam/mjpg-streamer