## Creating the IxE Project Creator

In order to create projects, I have made a nice shell script to automatically create a new project folder, add the base project built on the Hello You example, and install node dependencies.

### Source Code

Here is the source code, so I can explain what is going on. You can get the source here: [add git link]

```bash
#!/bin/bash

# This is a script to help setup interaction engine projects
# This code will create a new project directory in the current working directory
# and will populate it with base project files for setting up a node server,
# client side javascript, client side html, and Arduino sketch.
# You can also specify different node packages and bower packages to be
# included in the project and managed by npm and bower.

echo "Hello, "$USER". This script will help you setup a new interaction engine pro$
echo

echo -n "Enter the name of your project (no spaces, please) and press [ENTER]: "
read name
echo

# get the present working directory
cwd=$(pwd)
echo "This project will be created in $cwd/$name"
# Create the new project directory
mkdir $name

# Copy the boiler plate code into the directory
cp -r $cwd/ixe-project-base/. $name
wait
echo "Installing project dependencies. This may take a few minutes..."

cd $name
# Install the base dependencies listed in the package.json file
npm install
wait
echo

echo "This project comes with the following npm packages listed as dependencies:"
echo
echo "express"
echo "socket.io"
echo "serialport"
echo
echo "To install other packages and save the dependencies to the package.json file"
echo "run the command: npm install package --save"
echo
echo "Your project should be setup in the $cwd/$name directory."
echo
echo "Navigte to the folder using cd $cwd/name"
echo "Run the project using 'node server.js /dev/ttyACM0'"
echo
echo "Have fun building your new interactive prototype!"
```
