# `# IP ADDRESSES`

[TCP/IP - First Draft](https://www.youtube.com/watch?v=N-toK9q1oFg)

[TCP/IP - Second Draft](https://www.youtube.com/watch?v=u7SW-9MZ1JQ)

### WHEN THE WORLD SET THE INITIAL STANDARDS FOR THE INTERNET THEY WERE IN A WORLD WHERE THEY WERE TRYING TO SOLVE THE PROBLEM FOR A TOTAL OF 30,000 COMPUTERS. NEEDLESS TO SAY, THE DESIGN WAS SHORT SIDED.

## In this session we discuss
* ## 	IP addressing and how it is used.
* ## 		Routing
* ## 		Geolocation
* ## 		Special Use Addressing
* ## 			10.0.0.1, 127.0.0.1, 192.168.x.x 
* ## 		IP Masking and subnetting
* ## 	IPv4, IPv6, MAC Addressing
* ## 	Ports, NAT, Firewalls


## In 1981 the Internet Engineering Task Force (IETF) established IP standards
IP addressing had evolved to four octets:   0.0.0.0
	In binary 1-256
 Class A – Large Networks 
	Allocated all four octets. (~16,777,216 addresses)
   	0-127 in the first octant
Class B – Mid Size 
	Lower three octets 128-191
		16,384 networks each with 65,536 addresses
Class C – Small 192-253
		2,097,152 networks each with 256 addresses  

##See anything Wrong?
At 16 million addresses how many Class A’s does the US need?
Could a phone company survive on a Class B?

Dreamed up when there were 30,000 computers world-wide.

## 1996 – Special Purpose Networks (RFC 1918)
10.0.0.1,127.0.0.1
192.168.0.0 Just for us!
MUST NOT LEAVE THE LOCAL NETWORK
All routers - KILL THEM
IP masking
Allocate an external number 10.x.x.x

## 1998 – Introduces IPv6 (RFC 2460)
MAC ADDRESS 
Unique number burned into each device.
fe80:a9e6:3400:41ff:b03a:4e6d:5307:2c4c
IP (IPv4) may be allocated differently depending on where you sign in but IPv6 (MAC Address) remains fixed.
CLASS A – Reallocated to geo-positioning. (RFC # )
//whatsmyipaddress.com 
Get example from email header record.


## PORTS & FIREWALLS  :xxxx
Local admins needed more options locally.
Communication channel by Service/Protocol
Hide access points from hackers? 
NAT






## Support Links
* [A target Approach: Good use of graphics ](https://www.youtube.com/watch?v=PLVCscCY4xI) 
* [Algorithms - Choose your own adventure.](https://www.youtube.com/watch?v=-ZS_zFg4w5k) 
* [PBS Crash Course Cryptography](https://www.youtube.com/watch?v=jhXCTbFnK8o&list=PLGKvs0SEMUq7XhdFAMFowpx9evyKnU-dm&index=16&t=30s)
* [PBS Crash Course Enigma and Robert Turing](https://www.youtube.com/watch?v=7TycxwFmdB0)
* [History Guy – Hacking an Early History](https://www.youtube.com/watch?v=B9cnHGT0Aao&list=WL&index=3)