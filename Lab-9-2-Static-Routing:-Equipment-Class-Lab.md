Lab 9-2 Static Routing: Equipment Class Lab
Objective: Configure two routers and multiple subnets using static routes
Goals:
Observe the need for routing tables when interconnecting multiple networks across multiple routers
Understand the components that  must be included in a routing table entry
Use static route entries to configure routing tables when connecting two or more routers
Lab:
The class is charged with setting up a network for a small business with 2 sites - West and East.  The organization has been assigned 154.103.16.0/21 as it's network address.  It needs to be subdivided into the following networks:
SalesWest (300 users)
FinanceWest (300 users)
SalesEast (200 users)
EAST-WEST link for the routers 
MGMT subnet on private network (192.168.1.0/24) that is local to each site
 
As a group: determine a subnetting scheme that will work for the organization and complete the following table:

Name
Network Address
Subnet Mask
Lowest Useable IP
Highest Useable IP
IP for Default Router
SalesWest
154.103.0.0
255.255.248.0
154.103.0.1
154.103.7.254
154.103.0.1
FinanceWest
154.103.8.0
255.255.248.0
154.103.8.1
154.103.15.254
154.103.8.1
SalesEast
154.103.16.0
255.255.248.0
154.103.16.1
154.103.23.254
154.103.16.1
EAST-WEST
154.103.24.0
255.255.248.0
154.103.24.1
154.103.31.254
154.103.24.1
MGMT
192.168.1.0
255.255.255.0
192.168.1.1
192.168.1.254
192.168.1.1

Answer: Include copy of table in your submission
 
Once the table is complete, using Raspberry Pi's and EdgeRouterX's - we will build the following network (each student responsible for 1 Pi and work in teams to configure router).

![Lab 9-2 Image 1](https://user-images.githubusercontent.com/55714414/68530821-1106b600-02da-11ea-8b5c-15d6b6003cb1.PNG)

Pi 1 and Pi 4: Disconnect Monitor, Keyboard, and Mouse from a class workstation and plug them in to Pi 1 and Pi 4
Pi 2, Pi 3, and Pi 5: Connect to these Pi's using the wireless IP address and Remote Desktop.  
IP's will need to be agreed upon and assigned to the Pi and Router interfaces
Once configured, devices in the same site (East or West) should be able to ping one another
Devices in different sites will not be able to ping one another
Answer: Explain in your own words what is happening when Pi3 tries to ping Pi5. This can be a simple list (e.g. #1 Pi3 checks the IP of Pi5 to see if it is on the same network using subnet masks...)
Because each device is on its own network, and there are no static routes currently, PC 3 cannot successfully ping PC 5.
Configure Routing
For full connectivity, East router needs to learn about the networks in West - and West needs to learn about the networks in East
Working with other classmates, research/figure out how to configure static routes on the routers. Check with instructor to make sure that method is correct.
Configure static routes to get connectivity between East and West
Goal is for Pi2 and 3 to be able to ping Pi5
Answer: What commands were entered on the routers to enable connectivity
Could not enable connectivity successfully. For some reason, the routers and PCs have no connectivity at all. I’ve saved the configurations and tried rebooting all PCs and routers, assigned static routes, tried pinging even just the default gateway from PC 1: MGMT (So, 192.168.1.2 pinging 192.168.1.1) and even that failed.

I am honestly not sure what the problem is. Sending the [packet tracer file](https://github.com/zmoote-champlain/TechJournal/files/3827419/Lab.9-2.pkt.zip) along with [this document](https://github.com/zmoote-champlain/TechJournal/files/3827416/Moote_Lab9-2.docx).
Submission:
Copy of your groups Subnet Table: 4 Points
Answer to two questions: 2 Points Each
Tech Journal:
Include entry for "Static Routing" on Edge Routers
Include any issues/troubleshooting steps