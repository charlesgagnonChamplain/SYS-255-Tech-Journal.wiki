### Concept:

Active Directory is a directory service that primarily handles user authentication and authorization in a Windows network. It stores user accounts, computer information, and other network resources, making it easier to manage and secure them centrally.

Group Policy, on the other hand, is a feature within Active Directory that allows administrators to define and enforce various settings and configurations for users and computers in the network. These policies can govern security settings, software deployment, system configurations, and more, ensuring uniformity and control across the network.

### We will:
* Create an organizational unit (OU) in our domain.
* Create a group policy that enforces various options.
* Apply settings to the groups and computers in the newly created OU.

### Steps and Notes
* Create OU for SYS255 in Server Manager and within that create users Alice, Bob, and Charlie
* Move wks01 to SYS255/Computers
* Create global security group in SYS255 and include Alice and Bob named custom-desktop
* Open group policy management in Server Manager -> Tools
* Select SYS255 and create a new GPO sys255-desktop
* Add custom-desktop user to security filter, remove authenticated users, add domain computers, then under domain computers uncheck apply group policy and deny
* Edit sys255-desktop and under desktop, enable remove recycle bin
* Create new gpo called DisableLastLogin
* Follow the same process as before and under security options, enable don't display last signed-in

### Extra
* Plan for next weeks assessment - I will be reviewing my tech journal and labs in preparation for the assessment and I am going to make a large document combining them all together with all of my notes to have a single place I need to look. I will restore the snapshots I made from the beginning of the semester and practice redoing the important steps in this process as well.

### Links
* Lab Description - https://docs.google.com/document/d/1x9crY4B8ykKc1JTd3JYN8G-cKPt9YJsb_GH1wrTxhoo/edit
* Personal Lab - https://docs.google.com/document/d/1tCWWgWm7qrmE2V0HaiCqEEMCQxogE1KVjQJ-jSwPzxI/edit