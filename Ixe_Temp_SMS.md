On the Arudino/temperatures sensing side, we can just use the potSense sample code, and Nik's IxE_TempSensor.

Here are some plausible ways we can set up a link so that we can send an SMS from our IxE:

1. [Gammu](http://www.mattiasnorell.com/send-sms-from-a-raspberry-pi/): this uses a Huawei USB modem with a pre-paid 3G card to act as the interchange between the internet and the mobile phone network.

2. [Twilio](http://readwrite.com/2014/04/23/raspberry-pi-connected-home-fish-text-message-twilio): This example uses Twilio as the interchange between the internet and the mobile phone network. Twilio costs money but is free on a trial basis... but doesn't work for SMS in the Netherlands.

3. [Google Voice](Google Voice):

4. Email to SMS number: If you know the carrier for the number you're sms-ing, you can email to the SMS number's address. (Also hard to do in the Netherlands, at least on the Vodafone.nl network Wendy is trying on.)

Oh! in the meantime let's figure out how to get an email with the temperature.
 
Based on [this tutorial](http://www.raspberry-projects.com/pi/software_utilities/email/ssmtp-to-send-emails):

I edited my `/etc/ssmtp/ssmtp.conf` using `sudo nano /etc/ssmtp/ssmtp.conf` to the following
```text
#
# Config file for sSMTP sendmail
#
# The person who gets all mail for userids < 1000
# Make this empty to disable rewriting.
root=postmaster

# The place where the mail goes. The actual machine name is required no 
# MX records are consulted. Commonly mailhosts are named mail.domain.com
mailhub=smtp.gmail.com:587

# Where will the mail seem to come from?
#rewriteDomain=

# The full hostname
hostname=ixe04

# Are users allowed to set their own From: address?
# YES - Allow the user to specify their own From: address
# NO - Use the system generated From: address
#FromLineOverride=YES
AuthUser=fakewendyju@gmail.com
AuthPass=Fzm-Gx6-NKn-7pn
FromLineOverride=YES
UseSTARTTLS=YES
``` 

Then, from the command line, this works:
```shell
echo "Hello Wendy" | mail -s "Hello Fake Wendy" wendyju@gmail.com
```