Sometimes you may not have access to a wireless network to work on you Interaction Engine. In these cases you can connect directly to the RPi via the ethernet port. Here is how you can do this

## Instructions for Mac
1. Plug an ethernet cable from your Mac to the Raspberry Pi (note you may need to use a Thunderbolt to Ethernet or USB to Ethernet adapter if you Mac does not have a built in Ethernet port).

2. Check that you are getting a self assigned IP in System Preferences -> Network. It should have an orange color.

3. Try pinging your IxE with the `.local` extension:
`ping ixe05.local`

4. If the ping work, you can `ssh` in just like normal.

