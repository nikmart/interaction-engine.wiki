### Getting node for free with Adafruit Occidentalis

You get `node` for free if you use Adafruit's Occidentalis. Either bootstrap your IxE using the PiFinder app on your computer, or `apt-get occidentalis` to set up your system with many dev tools, including `node`.

https://learn.adafruit.com/apt-adafruit-com/installing-packages

### Installing and setting up node.js if you want version 4.2.1

*This is a guide for setting up node.js on Raspian Jessie*

My system config at the time of creating this guide:

```shell
uname -a
Linux cdrrpi0 4.1.7-v7+ #817 SMP PREEMPT Sat Sep 19 15:32:00 BST 2015 armv7l GNU/Linux
```
1. First install node.js using the command line

  ```shell
  curl --silent --location https://deb.nodesource.com/setup_4.x | sudo bash -
  sudo apt-get install nodejs
  ```
  This should install the latest version of node.js (v4.2.1) at this time.

  It is also a good idea to check that you have some other build-tools installed

  ```shell
  apt-get install build-essential
  ```

2. Check that the install worked using `nodejs -v`. It should return the version number `v4.2.1`

3. Now, run a simple test script just to make sure things are working. Create a sample test file called `test.js` and write the following code:

  ```js
  var sys = require("util");
  console.log("Hello World");
  ```
  This sample script should print out "Hello World" in the terminal when you run it with the command `nodejs test.js`

  ```shell
  $ nodejs test.js
  Hello World
  ```
4. With node.js installed and running, we should also check that `npm` is installed. `npm` is the Node Package Manager that allows us to install packages like serial communication and web front ends that we will use later on. To check that `npm` is installed, run `npm -v` (it should have been installed when you installed node.js)

  ```shell
  npm -v
  2.14.7
  ```

Sources:

1 - https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions