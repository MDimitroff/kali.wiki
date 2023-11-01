Change your MAC with <br />
`macchanger -r eth0` for lan card and <br />
`macchanger -r wlan0` for the wireless card

In order to not forget to do it, add it into the crontab as a command on each reboot <br />
`crontab -u user -e` <br /><br />
Add the following lines <br />
`@reboot macchanger -r eth0` <br />
`@reboot macchanger -r wlan0`
