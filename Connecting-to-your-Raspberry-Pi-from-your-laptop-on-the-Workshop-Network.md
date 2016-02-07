Connect your laptop to the workshop network

The network details are:

```
SSID: ChairBot_5G
Password: chairbot@CDR
```

Connect to your rPi using Putty [http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html] 
(if using Windows) or ssh (if using MacOSX). Use the number that was on the microSD card, e.g.:

```
ssh pi@ixe15.local
```

You might be asked whether the SSH key is correct. Say yes.

The password is `raspberry`

** Note that you will see nothing when you type the password - not even asterisks!! **

You should see something like this:
```
        The programs included with the Debian GNU/Linux system are free software;
        the exact distribution terms for each program are described in the
        individual files in /usr/share/doc/*/copyright.Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
        permitted by applicable law.
        Last login: Sat Jan 23 23:31:44 2016
        pi@ixe15 ~ $
```