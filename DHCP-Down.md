### Concept:
The DHCP server had a catastrophic failure, having been stolen from the server room!

User workstation is unable to login to the domain.  Alice, the CIO, is very concerned and she needs it taken care of ASAP TODAY!!

Alice wants the DHCP deployed on a Windows member server, and it needs to work exactly the same way as the old DHCP server.

### Steps and Notes
* Add DHCP Server feature to both ad02 and fs01
* Open DHCP manager
* Under fs01 add a new scope
* Add ip range 150-254
* Add default gateway and dns server