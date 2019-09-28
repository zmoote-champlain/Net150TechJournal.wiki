Setting up a Windows 10 VM
The installed processor found in the Windows 10 VM is the same as the Host machine.
RAM allocated to the Windows 10 VM is 4.00 GB

The Windows 10 VM is running Windows 10 Enterprise LTSC Version 1809

Network Discovery Lab Part 1
Note: My VMware Workstation had already automatically selected the ‘Bridged’ mode for me.
Below are the steps to take if it had been previously set to ‘NAT’ and not automatically done for you.

Changing the VM adapter from NAT to Bridged Mode:

Changing the mode of the VM’s network adapter is as simple as navigating to:
VM -> Settings within the top bar of VMware Workstation
Selecting “Network Adapter”
Under ‘Network Connection’, choosing ‘Bridged: Connected directly to the physical network’ by left-clicking on the radio button of said option
Click Save

How to turn Windows 10 Firewall Off

⦁	With the Virtual Machine window selected, press the Windows key on the keyboard

      2. Left-click on ‘Firewall & network protection’

      3. Left-click on Private network, and under ‘Windows Defender Firewall’, left-click on the button next to ‘On’ in order to set it to ‘Off’. Click ‘Yes’ if prompted.

      4. Left-click on the back button in the top left-hand corner of the Security window

 5. Left-click on Public network, and under ‘Windows Defender Firewall’, left-click on the button next to ‘On’ in order to set it to ‘Off’. Click ‘Yes’ if prompted.

6. Close the Windows Security window.

Testing basic CMD commands

⦁	While in the Windows 10 VM, press the Windows key and search for ‘cmd’. Hit enter.
⦁	While in the cmd (also known as ‘Command Prompt’) type the command ‘ipconfig’ (no quotes)
⦁	Under ‘Windows IP Configuration’, find your Ethernet adapter (ex: Ethernet0)

	Information gathered from ipconfig command:
IPv4 Address: 192.168.3.141
Subnet Mask: 255.255.255.0
Default Gateway: 192.168.3.250

4. Type the following command: ‘ipconfig /all’ (no quotes) into the cmd. Hit enter.

Information gathered from ipconfig /all command:

Physical Address: 00-0C-29-E0-15-07
DNS Servers: 192.168.4.2

Testing connectivity with ping

Using ping is useful to try to send and receive packets to a certain destination

Pinging Default Gateway:

 ![Image of 'Pinging Default Gateway'](https://drive.google.com/file/d/1UquAutVu3DxVUaEsCmLBCdqGoznAlT1T/view?usp=sharing)


Pinging www.google.com

 ![Image of 'Pinging www.google.com'](https://drive.google.com/file/d/1RNobOyWNEVlpOeWcxOURvKz7aXhmVeZ4/view?usp=sharing)


Pinging neighbor (192.168.158.128):

When pinging a neighbor, the replies were shown as 10.0.0.5 instead of 172.217.10.100. 
To me, this implies it is on a local network instead of an outside network, which is correct.


Network Discovery Lab Part 2
Running ‘tracert www.google.com’ gives a message about a maximum possible of 30 hops

There were a total of 10 hops between my workstation in the classroom, and Google.

Tracert Results showing names of Routers:

 ![Image of 'Tracert Results showing names of Routers'](https://drive.google.com/file/d/1F90t_0AdR-9trvBv592-gsTmqqHrXRP7/view?usp=sharing)

Running the command ‘nslookup’ does leave me with a marker which implies waiting for input, shown by > followed by the blinking cursor.

Entering ‘yahoo.com’ gives me a variety of Addresses, and lists the name as yahoo.com

There are a total of 12 Addresses

Results of yahoo.com and youtube.com from nslookup
 ![Image of 'Results of yahoo.com and youtube.com from nslookup'](https://drive.google.com/file/d/1xGoMajjhdozRYrrVqr2m5HPFpZMdxvqe/view?usp=sharing)

Results of champlain.edu nslookup

![Image of 'Results of champlain.edu nslookup'](https://drive.google.com/file/d/1HnPvrKZNjibFzn9RbOAPP7S3EontQqyj/view?usp=sharing)

Typing in champlain.edu gives a name of ‘champlain.edu’ and a single address of 184.154.210.190

 


Take-Home Portion
 Home location: Butler Hall
 
Running ‘tracert www.google.com’ gives a message about a maximum possible of 30 hops

There were a total of 9 hops between my personal system at home, and Google.
 
Tracert Results showing names of Routers:

  ![Image of 'Tracert Results showing names of Routers' ](https://drive.google.com/file/d/1llg3_1EUzbPDK1SczFY0uYnq2qsgEPm7/view?usp=sharing)
 
 
 Running the command ‘nslookup’ does leave me with a marker which implies waiting for input, shown by > followed by the blinking cursor.

Entering ‘yahoo.com’ gives me a variety of Addresses, and lists the name as yahoo.com

There are a total of 12 Addresses.

Results of yahoo.com and youtube.com from nslookup

 ![Image of 'Results of yahoo.com and youtube.com from nslookup'](https://drive.google.com/file/d/1BQJcL6H7t0Rjfsy9Xbuiz_ips3b6x1Uu/view?usp=sharing)


Results of champlain.edu nslookup

![Image of 'Results of champlain.edu nslookup'](https://drive.google.com/file/d/1qCbMSRNehfTtz24K5Ad5_ZUgUmwRBfig/view?usp=sharing)

Typing in champlain.edu gives a name of ‘champlain.edu’ and a single associated address of 184.154.210.190

 



Comparing in-class results with take-home results
When comparing the two sets of results, it appears that the nslookup of both youtube.com and yahoo.com are exactly the same.

The differences, however, begin with the tracert of www.google.com. In-class, the tracert had a total of 10 hops. At home, the tracert only had a total of 9 hops.

The addresses of the routers during the tracert appear to be different as well, and I believe this is due to the in-class workstations being connected to a separate local network (cyber.local) instead of the network my home computer is connected to (Champlain).
Additionally, when comparing the nslookup of youtube.com, yahoo.com, and champlain.edu, the resulting addresses associated with the hostnames (eg: youtube.com, yahoo.com, and champlain.edu) are exactly the same between the in-class workstation and my personal home computer.

The differences don’t stop there, though. Although it wasn’t asked for, something I noticed as far as differences go is that the ‘server’ and associated ‘address’ just underneath hostnames (such as yahoo.com) are in fact different for both tests.

I believe this is because ‘server’ and ‘address’ in this case is referring to where the nslookup originated from.

For example, on the in-class workstation when running nslookup of champlain.edu it gave the following information regarding what I assume to be the origin of the request:

Server: AD01.cyber.local
Address: 192.168.4.2

And when running the same command on my personal home computer, it gave the following information regarding again, what I assume to be the origin of the request:

Server: ns.champlain.edu
Address: 212.93.145.253

These differences regarding the assumed ‘origin’ continue with yahoo.com and youtube.com. Because of this, I can assume the same would be said for other hostnames. 