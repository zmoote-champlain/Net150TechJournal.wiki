Objective: Demonstrate understanding of VLAN uses and limitations and simple configuration of routing between VLANs
Goals:
●	Demonstrate  need and impact of  VLANs on networks
●	Recognize the distinction between logical and physical switching
●	Determine the difference between Trunk and Access ports
●	Configure a switch to support multiple VLANs
●	Configure switch access ports
●	Configure switch trunk ports
Lab: Using the starting [Packet Tracer File](https://champlain.instructure.com/courses/1126127/files/90732209/download?wrap=1), you will configure VLANs similar to our example slide:
![Lab 11-1 Image 1](https://user-images.githubusercontent.com/55714414/68531208-f7676d80-02dd-11ea-9f6a-183aa8bd4cce.PNG)
I. Configure Switchports for VLANs
1.	On 1st Floor Switch, Go to Config/VLAN Database and add the VLANs the switch will support:
○	VLAN Number: 10 Name: ENG
○	VLAN Number: 20 Name: MKT
○	VLAN Number: 30 Name: ACT
2.	Then, configure which ports are in which VLAN from Config tab by changing the VLAN number for the Access Port configuration per interface
○	FastEthernet 0/1 can be VLAN 10 (ENG)
○	FastEthernet 0/2 can be VLAN 20 (MKT)
○	FastEthernet 0/3 can be VLAN 30 (ACT)
3.	Then, configure the Trunk port that will be used to connect the switch to the 2nd Floor Switch
○	GigabitEthernet 0/1 change to Trunk and add VLANs 10, 20, and 30 (leaving the other default VLANs checked is fine)
4.	Repeat 1-3 on 2nd Floor and 3rd Floor switches
○	Note: On 2nd Floor switch, you will need to configure both GigabitEthernet 0/1 and Gigabit/Ethernet 0/2 as Trunk ports (step 3) as it connects to two switches
II. Connect Devices
1.	Assign Appropriate IP configurations to the PC's
○	ENG network is 192.168.10.0/24 and the default gateway will be 192.168.10.1
○	MKT network is 192.168.20.0/24 and the default gateway will be 192.168.20.1
○	ACT network is 192.168.30.0/24 and the default gateway will be 192.168.30.1
○	Remember, every PC needs a unique address
2.	Connect PC's to the switch on their floor.
○	Make sure to connect the PC to the Port on the switch that is in their VLAN!
3.	Connect switches to each other using Crossover Cables  and the configured Trunk ports
4.	If everything is connected and addressed correctly
○	All PC's on the same VLAN should be able to ping each other
○	But, PC's on different VLANs (even on the same switch) should not be able to ping
5.	At this point, All PC's on the same VLAN should ping one another - BUT PC's on different VLANs should not be able to ping one another
SUBMIT:
![Lab 11-1 Image 2](https://user-images.githubusercontent.com/55714414/68531209-f7676d80-02dd-11ea-8735-1e5d4c4c00d5.PNG)
●	Answer to question: Why can't PC's on different VLANs ping one another? (2 Points)
PCs on different VLAN’s cannot ping one another because there is no router to route the pings between different VLANs
●	Make sure to Save your Packet Tracer File - you will need it for Lab 11-2!!!
Tech Journal Updates:
●	Entry for creating VLANs on a switch
●	Entry for configuring an interface as an Access port
●	Entry for configuring an interface as a Trunk port