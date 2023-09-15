### Concept:

It is very rare that you will find an enterprise that is either fully Windows, Mac or Linux. You will likely find a heterogeneous environment where many different operating systems are leveraged to accomplish the organization's mission.  In this lab, you will configure an operating system called CentOS.  This particular operating system is open source and has been pre-built for you.  Your job will be to complete the configuration steps to make it useful and manageable in your growing enterprise.

### We will:
* Set up dhcp01 networking settings
* Add a privileged user
* Network test within linux
* Add host and PTR records for dhcp01
* Test remote access
* Work with sudo and history

### Steps and Notes
* Follow video linked in the lab description to plug in values in the table to dhcp01 eth0 - we used nmtui within CentOS and edited the eth0 connection by manually inserting the IP, subnet mask, gateway, and DNS servers
* Also use prior video to add 'charles' user to the wheel group
* Test ping against google.com, ad01-charles, and fw01-charles
* Add A and PTR Records for dhcp01 in forward and reverse lookup zones in ad01 and test pings to dhcp01-charles
* Use ssh command to remote access into charles@dhcp01-charles
* Create sys255 directory in the home directory
* Install tree package

### Links
* Lab Description - https://docs.google.com/document/d/125Ow1J6dk_h_MnZB4vrpCgLh4LokoBaU-RCKISzvHsY/edit
* Personal Lab - https://docs.google.com/document/d/1BWHJgb-W7aCXk66L_lFHLQpgafUh8nKY93M4G9Kl4Jk/edit