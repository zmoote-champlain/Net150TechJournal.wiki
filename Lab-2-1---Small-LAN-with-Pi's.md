NET-150-01 Lab 2-1 Small LAN with Pi’s


Setting up a Simple LAN with Raspberry Pi

Change eth0 IPv4 address to 192.168.100.3
Open terminal
Type ip addr
Connect via ethernet to the provided switch board if ip addr shows correctly

During the process of this lab, we were unable to assign a static IP address. We tried both using a subnet of /24 and entering the IP without the subnet.

We tried hard-rebooting three times on Pi #3 as well as various other Pi’s being used by other students and the results were the same. Hard-rebooting did not solve assigning a static IP.

A static IP can be defined as manually pre-setting the IPv4 address of a network interface with an address that cannot change. 

A dynamic IP can be defined as a IP that is assigned by the router, and can be changed on the fly when another device disconnects from the network.

![22_1](https://user-images.githubusercontent.com/55714414/65818406-31bdf500-e1df-11e9-9a05-f0c5057de59b.PNG)

Answering questions:
1) What is this number?: The number is the MAC address, in hexadecimal form. Mine is 2c:4d:54:f1:92:aa
2) The first 6 characters (2c:4d:54) is the organizational unique identifier, or OUI
3) Using an OUI lookup tool, I found that 2c:4d:54 is associated with “AsustekC ASUSTek COMPUTER INC”, also known as the company ASUS.