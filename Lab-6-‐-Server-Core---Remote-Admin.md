### Concept:
Server Core and Remote Administrator Tools are components of the Windows Server operating system that provide administrators with a more efficient and secure way to manage and maintain Windows servers. These components help streamline server management and reduce the attack surface of the server by minimizing the installation of unnecessary graphical user interface components.

### We will:
* Setup a Windows 2019 Server Core machine to act as a file server.  Use the command line to perform usual local tasks (change the IP, change the server name, etc).  
* Connect to the new server FS01 from AD02 using RSAT and add File Services.

### Steps and Notes:
* Always make sure port in vcenter is the LAN
* Start fs01 and set up a username and password for local admin
* Use sconfig and select network adapter settings and adjust them per the lab document
* Change the domain to charles and use the -adm account
* Rename the computer to fs01-charles
* Restart and log in to 'Other User' and use the -adm account
* Log in to ad02 with -adm and add roles and features through server manager and select file server resource manager tools
* Add fs01 to all servers
* Create the OU structure described in the lab document in the domain
* Add roles and features to fs01 and add file server resource manager
* Run 'netsh advfirewall firewall set rule group=”Remote File Server Resource Manager Management” new enable=yes'
* In the bottom tab of server manager, select servers, fs01, and then create a new share with Quick share smb named sales
* In customized permissions, delete everyone has access and add sales-users with full control

### Map a Drive:
* Open group policy management console
* Right Click and Select “Create a GPO in this domain, and Link it here”
* Put it in users and name it anything
* Go to settings and navigate to User Configuration -> Preferences -> Windows Settings -> Drive Mappings
* Add new mapped drive
* Targeting the security group and users organizational unit
* Reboot to confirm gpo changes