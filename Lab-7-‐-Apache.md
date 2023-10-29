### Concept:
Apache is a widely used open-source web server software that enables the hosting and delivery of web content on a server. It's commonly used for serving websites and web applications. Linux domain join refers to the process of integrating a Linux server into a Windows-based network, often by joining it to a Windows Active Directory (AD) domain. This allows for centralized user authentication and access control, making it easier to manage Linux servers in a Windows-centric network environment.

### We will:
* Setup web01
* Install httpd
* Configure httpd
* Join web01 to AD domain

### Steps and Notes
* Disable PermitRootLogin in /etc/ssh/sshd_config in web01
* Configure web01 using nmtui with the parameters givin in the lab document
* SSH into web01 and create a named sudo user and add the pc details to the AD
* Logout and log in again
* nslookup the ip and attempt to ping google.com to check if everything was done correctly
* yum install httpd firewalld
* Use firewalld to add http and https services to the firewall
* Go to web01-charles on wks to check if its running correctly
* Remove welcome.conf and add a new file index.html and edit it to show a message  on the webpage
* yum install -y php
* Create a script of a for loop in a new file index.php
* Execute the long commands in the lab doc to install various software for linux domain join
* join the realm using the following command in the doc and then create a user alice@charles.local
* This will add the computer to the AD