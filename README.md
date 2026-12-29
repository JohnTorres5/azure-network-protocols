<p align="center">
<img src="https://i.imgur.com/Ua7udoS.png" alt="Traffic Examination"/>
</p>

<h1>Network Security Groups (NSGs) and Inspecting Traffic Between Azure Virtual Machines</h1>
In this tutorial, we observe various network traffic to and from Azure Virtual Machines with Wireshark as well as experiment with Network Security Groups. <br />

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Various Command-Line Tools
- Various Network Protocols (SSH, RDH, DNS, HTTP/S, ICMP)
- Wireshark (Protocol Analyzer)

<h2>Operating Systems Used </h2>

- Windows 10 (21H2)
- Ubuntu Server 20.04

<h2>High-Level Steps</h2>

- Step 1: Create two Azure Virtual Machines (Windows 10 and Ubuntu Linux) within the same Resource Group and Virtual Network.
- Step 2: Install Wireshark on the Windows VM and capture ICMP traffic between the two virtual machines and to external websites.
- Step 3: Configure Network Security Groups (NSGs) to block and allow ICMP traffic, observing how firewall rules affect network communication.
- Step 4: Capture and analyze SSH, DHCP, DNS, and RDP traffic using Wireshark.

<h2>Actions and Observations</h2>

<p>
<img width="2560" height="1235" alt="Screenshot 2026-12-29 103151" src="https://github.com/user-attachments/assets/e5be9739-5a8d-49bc-82ba-c1a88d3e319a" />
</p>
<p>
In Microsoft Azure, create a resource group. When you have completed that, start creating the Windows virtual machine first; ensure that, while creating the virtual machine, you select the previously created resource group, and allow it to create a virtual network and subnet. While creating the Linux virtual machine, ensure that you create it in the previous resource group and make sure the virtual network and subnet match those of the Windows virtual machine.
</p>
<br />

<p>
<img width="1723" height="303" alt="Screenshot 2026-12-29 104313" src="https://github.com/user-attachments/assets/1f6c0fde-1ac2-4c14-8222-83f12ff2d8a0" />
<img width="1699" height="306" alt="Screenshot 2026-12-29 104336" src="https://github.com/user-attachments/assets/1db7958e-335d-4a9e-bc9d-6731bb59d212" />
</p>
<p>
You can see in the above images that both virtual machines are on the same virtual network vnet-westus2-1/snet-westus2-1. By placing both virtual machines on the same virtual network, we allow them to communicate using their private IP addresses.
</p>
<br />

<p>
<img width="1171" height="311" alt="image2" src="https://github.com/user-attachments/assets/f5c3aa8d-b245-420f-8c52-e23d9a4b244d" />
</p>
<p>
After connecting to your Windows virtual machine via Remote Desktop Connection, download and open Wireshark. Start a packet capture by clicking the Ethernet connection and filtering for ICMP traffic. ICMP is used to test network connectivity. When we ping the private ip address of the Linux virtual machine, request packets are sent from the Windows VM, and the Ubuntu VM responds with reply packets.
</p>
<br />

<p>
<img width="1250" height="343" alt="image8" src="https://github.com/user-attachments/assets/bcb5c447-78b2-41b1-af23-f3ac9c3af7b2" />
</p>
<p>
This is what the traffic looks like when pinging an external website like google.com. ICMP traffic can also be used to test connectivity to external networks. You may notice DNS traffic occurring separately when the domain name is resolved into an IP address.
</p>
<br />

<p>
<img width="1916" height="763" alt="denyicmp" src="https://github.com/user-attachments/assets/33c39a74-5e2a-44fa-9509-7fee67980795" />
</p>
<p>
Open the network security group your Linux VM is using and disable inbound ICMP traffic. The inbound firewall rule DenyAnyCustomAnyInbound blocks ICMP traffic. This prevents the Ubuntu VM from responding to incoming ping requests.
</p>
<br />

<p>
<img width="1999" height="686" alt="image1" src="https://github.com/user-attachments/assets/14cd3433-8c64-43c6-889a-f2bb823f53d5" />
</p>
<p>
After blocking inbound ICMP traffic through the network security group. When we tried to continuously ping the Ubuntu VM, the Windows VM continued sending ping requests, but the Ubuntu VM no longer responded. You can even see in the cmd that it says 'Request timed out'.
</p>
<br />

<p>
<img width="1999" height="706" alt="image5" src="https://github.com/user-attachments/assets/5b46b533-3766-4baa-a9a6-5a5b09c2aee9" />
</p>
<p>
Unblock the ICMP inbound traffic by deleting the inbound rule previously created. Afterward, continuously ping the Ubuntu VM and notice that once ICMP traffic was allowed again, the Ubuntu VM resumed responding to ping requests. This demonstrates how NSG rules control network traffic between virtual machines. 
</p>
<br />

<p>
<img width="1999" height="884" alt="image6" src="https://github.com/user-attachments/assets/5763782a-d125-4561-85b3-665ef5f9c344" />
</p>
<p>
SSH into your Linux VM using PowerShell with ssh username@<private IP address>. Once connected, run some Linux commands (cd, pwd, ls, etc.). SSH provides a secure way to remotely access another computer through an encrypted connection. Wireshark can identify SSH traffic, but cannot normally read the encrypted commands and responses. You can exit by typing exit, then pressing Enter. 
</p>
<br />

<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>
<p>
Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.
</p>
<br />

<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>
<p>
Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.
</p>
<br />

<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>
<p>
Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.
</p>
<br />

<p>
That is all; remember to delete the resource group that you created to clean up when you are finished.
</p>
<br />

