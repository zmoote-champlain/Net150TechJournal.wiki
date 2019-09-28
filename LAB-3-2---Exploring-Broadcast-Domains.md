I. Analyze Traffic to a Remote Network (different LAN)
⦁	Open a Command Prompt (windows) or Terminal (Linux) 
⦁	Open wireshark and start a capture
⦁	Back in the Command Prompt/Terminal- ping the Google Public DNS server (8.8.8.8)
⦁	Stop Capture
⦁	Analyze the ICMP  Response from Google:
⦁	Answer: What is the source MAC address? What is the destination MAC address? (Hint: Data Link Layer Header)
Source MAC address:  
Destination MAC address:  
⦁	Answer: Does the source MAC address look familiar from prior labs? Do you think it is the Google Server's MAC address?
	The source MAC address does look familiar, and I know for a fact it is not the Google Server’s MAC address because the source MAC exactly matches the MAC of our router or default gateway, obtained from Lab 3-1  
II. Examine both sides of a ping
⦁	Connect to your workstation's Raspberry Pi using it's wi-fi IP address and RDP (Should have steps in your Tech Journal)
⦁	From your workstation, ping the Pi's IP and make sure you get a response
 
⦁	On your workstation, start a wireshark capture, ping your Pi, and stop the capture
⦁	On your workstation, analyze the capture
⦁	Answer: What are the source and destination MACs in the ping reply
Source MAC:  
Destination MAC:  
⦁	On your Pi, find your Pi's MAC address with
⦁	ifconfig -a
⦁	Answer: Does the MAC address match the address from you traffic capture? If not - what do you think happened?
 

The MAC address from my Pi does match the one in my traffic capture.
III:  Capture both sides of the ping request
⦁	Open up Wireshark on your Pi
⦁	Start a Wireshark capture on the Pi and let it run
⦁	Also start a Wireshark capture on your workstation
⦁	From a command prompt on your workstation, ping the Pi's IP address
⦁	Stop the captures on both the Pi and your Workstation
⦁	Find and compare the ICMP traffic on both devices
⦁	Answer: On your workstation, what is the source and destination MACs from the pings?
Workstation POV source and destination MACs (ping request):
 
Workstation POV source and destination MACs (ping reply):
 
⦁	Answer: On your Pi, what is the source and destination MACs from the pings?
Pi POV source and destination MACs (ping request):
 
Pi POV source and destination MACs (ping reply):
 
⦁	Answer: Why do you think they are different?

I do not think they are different, as from each POV the destination and source MACs for both reply and request match exactly as they should.

(meaning, from the POV of the workstation the request has a source of itself and destination of the pi, the reply has the opposite, and from the POV of the pi the request has a source of the workstation and a destination of itself, and the reply is the opposite just as it should be)


