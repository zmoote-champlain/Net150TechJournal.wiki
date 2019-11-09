Packet Tracer Class Lab - Understanding RIP
This Packet Tracer lab has been provided to help you gain a better understanding of how to configure and troubleshoot RIP version 2 in this lab we will configure a basic lab topology, enable RIPv2 on the routers and configure them to advertise their networks.
Learning Objectives:
●	Review basic router and switch configuration.
●	Enable RIPv2 on a router.
●	Advertise networks using RIPv2.
●	Observe and inspect RIPv2 Packets
 
The Routing Information Protocol (RIP) is one of the oldest distance-vector routing protocols, which uses the hop count as a routing metric. RIP avoids routing loops by employing a limit on the number of hops permitted in a path from the source to a destination. The maximum number of hops permitted for RIP is 15. A hop count of 16 is considered an infinite distance, in other words the route is considered unreachable. Despite this limitation, RIP works great for basic route communications between devices.
Here are some important RIP facts:
●	Cisco routers don't enable RIPv2 by default. To use RIPv2, you must use the ver 2 command in RIP Router Configuration Mode.
●	RIP uses hop count as it’s metric.
How RIP works
With RIP, a router sends its full routing table to all other connected routers every 30 seconds. Triggered updates can also occur if a router goes down before the 30-second timer has expired.
RIP performs "routing by rumor" and is more prone to loops than other routing protocols. That's because a RIP router sends its entire routing table to every other router. All other routers do the same, and because there's no real neighbor relationship or calculation of routes, the routers have little firsthand knowledge of available networks.
LAB:
Using the same starter [Packet Tracer File](https://champlain.instructure.com/courses/1126127/files/90732196/download?wrap=1) from the "Static Route" lab, we will now configure the network using RIP.  This means that the routers will learn about neighboring routers and network through RIP Broadcasts
1.	Configuring RIP involves 
○	Enabling it on the router
○	and, declaring which of the directly connected networks should be advertised
2.	Here is the configuration for R2 in our example:
○	From "config" mode type:
■	router rip
○	This will now put you in "router config mode"
○	Then specify the version with
■	version 2
○	And then specify the networks directly connected to Router 2
■	network 192.168.30.0
■	network 10.10.20.0
○	Thats it!
3.	Repeat Step 2 for R1 and R3
○	Make sure to update the network statements to specify the correct networks for those routers!
4.	If it is working, all PC's should now be able to ping one another
5.	Go to R2, exit "config" mode, and type "show ip route".  You should see all of the the networks in the table. Post Screenshot
 ![Lab 10-1 Image 1](https://user-images.githubusercontent.com/55714414/68530991-9343aa00-02db-11ea-98ce-d5940bed7b59.PNG)
6.	Repeat Step 4 for R1 and R3.   Post Screenshots
 ![Lab 10-1 Image 2](https://user-images.githubusercontent.com/55714414/68530992-9343aa00-02db-11ea-8f57-7a8a33ea134a.PNG)
 ![Lab 10-1 Image 3](https://user-images.githubusercontent.com/55714414/68530993-9343aa00-02db-11ea-9dbb-af31af8e205c.PNG)
Inspect RIP Activity
1.	In Packet Tracer - switch to "Simulation Mode" (Stopwatch icon in Lower Left)
2.	Under Event List Filters - Visible Event - Click Show All/None
3.	Then click Edit Filters - and Select RIP
4.	Click the "Capture/Forward" button in the lower center of the screen repeatedly. You should see RIP packets traversing the network.
5.	In the upper right Event List - find a packet for RIPv2 from R1 to R2
6.	Click the colored "info" box to display the packet details.
7.	Click the Inbound PDU Details tab
8.	Scroll down to RIP v2 section
○	Post Screenshot
 ![Lab 10-1 Image 4](https://user-images.githubusercontent.com/55714414/68530995-9343aa00-02db-11ea-8a8b-323c419113b7.PNG)
○	Answer: Describe what is included in the packet details for the RIP v2 protocol section
There is no RIP v2 protocol section, only RIP v1. It seems to have an error displaying the information correctly, as it is all zeroes.
9.	Repeat 5-8 for a RIP packet from R3 to R1
○	Post and Answer
![Lab 10-1 Image 5](https://user-images.githubusercontent.com/55714414/68530996-93dc4080-02db-11ea-9ad9-0c297d3f4f53.PNG)
Same as above, there is no RIP v2 protocol section, only RIP v1. It seems to have an error displaying the information correctly, as it is all zeroes.

 
SUBMISSION Summary:
●	Screenshots from R1, R2, and R3 (2 points each)
●	Screenshot from R1 to R2 RIP packet info (1 point)
●	Screenshot from R3 to R1 RIP packet info (1 point)
●	Description of R1 to R2 RIP Packet Details (1 point)
●	Description of R3 to R1 RIP Packet Details (1 point)
Tech Journal Updates:
●	Add an entry for configuring RIPv2 on Cisco
●	Include any troubleshooting steps you had to take

