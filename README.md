# dummies-networking
Beginner's Networking setup and configuration with Cisco Packet Tracer
This Repository demonstrate the my basic understanding on networking with the usage of Cisco Packet Tracer simulation software
It covers all the Practical courses and examples the person who want to start a networking from scratch could reference to and gain and experience the networking basics.

# 1. Home Network Setup and Configuration

## Network Devices
- ISP-Cloud
- Server
- Cable Splitter
- Modem
- Router

## End Devices or Hosts
- Laptop (Wireless connected)
- 2 Desktops (Office pc, Room Desktop) (Straight-through cable connected)
- TV (coaxial cable connected)

## Physical Topology
### 1. Office Room
- Office Desktop
- Wireless Router
- Modem

### 2. Bedroom
- Desktop

### 3. Furniture Room
- Laptop
- TV
### Physical topology image
<img src="Images/PhysicalTopology.png" />
### Logical topology image
<img src="Images/LogicalTopology.png" />

# how everything works form end-to-end workthrough
1. We first setup the network devices as ISP-Cloud, Cable Splitter, Modem, Office Desktop, Bedroom Desktop, Furniture room laptop and TV
2. we connect the ISP-Cloud to the server on the internet with straight-through cable
3. We connect the ISP to the cable splitter (coaxial cable splitter)
4. We connect the TV direct to the cable splitter (we turn the TV on and we see the image or data from the server on internet)
5. we connect the cable splitter to the modem in office room with coaxial cable
6. we connect the modem to our home router <strong>internet interface</strong> with straight-through cable
7. We connect office desktop to the home router
8. We configure our wireless router through our desktop browser remotely (setting password, SSID, Network Frequency bands, Security Mode, DHCP maximum pool size or range)
9. We connect Bedroom desktop to the wireless router with straight-through cable
10. We connect our furniture room wirelessly to the wireless router
11. We test with <i>skillsforall.srv</i> website that is hosted on the server
<br/>
<br/>


# 2. Web Client and Server Integration
## Network devices
- Remote Router
- Local Router
- Two Switches
## Host devices
- One Laptop
- Two Web servers
- DNS Server
## Logical topology
- <b style="color: royalblue">Clustered routes are RIP prorocol configured for allowing the externally network communication</b>
<img src="Images/webClientServer.png" />

# License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.




