LAB 9-1: Packet Tracer - Static Routing Class Lab
Objective: Observe and reflect the implications of internetworking when connecting multiple routers
Goals: 
●	Understand the limitations of routers to identify networks that are not directly connected
●	Configure simple static routes to allow packets to cross multiple routers to a remote network
Lab:
Review the following network Map - and open the associated [Packet Tracer File](https://champlain.instructure.com/courses/1126127/files/90732196/download?wrap=1)
1.	Select PC0 and answer the following: Answer
○	What is the PC's IP address and Default Gateway?
i.	IP Address: 192.168.30.3
ii.	Default Gateway: 192.168.30.1 
○	Can you ping the Default Gateway? Yes
○	Can you ping PC1? Yes
○	Can you ping any other PC's (2-5)? No, none of the other PC’s (2-5) were pingable.
2.	Why do you think the pings to other networks fail? Answer
Because there were no known routes to get packets from PC0 on Network 3 to any of the other devices on Network 2 or Network 1
Create Static Routes: "Routes" tell routers how to reach other networks.  They don't need to include a lot of information - just the network address, subnet mask, and which of it's interfaces to send out of.
1.	On R1, go into "config" mode
○	Reminder: Go to CLI, type "enable" and then "config terminal"
○	Then enter:
○	R1(config)#ip route 192.168.30.0 255.255.255.0 10.10.20.2

 R1(config)#ip route 192.168.10.0 255.255.255.0 10.10.10.2

○	This provides routes to Network 3 and Network 1 respectively
2.	On R2, go into "config" mode and enter

○	R2(config)#ip route 192.168.10.0 255.255.255.0 10.10.20.1

 R2(config)#ip route 10.10.10.0 255.255.255.0 10.10.20.1

 R2(config)#ip route 192.168.20.0 255.255.255.0 10.10.20.1

3.	On R3, based on what you have configured for R1 and R2, what do you think the configuration should be for R3?
○	Answer: What are the ip route commands for R3?
i.	R3(config)#ip route 192.168.20.0 255.255.255.0 10.10.10.1
ii.	R3(config)#ip route 192.168.20.0 255.255.255.0 10.10.10.0
iii.	R3(config)#ip route 192.168.30.0 255.255.255.0 10.10.10.1
iv.	R3(config)#ip route 192.168.30.0 255.255.255.0 10.10.10.0
v.	R3(config)#ip route 192.168.30.0 255.255.255.0 10.10.20.0
vi.	R3(config)#ip route 192.168.30.0 255.255.255.0 10.10.20.1
vii.	R3(config)#ip route 192.168.30.0 255.255.255.0 10.10.20.2
4.	Configure R3 with proper routing commands
5.	Ping the different PC's, are they able to communicate? Show screenshot of successful pings

Network 3 (PC1) -> Network 2 (PC4)
 ![Lab 9-1 Image 1](https://user-images.githubusercontent.com/55714414/68530738-3cd56c00-02d9-11ea-893f-4fcf15b6e90e.PNG)

Network 3 (PC1) -> Network 1 (PC3)
 ![Lab 9-1 Image 2](https://user-images.githubusercontent.com/55714414/68530739-3cd56c00-02d9-11ea-87b6-15a986825795.PNG)

Network 2 (PC5) -> Network 3 (PC0)
 ![Lab 9-1 Image 3](https://user-images.githubusercontent.com/55714414/68530740-3cd56c00-02d9-11ea-871a-9ab49bdad20d.PNG)

Network 2 (PC5) -> Network 1 (PC2)
 ![Lab 9-1 Image 4](https://user-images.githubusercontent.com/55714414/68530741-3cd56c00-02d9-11ea-8a6f-1909f4d6ac3c.PNG)

Network 1 (PC2) -> Network 2 (PC4)
 ![Lab 9-1 Image 5](https://user-images.githubusercontent.com/55714414/68530742-3cd56c00-02d9-11ea-9f05-6f097ba4f3d1.PNG)

Network 1 (PC2) -> Network 3 (PC0)
 ![Lab 9-1 Image 6](https://user-images.githubusercontent.com/55714414/68530743-3cd56c00-02d9-11ea-8717-31708ddac25b.PNG)

6.	Go to R1 and type "exit" to leave config mode.  The run the following command
○	show ip route
○	Answer: Explain what the command output is showing
The command output is showing what routes are directly connected, and what ones are static in addition to what the next hop is for that destination network id. In other words, the routing table stored on R1.
7.	Repeat Step 6 for R3 and Answer same question
The command output is showing what routes are directly connected, and what ones are static in addition to what the next hop is for that destination network id. In other words, the routing table stored on R3.
8.	Imagine a larger internet network with 25 different network segments (subnets). What would the challenge be with using "static routes"? Answer
The challenge with using “static routes” in a larger internet network that has 25 subnets, is the tedious work of having to manually determine routes to and from each network which would take up lots of time having 25 subnets. It’s doable, but inefficient.
