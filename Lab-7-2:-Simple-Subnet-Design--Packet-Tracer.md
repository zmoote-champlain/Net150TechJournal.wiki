Lab 7-2: Simple Subnet Design- Packet Tracer
Objective: Implement the subnet design for the scenario detailed in Lab 7-1 Simple Subnet Design
Goals:
●	Provided a subnet design, configure proper IP addresses and subnet masks on the router
●	Assign proper IP addresses, subnet masks, and default gateways to clients in the subnets
Pre-Lab:
Download Starting Packet Tracer File:[NET-150-Lab-7-2-Starting.pkt](https://champlain.instructure.com/courses/1126127/files/90732190/download?wrap=1)
Which should have the following representation related to the scenario in Lab 7-1:
![Lab 7-2 Image 1](https://user-images.githubusercontent.com/55714414/68530384-b5d2c480-02d5-11ea-8594-b843586e2d86.PNG)
Lab Steps:
1. Open up your table from Lab 7-1 that contains the information for the 4 subnets
2. Connect a copper cable from Engineering Switch to the FastEthernet0 interface on the Router
3. Connect copper cables from the Engineering PC's to the Engineering Switch (any port on the switch is fine - but it is helpful to keep them in order)
4. Assign the proper IP address and Subnet Mask to the FastEthernet 0 interface on the router
●	Remember: The router is acting as the default gateway for all 4 subnets
●	Each interface on the router will need to be assigned the IP address for the router on its respective subnet
●	This is typically the first useable IP address on that subnet
5. Assign IP Address, Subnet Mask, and Default Gateway address to the 2 Engineering PC's
●	Remember: These just need to be 2 useable IP addresses on that network - and cannot conflict with any other devices on that network
6. Verify: Eng PC1 and Eng PC2 should be able to ping one another and the Engineering Subnet Default Gateway
7. Repeat Steps 2-6 for the other 3 subnets
●	Make sure to use the proper subnet address information for the router and PC's for each subnet
8. If configured correctly, all PC's should be able to ping one another
9. Submit 2 SCREENSHOTS: 
●	Eng PC 2 pinging Mktg PC 1
![Lab 7-2 Image 2](https://user-images.githubusercontent.com/55714414/68530417-e4e93600-02d5-11ea-9a73-2a77dc7ac0ad.PNG)
●	Acctg PC 1 pinging Sec PC 2
![Lab 7-2 Image 3](https://user-images.githubusercontent.com/55714414/68530418-e6b2f980-02d5-11ea-84fc-ee6eea88b976.PNG)