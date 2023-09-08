### Concept - Any sizable environment needs a Domain Name Server (DNS) so that you don't need to manually associate IP addresses with hostnames.  In Windows environments, you will often find that the DNS Server and a directory lookup service called active directory are combined on one platform.  We will configure such a system on a Windows Server 2019 virtual machine that provides domain name and active directory services for the 10.0.5.0/24 network.

### We will:
* Configure Server 2019
* Install the ADDS Role
* Configure DNS Manager

### Steps and Notes
* ad01 stores Active Directory and Server 2019
* Make sure ad01, fw01, and wks01 are all powered on to use all aspects of the workstation
* Adjust network adapter for ad01 to LAN-charles.gagnon and open Server 2019
* Set up IP adjustments by clicking on the ethernet icon in the bottom right, going to settings, and then change adapter options
* Change timezone and set machine name to ad01-charles
* Successfully ping google.com in powershell on ad01
* Server Manager -> Manage -> Add roles and features
* Follow settings as per lab document
* After setup, click on the flag with a warning and click the link
* Add a new forest charles.local
* Reboot and log in to Domain Administrator CHARLES/Administrator
* Find DNS Manager in Server 2019 Tools
* In forward lookup zones add a new host under charles.local for fw01 10.0.5.2
* Add PTR Record for 10.0.5.2 and 10.0.5.5 in Reverse Lookup Zones
* Make sure there's both ad01 and fw01 in forward lookup and xx01-charles.charles.local. for 10.0.5.5 and 10.0.5.2 in reverse lookup
* Open Active Directory Users and Computers on ad01
* Add new users under the users folder for charles.gagnon-adm and charles.gagnon
* Add the adm user to Domain Admins group
* Back on wks01, set DNS to 10.0.5.5
* Join new domain on wks01 by Control Panel -> System and Security -> System Properties and change domain to charles with the -adm credentials
* Restart wks01
* Generally from now use the normal account charles.gagnon@charles
* Test steps with deliverable 3 questions

### Links
* Lab Description - https://docs.google.com/document/d/1p_SAaRlDF_noFukhFArUedUR1bblM1nifSaRPDSG1tY/edit
* Personal Lab - https://docs.google.com/document/d/1DGNooQraDNrN4uEWrtbvH8ulGpgsrU_pfECkMufepiQ/edit?usp=sharing