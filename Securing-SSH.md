* sudo nano /etc/ssh/sshd_config
* PermitRootLogin yes -> no (UNCOMMENT LINE)
* sudo systemctl restart sshd
* Go back to wks01 and use PuTTY to try to login to root on dhcp01
* id -u root -> shows user id of root

### Links
Description - https://docs.google.com/document/d/1cslr9PHGTZtf9Wnf8yVkbd0O91Q3spboS3TNQmRNPuQ/edit#heading=h.deammmc9nc87

Personal - https://docs.google.com/document/d/14DmsUB6nMuMNDfdlzovYID0kAvseDNMy3xLs5rFjDi4/edit