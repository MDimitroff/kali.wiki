Download VPN configuration file from here
https://www.vpnbook.com/

Unzip the configuration file. Choose the one with "vpnbook-{country}-**tcp443.ovpn**"


Type <br />
`openvpn --config vpnbook-de220-tcp443.ovpn`

Change your default DNS resolver <br />
`nano /etc/resolve.conf`

Comment the default ISP DNS and add the two DNS servers from here https://www.opendns.com/setupguide/#familyshield <br />
`#nameserver 192.168.100.1` <br />
`nameserver 208.67.222.123` <br />
`namserver 208.67.220.123` <br />

Observe your IP and DNS resolution https://www.dnsleaktest.com/r
 
