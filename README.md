
<h1>DNS Troubleshooting Lab</h1>
<h2>Description</h2>
This hands-on lab simulates a real-world IT Help Desk incident in which an end user is unable to access websites due to an incorrect DNS configuration.
Using a Windows 11 virtual machine within VMware Workstation, I intentionally introduced a static DNS misconfiguration to replicate a network connectivity issue. The objective was to follow a structured troubleshooting methodology, identify the root cause, restore proper network functionality, and document the incident using ServiceNow.
<br />
<h2>Environments Used </h2>

- <b>Windows 11 - VM</b> 
<h2>Utilities Used</h2>

- <b>Servicenow</b>
<p align="center">
There is an issue with websites not showing up: <br/>
<img src="https://i.imgur.com/eOSKMcK.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Run a “ipconfig /all” command to check the DNS Servers field to determine which DNS servers your computer is configured to use:  <br/>
<img src="https://i.imgur.com/rUaOI5G.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
 Test DNS Servers and Default Gateway:  <br/>
<img src="https://i.imgur.com/glK77BQ.png"  height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Test external IP connectivity. I will test Google: <br/>
<img src="https://i.imgur.com/D1HUDMC.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Test the configured DNS server directly: <br/>
<img src="https://i.imgur.com/3y4hxvY.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Lets fix the issue with DHCP automation: <br/>
<img src="https://i.imgur.com/i42qIuS.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Verify correct DNS: <br/>
<img src="https://i.imgur.com/WYy4z5z.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Verify  DNS resolution: <br/>
<img src="https://i.imgur.com/8R0rCub.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
<h2>Servicenow Ticket </h2>
This is my Service now ticket setup: <br/>
<img src="https://i.imgur.com/Ebe9NKm.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
These are the work notes: <br/>
<img src="https://i.imgur.com/u56Uw8D.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
These are the resolution notes on the incident regarding the DNS: <br/>
<img src="https://i.imgur.com/JPmvc13.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
