Command <br />
`nano /etc/proxychains4.conf`


Uncomment out <br />
`dynamic_chain`

Comment out <br />
`strict_chain`

Add at the end of the file <br />
`# defaults set to "tor"` <br />
`socks4  127.0.0.1       9050` <br />
`socks5  127.0.0.1       9050` <br />

Save and close.

Type 
`service tor start` <br />
Then
`proxychains4 firefox duckduckgo.com` <br />

Try checking your IP and DNS here
https://www.dnsleaktest.com

