## Logging Out of your IxE
When you want to disconnect your local computer's terminal window from your Interaction Engine, we just type the command `exit`.
```shell

novice@ixe05 ~ $ exit
logout
Connection to ixe05 closed.
nik@Nikolass-MacBook-Pro:~$

```

## Logging Out of your IxE (BUT KEEPING THE IXE SERVER RUNNING!)
When you want to disconnect your local computer's terminal window from your Interaction Engine, but want to keep the IxE server running, we need to run the server.js file using `nohup` before exiting.
```shell
novice@ixe05 ~ $ nohup node helloYou/server.js /dev/ttyACM0 &
[1] 9282
novice@ixe05 ~ $ nohup: ignoring input and appending output to ‘/home/pi/nohup.out’
novice@ixe05 ~ $ exit
logout
Connection to ixe05 closed.
nik@Nikolass-MacBook-Pro:~$

```

## Shutting Down your IxE

When you want to shut down your IxE, ot is important that you shut down your IxE properly to avoid damaging the filesystem on the microSD card. To shutdown, use the `halt` command.

```shell
novice@ixe05 ~ $ sudo halt
Connection to ixe05.local closed by remote host.
Connection to ixe05.local closed.
nik@Nikolass-MacBook-Pro:~$
```