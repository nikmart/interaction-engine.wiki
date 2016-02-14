On the Arudino/temperatures sensing side, we can just use the potSense sample code, and Nik's IxE_TempSensor.

Here are some plausible ways we can set up a link so that we can send an SMS from our IxE:

1. [Gammu](http://www.mattiasnorell.com/send-sms-from-a-raspberry-pi/): this uses a Huawei USB modem with a pre-paid 3G card to act as the interchange between the internet and the mobile phone network.

2. [Twilio](http://readwrite.com/2014/04/23/raspberry-pi-connected-home-fish-text-message-twilio): This example uses Twilio as the interchange between the internet and the mobile phone network. Twilio costs money but is free on a trial basis... but doesn't work for SMS in the Netherlands.

3. [Google Voice](Google Voice):

4. Email to SMS number: If you know the carrier for the number you're sms-ing, you can email to the SMS number's address.