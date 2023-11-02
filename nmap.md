https://nmap.org/ <br /><br />
`nmap -vv -oG - 192.168.100.0-255` scan a range in the /24 mask <br /> 
`nmap -vv scanme.nmap.org` <br />
`nmap -vv -p- scanme.nmap.org` scanning all ports  <br /> 
`nmap -A -T4 192.168.100.0-255` <br /><br />

IP info <br />
`curl ipinfo.io/45.33.32.156` <br /><br />

nmap supports many script. Full list can be found in the official website https://nmap.org/nsedoc/scripts/ftp-anon.html