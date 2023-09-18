

* To restart and commit changes made to dhcp, ssh into dhcp01 and type sudo systemctl restart dhcpd
* To change the lease duration, open up /etc/dhcp/dhcpd.conf and add the parameters in between the curly brackets