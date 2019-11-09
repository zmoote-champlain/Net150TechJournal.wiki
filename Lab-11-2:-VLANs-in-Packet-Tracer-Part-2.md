Objective: Demonstrate understanding of VLAN uses and limitations and simple configuration of routing between VLANs

Goals:

Configure inter-vlan routing on a multi-layer switch
Lab: Using the completed Packet Trace file from Lab 11-1, you should have VLANs similar to our example slide:
![Lab 11-1 Image 1](https://user-images.githubusercontent.com/55714414/68531208-f7676d80-02dd-11ea-9f6a-183aa8bd4cce.PNG)
III. Set up Inter-Vlan Routing

At the end of Lab 11-1, PC's on the same VLAN should be able to ping each other.  But, without a router acting as the default gateway for each of the VLANs/subnets - the PC's cannot ping PC's on different VLANs.

To fix that, you will now follow the steps to connect the router.  The router has already been configured with the IP addresses to act as Default Gateway for the 3 VLANs

On 3rd Floor Switch Only:
Go to Config Tab Fast Ethernet0/4 and change to Trunk
Then click CLI tab
If not already in "config-interface" mode for Interface FastEthernet0/4 enter it by typing
config terminal
interface FastEthernet0/4
Then type the following
switchport trunk native vlan 10
switchport nonegotiate
exit
Connect FastEthernet0/0 on Router to FastEthernet0/4 on 3rd Floor Switch using a straight-through cable
If all goes well, all PC's should now be able to ping!
Submit: Screenshot of PC's on different VLANs successfully pinging one another.
![Lab 11-2 Image 1](https://user-images.githubusercontent.com/55714414/68531271-bc196e80-02de-11ea-8036-5d535dffe4cb.PNG)