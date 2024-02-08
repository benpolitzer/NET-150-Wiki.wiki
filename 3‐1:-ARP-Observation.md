In this lab, we were tasked with understanding how ARP is used between hosts on a LAN. We visualized this by pinging the default gateway of our VM, a partner's, IP address, and Google's IP.

***
arp -d clears the ARP cache (ip -s -s neigh flush all is an alternative command)

***
I had issues finding which ARP broadcast was the request and reply due to there being dozens of entries from the multiple pings originating from my VM.

***
To clear the ARP cache within Linux, you can use the commands we used during the lab within the Root Terminal(ip -s -s neigh flush all).