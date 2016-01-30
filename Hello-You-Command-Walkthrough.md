# Hello You Walkthrough

Welcome to the "Hello, You!" Interaction Engine Project Walkthrough. In this walkthrough you will learn how to prototype a simple connected device. Specifically, we will have physical button control a webpage and a digital web button control an LED light.

[[images/IxE_Explanation.gif]]

The animation above shows all of the messages that get sent and the actions that happen to get your the physical and digital talking to each other.

This walkthrough will give you a set of the terminal commands to get you through the "Hello You" example.

_(Note: This Walkthrough assumes that you have a laptop and an Interaction Engine, and that they [are already on the same wifi network.](Getting-an-IxE-based-Pi-on-your-Wi-Fi)
)_

2. [Log on to your IxE](Log-on-to-your-Interaction-Engine)

3. [Unix and IxE files](Review-UNIX-(and-preview-the-IxE-filesystem))

3. [Run the Hello You example](Run-the-%22Hello-You%22-example)

4. [Understanding Hello You](Understanding-Hello-You)

## Shutting Down your IxE

It is important that you shut down your IxE properly to avoid damaging the filesystem. To shutdown, use the `halt` command.

```shell
sudo halt
```