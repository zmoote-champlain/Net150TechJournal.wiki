Lab 6-2 Simple Subnetting in Packet Tracer
Objective: Given a starting network, properly develop a simple subnet scheme for the scenario and implement correctly on routers and connected devices
Goals:
Identify how many subnets are required based on a network map
Identify the proper subnet mask to use for the scenario
Identify the network address, broadcast and useable host range for each subnet
Assign proper addresses to devices based on their subnet location
Observe connectivity (pings) when 3 routers are connected
You have been given the 192.168.10.0/24 network address to subnet, with the following topology.
![Lab 6-2 Image 1](https://user-images.githubusercontent.com/55714414/68530161-edd90800-02d3-11ea-90d6-ed9ce33ecd04.PNG)
Part 1 Questions (2 Points):
Use the VLSM Subnet Table as needed
a. How many subnets do you need?
	Four subnets
b. How many bits should you borrow to create the required number of subnets?
	Two bits
c. How many usable host addresses per subnet are in this addressing scheme?
	254 usable host addresses per subnet
d. What is the new subnet mask in dotted decimal format?
 	255.255.255.0
Part 2 Subnet Table: (4 Points)
Complete the following Table-
Subnet Number
Network Address
First Usable Host
Last Usable Host
Broadcast
1
192.168.10.0
192.168.10.1
192.168.10.254
192.168.10.255
2
192.168.11.0
192.168.11.1
192.168.11.254
192.168.11.255
3
192.168.12.0
192.168.12.1
192.168.12.254
192.168.12.255
4
192.168.13.0
192.168.13.1
192.168.13.254
192.168.13.255
 
 
Part 3: Configure Packet Tracer File (4 Points)
Goal:  Complete the configuration of the Packet Tracer file using the proper subnet scheme so that the systems can ping each other
Packet Tracer File: [Lab-6-2_Subnet_NET150 (1).pkt](https://champlain.instructure.com/courses/1126127/files/90732197/download?wrap=1)
To Do:
Assign an IP address from the proper subnet to each router interface.
Assign an IP address from the proper subnet to each PC
Make sure to include proper default gateway and subnet mask
Remember, IP addresses are unique and can only be assigned to one router or PC interface on a network.
Use your Tech Journal for instructions on configuring interfaces and assigning IP's
Update your Tech Journal with any new information
Test Connectivity:
PC0 should be able to ping its gateway 
Submit: Screenshot showing PC0 successfully pinging its gateway (router 1 address on same network)
![lab 6-2 image 2](https://user-images.githubusercontent.com/55714414/68530162-edd90800-02d3-11ea-9369-6b04cc554df8.PNG)
PC2 should be able to ping its gateway
Submit: Screenshot showing PC2 successfully pinging its gateway (router 3 address on same network)
![lab 6-2 image 3](https://user-images.githubusercontent.com/55714414/68530163-edd90800-02d3-11ea-9e7d-eeadbf200faf.PNG)
Can PC0 ping PC2? No
If not, what do you think the issue is? I believe the issue is that the devices are on different subnets, and because of this, they cannot communicate.
Can PC0 or PC2 ping Router 2? No
Submit: Screenshot of ICMP (ping) in Simulation made showing what happens when PC0 pings PC2
![lab 6-2 image 4](https://user-images.githubusercontent.com/55714414/68530164-edd90800-02d3-11ea-87cb-8d1381f6d24d.PNG)


