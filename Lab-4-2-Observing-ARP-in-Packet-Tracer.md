⦁	Start Packet Tracer and sign in with your Cisco Academy Credentials
⦁	Use the Devices Section in the lower left to build a simple network diagram using 4 generic computers and a 2950-24 switch
Select the Device Category, locate the device you want, and click-drag into the workspace
Do not connect the computers to the switch yet. (will embed graphic)
 
⦁	Hold the mouse over each computer to see the configuration. Gather information about the devices and answer the following questions
SUBMIT: (1 Point)
What is the MAC address of PC0? 
The MAC address of PC0’s FastEthernet is  
Is there an IP address?
Does PC0’s FastEthernet have an IP address? No.  
Hold the mouse over the switch to see the configuration.
Are there IP addresses assigned?
No.
  
⦁	Click on PC0 - Desktop Tab
Open the Command Prompt 
Type arp  –a to  see the arp table and review to see if there are any entries
⦁	Assign IP addresses to the computers (use 4 addresses on the same network : 10.10.10.X)
Select the computer, then Config tab, then FastEthernet0 ( Fa0)
Configure the IP addresses as follows.  Use a netmask of 255.255.255.0 
PC	IP Address
0	10.10.10.100
1	10.10.10.101
2	10.10.10.102
3	10.10.10.103
Review the ARP table entries of the PC's again
⦁	Examine the address table of the switch.  
Click on the switch and the select CLI.   This is the Command Line Interface.   You need to get to the root CLI prompt which looks like Switch#
⦁	If the prompt looks like:  Switch>,  then type enable to enter admin mode
⦁	If the prompt looks like  Switch (config)#  type exit to get back to the basic mode for admin
Then type show mac-address-table
Review the table format for Mac Address and Port
⦁	Use Ethernet cables to connect  the computers to the switch.
The "Lightening Bolt" in lower left will allow you to add connections between devices
Use the straight black cable (ethernet straight-through) to connect PC0 to Fa0/10 on the switch, PC1 to Fa0/11...
 
⦁	On PC0, open the Desktop and select Command Prompt.
⦁	From the command prompt on PC0, ping PC3 using it’s IP address.
⦁	SUBMIT (2 Points) Screenshot showing successful ping between PC0 and PC3
 
⦁	Verify that all of the PC's can ping one another.  If not, troubleshoot and fix!
⦁	Now, inspect the configuration of the Switch using the steps outlined above in step 6 for the CLI and show mac-address-table.
SUBMIT (2 Points): Complete the following table 
MAC Address	Port
 000c.859d.a3e8	10
0060.5c74.609e	11
00d0.ba96.7d49	12
0001.64ca.8526	13
⦁	SUBMIT: Screenshot of Packet Tracer showing all 4 PC's connected to switch (2 Points)
 
Make Sure to Save Your Packet Tracer File:We will be using again next week!
Submission Summary:
Step 3: Answer Questions - 2 Points
Step 11: Screenshot of Successful Ping - 2 Points
Step 12: Mac Address Table - 2 Points
Step 13: Screenshot of all 4 PC's
8 Points Total

![42_1](https://user-images.githubusercontent.com/55714414/65818433-3387b880-e1df-11e9-9a48-ea2da0ecb1dc.PNG)
![42_2](https://user-images.githubusercontent.com/55714414/65818434-3387b880-e1df-11e9-9cb9-7c5694c3e759.PNG)
![42_3](https://user-images.githubusercontent.com/55714414/65818435-3387b880-e1df-11e9-93f4-6ff5db05dc96.PNG)
![42_4](https://user-images.githubusercontent.com/55714414/65818436-3387b880-e1df-11e9-8886-52b4e54063a8.PNG)
![42_5](https://user-images.githubusercontent.com/55714414/65818437-3387b880-e1df-11e9-9748-8591a0647424.PNG)