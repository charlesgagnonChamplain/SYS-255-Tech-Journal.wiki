* sudo nano /etc/ssh/sshd_config
* PermitRootLogin yes -> no (UNCOMMENT LINE)
* sudo systemctl restart sshd
* Go back to wks01 and use PuTTY to try to login to root on dhcp01
* id -u root -> shows user id of root