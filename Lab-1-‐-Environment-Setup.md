### Concept
This lab is the very first step in building a small enterprise network and will serve as the foundation of future labs using vSphere as opposed to VMWare. 

We will:
* Become familiar with the lab environment
* Configure our own firewall that separates your student local area network from the other students in the class (SYS255-WAN)
* Configure a single Windows 10 Workstation to communicate with the Internet

### Steps and Notes
* Viewportal for remote access then vSphere
* Change settings of fw01 to include 2 network adapters for WAN and LAN
* Power on fw01 and select 1 to assign interfaces and use em0 for WAN and em1 for LAN
* Set up both interfaces IP addresses, personal coming from the Network Assignments on Canvas homepage
* Power on wks01 and create local admin account
* IPV4 Properties adjustments to screenshot in lab
* Go to 10.0.5.2 in web browser to access pfSense and login with default passwords also in Canvas
* Setup wizard using parameters

### Links
* Lab Description - https://docs.google.com/document/d/1-XcJ2gEjgBkTEluPB4NYKCjHchag2m1UZANIAqLSLMU/edit
* Personal Lab - https://docs.google.com/document/d/1krs43IFjVgi9pOzpPagHVgJztlZa0IdLxfisWOk_v_A/edit?usp=sharing