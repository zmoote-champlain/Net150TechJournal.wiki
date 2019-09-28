Lab 5-1 - Simple Routing

Take Screenshot of [one of the PCs] successfully pinging another 

			PC0 pinging PC1
 

![51_1](https://user-images.githubusercontent.com/55714414/65818443-3387b880-e1df-11e9-9507-d7f92b967b86.PNG)
Answer Questions: Inspect a Ping Request on both [PCs].  

⦁	What is the Source and Destination MAC address on the first [PC] (Sender)
Source: 0040.0BAC.E74D 
Destination: 0060.3E73.4701
⦁	What is the Source and Destination MAC address on the second [PC] (Receiver)
Source: 0060.3E73.4701
Destination: 0040.0BAC.E74D
⦁	Why are they different?
They are not different. They are exactly as expected. PC0 had a source of itself and a destination of PC1, and when PC0 received PC1’s reply, the source was PC1 and the destination was PC0. Simple as that.

Can Pi 2 and 3 ping Pi 5? No.
Can Pi 5 ping Pi 2 and 3? No.
If not, what do you think might be the problem?
When running the ping in Simulation mode and reading the steps of the OSI Model, 
The packet from the ping gets received by the Router (192.168.10.2) but the following step says “The device does not have a service that accepts this frame. It drops the frame.” and I believe this means that for some reason the router cannot accept the packet. I think it could be because when all three gigabit ethernet ports were filled on Router 1, I added another but it does not look the same as the other gigabit ports, even though it is still labeled as one. One solution I can think of is switching out the router for a different one that has four gigabit ports already, or has the capacity to add a fourth that is the exact same as the other three. Another solution could be temporarily using PC0’s gigabit port and changing the IP address associated with it until it is no longer needed and can be restored to the original IP.