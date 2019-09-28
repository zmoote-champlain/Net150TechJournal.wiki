NET-150-01 Lab 2-2 Observing LAN Activity

When finding the default gateway in Linux, I used the command “ip route show”.

The result of the default gateway was 192.168.3.250

Running the command “ping 192.168.3.250” results in an infinite ping, and requires a manually halt with Control+C. 

****Default Gateway****

 

ICMP Request
Source MAC Address: 2c:4d:54:f1:92:aa
Destination MAC Address: ec:13:db:c8:8e:81

ICMP Response
Source MAC Address: ec:13:db:c8:8e:81
Destination MAC Address: 2c:4d:54:f1:92:aa

 

MAC Address of my Workstation: 2c:4d:54:f1:92:aa
MAC Address of Default Gateway: ec:13:db:c8:8e:81
****End of Default Gateway****

****Instructor’s PC (given IP 192.168.3.100)****

 

ICMP Request
Source MAC: 2c:4d:54:f1:92:aa
Destination MAC: 2c:4d:54:f1:93:d6

ICMP Response
Source MAC: 2c:4d:54:f1:93:d6
Destination MAC: 2c:4d:54:f1:92:aa

 

MAC Address of instructor’s PC: 2c:4d:54:f1:93:d6
****End of Instructor’s PC****

****Neighbor’s PC (ping the following: 192.168.3.112)****

 

ICMP Request
Source MAC Address: 2c:4d:54:f1:92:aa
Destination MAC Address: 2c:4d:54:f1:93:83

ICMP Response
Source MAC Address: 2c:4d:54:f1:93:83
Destination MAC Address: 2c:4d:54:f1:92:aa

 

MAC Address of my Workstation: 2c:4d:54:f1:92:aa
MAC Address of Neighbors Workstation: 2c:4d:54:f1:93:83
****End of Neighbor’s Workstation****

