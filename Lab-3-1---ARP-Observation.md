NET-150-01 Lab 3-1 - ARP Observation
Zachary Moote

	
	I. Capture and Analyze an ARP Request

⦁	Open a Command Prompt as Administrator on your windows 10 VM
⦁	From start button - type cmd- and then right-click "command prompt" and select Run As Administrator
⦁	or Windows Key-x then "a"
 
⦁	Run "ipconfig /all" and make a note of your default gateway
 
⦁	Run the command (This will delete any saved ARP results):
⦁	netsh interface ip delete arpcache
⦁	Open wireshark and start a capture
⦁	Back in the Command Prompt- ping the default gateway
⦁	Stop Capture
⦁	Analyze Capture for ARP packets:
⦁	Answer: Find the ARP broadcast that your computer used to find the gateway's MAC address. What is the source MAC address? What is the destination MAC address? (Hint: Data Link Layer Header)
Source MAC address:
 
Destination MAC address:
 
⦁	Answer: Find the ARP reply from the gateways back to your computer. What is the source MAC address? What is the destination MAC address? (Hint: Data Link Layer Header)
Source MAC:  
Destination MAC:  
⦁	Answer: What is the message sent in the ARP Request?  What is the message sent in the ARP Reply?
Message in request:  
Message in reply:  
⦁	Repeat the capture and ping for your neighbors workstation IP
⦁	Answer: What do you see in the ARP request and reply
ARP request:  
ARP reply:  
⦁	Repeat the capture and ping- but this time ping Google's Public DNS server - 8.8.8.8
⦁	Remember to run "netsh interface ip delete arpcache" again before the pings to clear the arp cache
⦁	Answer: What do you see in the ARP request and reply? Can you explain what happened?

 
	Unfortunately, my attempt of getting Google’s DNS MAC address resulted in failure. However I do not think the failure is because I did not capture quick enough, I believe it is because when using ARP to retrieve MAC addresses, it is limited to only computers on your LAN and the broadcast will not go beyond your gateway.

Thus, Google’s Public DNS server (8.8.8.8) MAC address, at least from my POV because I am not on the same LAN as the DNS, is unknown. Had I been connected to the same LAN, I could have gotten the MAC address.
