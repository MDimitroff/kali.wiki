Turn the wireless card into monitor mode <br />
`ifcongif wlan0 down` <br />
`iwconfig wlan0 mode monitor` <br />
`ifconfig wlan0 up` <br /><br />

Check the status <br />
`airmon-ng check wlan0` <br />
As a result of this command, if there are processes shown that can interfere and cause issues, you need to kill them by using their process ID. 