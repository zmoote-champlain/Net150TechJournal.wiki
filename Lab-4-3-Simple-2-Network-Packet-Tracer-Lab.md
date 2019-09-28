Packet Tracer Simple 2 Network - Class Lab
Objectives: Build and observe a Simple Network with 2 Networks
Goals:
⦁	Observe the role of the router
⦁	Identify the impact of each networks as it's own Broadcast Domain
To install Packet Tracer for Linux - there is a download link in the “Download Packet Tracer” portion of Cisco’s website.
Once downloaded, give the .run script execution privileges with chmod +x $FILE, and then execute the .run script with sudo permissions. 
The installer window will then launch, and you are free to install Packet Tracer.
Lab Steps
Open up Packet Tracer and drag the following onto the workspace:
 
 Connections:
1. Use "Straight Through" Cables to connect laptop/server to switches and switches to router (FastEthernet ports on Router) and pay attention to the interfaces you use
2. Network address for Foster is 192.168.3.0/24 
Network address for Skiff is 192.168.1.0/24
 
3. On CNCS Router
⦁	Assign the IP 192.168.3.1 and subnet mask 255.255.255.0 to the Interface connected to the Foster Network
⦁	Assign the IP 192.168.1.1 and subnet mask 255.255.255.0 to the Interface connected to the Skiff Network
4. Configure IP's subnet mask and Default Gateway on the Laptop and Server
⦁	On the Laptop assign 192.168.3.20, mask 255.255.255.0 and 192.168.3.1 as the Gateway
⦁	On the Server assign 192.168.1.40 Mask 255.255.255.0 and 192.168.1.1 as the Gateway
5. Ping server from laptop
Submit: screenshot of successful ping (4 Points)
  
Traffic Analysis in Packet Tracer
1. Go into "Simulation Mode" in Packet Tracer (stopwatch on lower right)
2. From Laptop - open up "Web Browser" on Laptop Desktop
3. Enter the IP address of server and hit "go"
4. Use Capture/Forward to send to packets hop-by-hop
5. Continue until you see HTTP Packets in the Simulation Panel
6. Review Packet Details of a HTTP Packet in the Simulation Panel
SUBMIT: Screenshot of Details (Inbound or Outbound PDU) of a HTTP packet that includes the Source/Destination MAC, Source/Destination IP Address (2 Points)

 
Practice Saving Router config
1. Go back to Real-Time mode (clock)
2. From Router: Config Tab: Save NVRAM
3. From Router: Got to "Physical Tab" and use power button to turn off router. 
4. Power back on by clicking the button again
5. Use Fast Forward button to get links back
6. Check router to make sure Interface IP's are still there
7. Submit Screenshot of CNCS Router showing IP address on an Interface (2 Points)

After Router Reboot:
  
Submission Summary
⦁	Screenshot of Successful ping between Laptop and Server (4 POINTS)
⦁	Screenshot of HTTP Packet Details (2 POINTS)
⦁	Screenshot of Router Interface after Reboot (2 POINTS)
Tech Journal Entry
⦁	Document the use of "Simulation Mode"
⦁	Document how to save configurations on routers
⦁	Enter useful Packet Tracer Tips/Tricks you pick up
 
![43_1](https://user-images.githubusercontent.com/55714414/65818438-3387b880-e1df-11e9-989c-2b7cf4529c14.PNG)
![43_2](https://user-images.githubusercontent.com/55714414/65818439-3387b880-e1df-11e9-88b0-f0aabc4b02da.PNG)
![43_3](https://user-images.githubusercontent.com/55714414/65818440-3387b880-e1df-11e9-8959-67a3ddb1121c.PNG)
![43_4](https://user-images.githubusercontent.com/55714414/65818441-3387b880-e1df-11e9-9b9f-0fcf84ad593c.PNG)
![43_5](https://user-images.githubusercontent.com/55714414/65818442-3387b880-e1df-11e9-833a-ba548f2a8ffc.PNG)