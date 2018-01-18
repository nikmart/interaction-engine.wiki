With the [IxE started up](Start-your-IxE) and [connected to the Workshop WiFi](Getting-an-IxE-based-Pi-on-Workshop-Wi-Fi) (alternately: here's how you [get the IxE on your own Wifi] (Getting-an-IxE-based-Pi-on-your-Wi-Fi)), we will ssh into the system so that we can control the computer via [your local terminal](Terminal).

### 1. Verify IxE is online
TL,DR
1. `ping` + `ixe[00].local` (change the last digits, and remove the brackets to match yours)
2. Is it running? If yes, cool. `control + C` and move on to step 2.

LONGER VERSION

First, `ping` the system to make sure it is online. (If not, [troubleshoot](Getting-an-IxE-based-Pi-on-your-Wi-Fi#troubleshooting) to get it online). Remember your IxE will be named something like `ixe##` where the number corresponds to the number on the SD card (ex: ixe01, ixe04, ixe11). You can use `control + C` to exit the ping (this looks like `^C` in the terminal).

```shell
nik@DN51sk9s:~$ ping ixe05.local
PING ixe05.local (192.168.2.2): 56 data bytes
64 bytes from 192.168.2.2: icmp_seq=0 ttl=64 time=0.467 ms
64 bytes from 192.168.2.2: icmp_seq=1 ttl=64 time=0.471 ms
64 bytes from 192.168.2.2: icmp_seq=2 ttl=64 time=0.550 ms
64 bytes from 192.168.2.2: icmp_seq=3 ttl=64 time=0.670 ms
64 bytes from 192.168.2.2: icmp_seq=4 ttl=64 time=0.720 ms
^C
--- ixe05.local ping statistics ---
5 packets transmitted, 5 packets received, 0.0% packet loss
round-trip min/avg/max/stddev = 0.467/0.576/0.720/0.103 ms
```

### 2.  SSH into the IxE.
Log in to your Pi using the command `ssh pi@ixe[00].local`

[comment]: <> (
**Username: `novice`**
**Password: `ixe`**
)

```shell
nik@Nikolass-MacBook-Pro:~$ ssh novice@ixe05.local
novice@ixe05.local's password:

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.

Interaction Engine for RPi v0.0.1

Hello, you!

Welcome to the Interaction Engine, a Linux system to help you
prototype interactive and connected hardware.

See the built in examples to start your project today!
Last login: Thu Jan 21 06:35:13 2016 from fe80::e4d:e9ff:fe98:f384%eth0
novice@ixe05 ~ $
```

Once you are signed in, your terminal will now be the terminal for the IxE. You can tell this by looking at the user and hostname at the beginning of each line, which should now look like:

```shell
novice@ixe05 ~ $
```