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
<br/>
<br/>

# 3. FTP Services usage
## network devices
- Remote router (included in clustered devices to form internet like)
- switch (included in clustered devices to form internet like)
- Home wireless router to connect local/home devices wirelessly to the internet (cluster)
## Host devices
- Home Laptop
## Logical Topology

<img src="Images/FTP_service_image.png" />

### How this FTP is Implemented
1. We Combine router with switch to form internet like component
2. we configure FTP server and we enable both FTP and DNS services
3. We connect FTP Server to the switch
4. We configure the clustered Router to be DHCP Server with DNS we configured in FTP server, and we release the pool to the network where home wireless router is in
5. We Connect the home wireless router to the DHCP Server configured router which is in cluster called internet
6. We leave the default DHCP configuration so that the home wireless support devices can get the IP addresses automatically
7. we test by running `ftp fpt_server_dns_name` or `ftp ftp_serser_IP_address`
8. We fill the credentials
9. We perform all the ftp based operations remotely from our home PC device

<br />
<br />


# 4. Telent and SSH
this owkr demonstrate only the ssh enabled and being used and telnet disabled because SSH is secure. instead of using telnet you are recommended highly to use SSH because SSH it is secure especially in encrypting the exhanged data through transmission

## Logical topology
<img src="Images/Telnet_SSH.png" />

## How it is configured
1. We have the internet that is made of two routers one for suppling DHCP to the hosts devices and another for connecting the remote SSH configured router to the local network inorder to reach on each side <strong>(clustered two router to form internet like)</strong>
2. We configure the SSH and disable the Telnet on a remote HQ router
3. We configure the RIP protocol into all routers to their adjucent networks in order to be able to router from local network to the internet then to the remote HQ SSH configured router
4. We connect the two client laptops to the DHCP Server router
5. we access HQ SSH enabled router through the local laptop in cmd with `ssh -l ssh_router_username ssh_router_ip_address` then `password: ssh_router_password`


# Networking Basics Certificate

<a href="Certificate/Networking_Basics_certificate_alain-loui-36-gmail-com_07be815f-1a1f-4851-9840-e349b09f7545.pdf">
  <img src="Images/Networking_basics_certificate.png" />
  <b>Certificate of Networking Basics Issued by Cisco Networking Academy</b>
</a>


# License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.




