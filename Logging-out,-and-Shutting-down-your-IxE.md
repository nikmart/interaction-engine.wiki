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
novice@ixe05 ~ $ nohup node helloYou/server.js /dev/ttyACM0
novice@ixe05 ~ $ exit
logout
Connection to ixe05 closed.
nik@Nikolass-MacBook-Pro:~$

```

## Shutting Down your IxE

It is important that you shut down your IxE properly to avoid damaging the filesystem. To shutdown, use the `halt` command.

```shell
novice@ixe05 ~ $ sudo halt
```