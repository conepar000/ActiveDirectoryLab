<h1>Active Directory HomeLab</h1>

 ### [YouTube Demonstration](https://youtu.be/7eJexJVCqJo)

<h2>Description</h2>
Project consists of the setup of Active Directory on Windows Server 2025 on one VM and a setup of a Windows 11 Enterprise version on a separate VM. VM software used for this project is VMWare Workstation Pro that can all be found for free online for you to try. :) Once Active Directory is set up, we will configure the virtual network, learn how to add users, learn how to join a machine to a domain, security groups, Group Policy Objects, grant access to network folders, manage OUs, etc. Patch Management can also be set up using software like SCCM or Action1, but we will keep that separate for a different lab. This lab will cover fundamentals that will help on your IT journey.
<br />


<h2>Languages and Utilities Used</h2>

- <b>PowerShell</b> 
- <b>cmd</b>

<h2>Environments Used </h2>

- <b>Windows Server 2025</b>
- <b>Windows 11 Enterprise</b>

<h2>Home Lab walk-through:</h2>

<p align="center">
(When setting up ISO VM, be sure to add an admin password, otherwise you will have errors when setting up AD) <br/>
 
<p align="center">
Launch ISO of Windows Server 2025 and perform updates, also go into cmd as administrator and do >net user Administrator (password). You will need this for AD.: <br/>
<img src="https://i.imgur.com/BKHGUMo.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Open Server Manager and go thru 'Add roles and features' and select Active Directory services from there. After that process, click on the flag in the top right of Server Manager to make this a domain controller. Make sure to 'Add a new forest'. Name your Active Directory Domain.  <br/>
<img src="https://i.imgur.com/daRAB2H.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Configure DHCP for our Domain Controller. This server need to have static IP, DHCP is not recommended for servers since it has a dynamic IP address. We're gonna want to use the NAT give to us by VMWare Workstation. We do this by going to the edit tab on the top, Virtual Network Editor, finding the NAT subnet address. For example, my subnet address is 192.168.221.0. So, I will set my static address in my VM to 192.168.221.100. Then, 127.0.0.1 is used in the Preferred DNS, since our Domain Controller is our main AD server and we want it to loopback to itself.   <br/>
<img src="https://i.imgur.com/GvyHNMm.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Now go setup the Windows 11 Enterprise VM. Run through the setup and add to domain:  <br/>
<img src="https://i.imgur.com/cdFHBiU.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Wait for process to complete (may take some time):  <br/>
<img src="https://i.imgur.com/JL945Ga.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Sanitization complete:  <br/>
<img src="https://i.imgur.com/K71yaM2.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Observe the wiped disk:  <br/>
<img src="https://i.imgur.com/AeZkvFQ.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>

<!--
 ```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```
--!>
