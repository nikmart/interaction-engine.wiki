### Setting up audio playback on the RPi with Raspbian

*This guide was written while use Raspbian Jessie*

*Note: This guide will assume you are using the onboard, analog audio jack. There are know issue with this jack in terms of audio quality since it is only 11-bit resolution. For better audio, I recommend getting and USB DAC (Digital to Analog converter) and using that.*

In this guide we will show how to use audio on the Raspberry Pi.

The audio should default to the analog output as login as there is no HDMI plugged in, but if you need to set the audio to be on the analog output, follow the instructions here:

https://www.raspberrypi.org/documentation/configuration/audio-config.md

With the audio set to the analog output, lets make sure everything is working. You can run speaker tests using the following commands to check left and right.
```shell
speaker-test -c 2
```
This tells the system to run a speaker test assuming 2 speakers, left and right.

If everything is working correctly, you should hear pink noise on the left and then the right channel separately.

If you can't hear anything, check that the audio output is set to the analog output (headphone jack) with the above link.

Now we can adjust the audio volume. For this, we will use `alsamixer` which is a graphical command line tool to adjust audio settings.

```
alsamixer
```
You should then see a screen that has a volume output. Change the output to the level you would like and then hit ESC to exit.

I usually put the audio at about 50 - 80. As mentioned earlier, the analog audio output of the RPi not great. IF the levels are too low, you will hear a lot of noise and if it is too high, the audio might clip. If you need things to be quieter or louder then consider a USB DAC.

We can test that things sound alright using another test that speaks on each channel.

```
speaker-test -t wav -c 2
```

### Playing audio files

The easiest way to play audio files is the use the built in alsa player `aplay`. We can only play WAV files using `aplay` but it is already built into the system and is a nice place to start.

For this example, I have preloaded a bunch of non-verbal robot sounds (think R2-D2). These sounds are useful for creating robotic noises. These sounds are actually designed to convey emotion as described in this paper:

Read, R. and Belpaeme, T. (2012) How to Use Non-Linguistic Utterances to Convey Emotion in Child-Robot Interaction. *Proceedings of Human-Robot Interaction (HRI'12)*, Boston, MA, March 6th-8th 2012.

From the home directory, navigate to the `audio` and then `SampleNLUs` directory.

```sh
cd audio/SampleNLUs
```

To list to the sounds, we use `aplay` and then the filename

```sh
aplay sound-0.wav
```

You should here the sound through you speakers. There are 200 sounds to choose from.

We can also play some music that is in WAV format. Inside the `audio` directory, navigate to the `Frequency-Bartlebeats` directory. This directory contains the great electronic album by Bartlebeats, who also works for Adafruit. You can download his album here:

https://bartlebeats.bandcamp.com/album/frequency

or buy it on vinyl here:

https://www.adafruit.com/products/1688

Once you are in the directory to play a song. Remember you can use `ls` to list the files in the directory and get the filenames.

```sh
pi@cdrrpi0 ~/audio $ cd Frequency-Bartlebeats/
pi@cdrrpi0 ~/audio/Frequency-Bartlebeats $ ls
bartlebeats - Frequency - 01 Idea3.wav
bartlebeats - Frequency - 02 Carpeter.wav
bartlebeats - Frequency - 03 Neat Please.wav
bartlebeats - Frequency - 04 Smart Forever.wav
bartlebeats - Frequency - 05 Mad Bugs Test.wav
bartlebeats - Frequency - 06 Daisy.wav
bartlebeats - Frequency - 07 Part 6.wav
bartlebeats - Frequency - 08 University.wav
bartlebeats - Frequency - 09 Discovered.wav
bartlebeats - Frequency - 10 Shooter.wav
bartlebeats - Frequency - 11 2011 Lookalike.wav
bartlebeats - Frequency - 12 6_6_12.wav
bartlebeats - Frequency - 13 Small Selective.wav
bartlebeats - Frequency - 14 Tall Bird.wav
bartlebeats - Frequency - 15 Clay Guys.wav
bartlebeats - Frequency - Back_ORIG.jpg
cover.jpg

pi@cdrrpi0 ~/audio/Frequency-Bartlebeats $ aplay bartlebeats\ -\ Frequency\ -\ 01\ Idea3.wav
Playing WAVE 'bartlebeats - Frequency - 01 Idea3.wav' : Signed 16 bit Little Endian, Rate 44100 Hz, Stereo
```

One thing you will realize quickly is that there an no controls for `aplay`. To stop the song, you need to kill the process using `Ctrl-C`. We will get to controls later, but for now, `aplay` works fine for just playing those small sound clips.

### Playing MP3 files

Now that we have audio working, it would be nice to play thing in other audio formats other than WAV. While WAV is a nice audio format, the file sizes are very large. Also, music often comes as MP3s. In order to play MP3s we need to install some new software, mpg321.

mpg321 is free software that you can get using `apt-get` to play MP3s. The project page is here: http://mpg321.sourceforge.net

```sh
sudo apt-get install mpg321
```
Once the software is installed, you can now play MP3 files. I have loaded Frequency's MP3 version in the `FrequencyMP3` directory in the `audio` directory.

```sh
pi@cdrrpi0 ~/audio/FrequencyMP3 $ mpg321 bartlebeats\ -\ Frequency\ -\ 01\ Idea3.mp3 -K
```

The song should start playing. The cool thing about mpg321 is that with the `-K` in the command you enable basic keys. This allows you to control the music:

```sh
Basic keys:                                            
* or /   Increase or decrease volume.                  
m        Mute/unmute                                   
n        Skip song.
```
