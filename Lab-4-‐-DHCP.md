### Concept:
Have you ever had to manually configure an IP address when connecting to a wifi or cellular network?  Of course not! Behind the scenes, DHCP has been taking care of you. This lab will illustrate how DHCP works and why it is a core service in any network with clients.

### We will:
* SSH from AD01 -> DHCP01
* Connect via PuTTY
* Install/Configure/Start DHCP Services
* Configure the Firewall to allow incoming DHCP requests
* Run tests in Wireshark

### Steps and Notes
* Install PuTTY on wks01 or ac01 and enter hostname dhcp01-charles and login as user 'charles'
* sudo yum install dhcp
* vi /etc/dhcp/dhcpd.conf
* Enter configuration into this file with parameters from the lab description
* systemctl start dhcpd
* systemctl enable dhcpd 
* firewall-cmd --add-service=dhcp --permanent (this will enable dhcp service at boot)
* firewall-cmd --reload
* Switch wks01 to automatically obtain ip addresses and dns server
* To restart and commit changes made to dhcp, ssh into dhcp01 and type sudo systemctl restart dhcpd
* To change the lease duration, open up /etc/dhcp/dhcpd.conf and add the parameters in between the curly brackets

### Extra
Explore 3 other items related to DHCP, and dig into their related Wireshark captured packets.

* DHCP Offer: A DHCP Offer is a packet sent by a DHCP server to a DHCP client in response to a DHCP Discover message. It contains an IP address lease offer and other configuration information. Let's examine the related Wireshark captured packets for a DHCP Offer:
Wireshark Capture for DHCP Offer: To capture DHCP Offer packets, filter for DHCP traffic in Wireshark using the display filter "dhcp." Look for packets with the DHCP "Type" field set to "DHCP Offer" and analyze the details of the offered IP address and other configuration options.
* DHCP Decline: DHCP Decline is a DHCP client message indicating that the client has discovered that the offered IP address is already in use on the network. The client sends this message to the DHCP server to reject the offered IP address. Let's examine the related Wireshark captured packets for a DHCP Decline: To capture DHCP Decline packets, filter for DHCP traffic in Wireshark using the display filter "dhcp." Look for packets with the DHCP "Type" field set to "DHCP Decline" and analyze the reason provided by the client for declining the offered IP address.
* DHCP Release: DHCP Release is a message sent by a DHCP client to the DHCP server to relinquish the IP address lease it previously obtained. When a device no longer needs an IP address or is disconnecting from the network, it can send a DHCP Release message to inform the server that it is releasing the IP address. Let's examine the related Wireshark captured packets for a DHCP Release:
Wireshark Capture for DHCP Release: To capture DHCP Release packets, filter for DHCP traffic in Wireshark using the display filter "dhcp." Look for packets with the DHCP "Type" field set to "DHCP Release." Analyze the source IP address, which corresponds to the DHCP client, and any additional information provided in the Release message.

### Links
* Lab Description - https://docs.google.com/document/d/1xNNudD7ch0pSXqaX4MQz4uvHGico4nzwpXnDekzWbws/edit
* Personal Lab - https://docs.google.com/document/d/1N0ILxIgn_WPHykPb3ro3hEy0i_fdCW6-bEvSEY8S4q8/edit