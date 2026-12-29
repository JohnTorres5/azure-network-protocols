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
In Microsoft Azure, begin by creating a Resource Group. Once the Resource Group has been created, start creating the Windows virtual machine. Make sure to select the previously created Resource Group and allow Azure to create a new Virtual Network and Subnet. When creating the Linux virtual machine, select the same Resource Group, Virtual Network, and Subnet used by the Windows virtual machine.
</p>
<br />

<p>
<img width="1723" height="303" alt="Screenshot 2026-12-29 104313" src="https://github.com/user-attachments/assets/1f6c0fde-1ac2-4c14-8222-83f12ff2d8a0" />
<img width="1699" height="306" alt="Screenshot 2026-12-29 104336" src="https://github.com/user-attachments/assets/1db7958e-335d-4a9e-bc9d-6731bb59d212" />
</p>
<p>
As shown in the images above, both virtual machines are connected to the same Virtual Network (vnet-westus2-1) and Subnet (snet-westus2-1). Placing both virtual machines on the same Virtual Network allows them to communicate with each other using their private IP addresses.
</p>
<br />

<p>
<img width="1171" height="311" alt="image2" src="https://github.com/user-attachments/assets/f5c3aa8d-b245-420f-8c52-e23d9a4b244d" />
</p>
<p>
After connecting to the Windows virtual machine through Remote Desktop, download and install Wireshark. Start a packet capture by selecting the Ethernet network interface and applying the ICMP display filter. ICMP is commonly used to test network connectivity. When we ping the private IP address of the Linux virtual machine, the Windows VM sends ICMP Echo Request packets, and the Ubuntu VM responds with ICMP Echo Reply packets. This allows us to verify that the two virtual machines can successfully communicate with each other.
</p>
<br />

<p>
<img width="1250" height="343" alt="image8" src="https://github.com/user-attachments/assets/bcb5c447-78b2-41b1-af23-f3ac9c3af7b2" />
</p>
<p>
The image above shows the network traffic generated when pinging an external website such as google.com. ICMP can also be used to test connectivity to external networks. Before sending the ping requests, the Windows VM must resolve the domain name into an IP address using DNS. Wireshark allows us to observe the resulting ICMP packets exchanged with the external destination.
</p>
<br />

<p>
<img width="1916" height="763" alt="denyicmp" src="https://github.com/user-attachments/assets/33c39a74-5e2a-44fa-9509-7fee67980795" />
</p>
<p>
Open the Network Security Group associated with the Linux virtual machine and configure an inbound security rule to deny ICMP traffic. In this example, the inbound firewall rule named DenyAnyCustomAnyInbound blocks incoming ICMP traffic. This prevents the Ubuntu VM from receiving the ping requests sent by the Windows VM, demonstrating how Network Security Groups can control network communication.
</p>
<br />

<p>
<img width="1999" height="686" alt="image1" src="https://github.com/user-attachments/assets/14cd3433-8c64-43c6-889a-f2bb823f53d5" />
</p>
<p>
After blocking inbound ICMP traffic through the Network Security Group, we attempted to continuously ping the Ubuntu VM from the Windows VM. As shown in the screenshot, the Windows VM continued sending ICMP Echo Request packets, but no Echo Reply packets were received. The PowerShell window also displays "Request timed out" messages, confirming that the ping requests were not receiving responses.
</p>
<br />

<p>
<img width="1999" height="706" alt="image5" src="https://github.com/user-attachments/assets/5b46b533-3766-4baa-a9a6-5a5b09c2aee9" />
</p>
<p>
To restore communication, remove the previously created inbound rule blocking ICMP traffic. Afterward, continuously ping the Ubuntu VM again and observe the results in Wireshark. Once ICMP traffic was allowed again, the Ubuntu VM resumed responding to the ping requests. This demonstrates how modifying Network Security Group rules can allow or restrict network communication between virtual machines.
</p>
<br />

<p>
<img width="1999" height="884" alt="image6" src="https://github.com/user-attachments/assets/5763782a-d125-4561-85b3-665ef5f9c344" />
</p>
<p>
Change the Wireshark display filter to SSH. From PowerShell, establish an SSH connection to the Linux virtual machine using the command `ssh username@private IP address`. Once connected, execute several Linux commands, such as `cd`, `pwd`, and `ls`, to generate network traffic. SSH (Secure Shell) provides a secure way to remotely access and manage another computer through an encrypted connection. Wireshark can identify and display SSH packets, but cannot normally read the encrypted commands and responses. To end the connection, type `exit` and press Enter.
</p>
<br />

<p>
<img width="1999" height="590" alt="image3" src="https://github.com/user-attachments/assets/fafe3321-de5a-4fbe-8577-3f4bc4b6aeb3" />
</p>
<p>
Change the Wireshark display filter to DHCP. Next, open PowerShell as an administrator and execute the command `ipconfig /renew` to request an IP address lease renewal. DHCP (Dynamic Host Configuration Protocol) automatically assigns IP addresses and other network configuration information to devices. By renewing the IP address, we can observe the DHCP-related traffic exchanged between the Windows VM and the DHCP server.
</p>
<br />

<p>
<img width="1999" height="1067" alt="image7" src="https://github.com/user-attachments/assets/574efaef-bb49-4be8-86c9-737a5899927d" />
</p>
<p>
Change the Wireshark display filter to DNS. From PowerShell, execute the `nslookup` command for google.com and disney.com to look up their corresponding IP addresses. DNS (Domain Name System) translates domain names into IP addresses, allowing computers to locate websites and other network resources. Wireshark allows us to observe the DNS queries sent by the Windows VM and the responses received from the DNS server.
</p>
<br />

<p>
<img width="1999" height="1068" alt="image4" src="https://github.com/user-attachments/assets/4ee40c22-e8a0-451e-9b74-d6ccf13a7c79" />
</p>
<p>
Change the Wireshark display filter to `tcp.port == 3389` to capture RDP traffic. You should notice a continuous stream of packets while the Remote Desktop session is active. This is because RDP (Remote Desktop Protocol) allows users to remotely interact with another computer by continuously exchanging information between the two systems. This includes screen updates, user input, and other session-related data. Unlike a simple ping request, RDP requires ongoing communication to maintain the remote desktop session.
</p>
<br />

<p>
After completing the lab, disconnect from the Remote Desktop session and return to the Microsoft Azure portal. Delete the Resource Group created at the beginning of the lab. This will remove the associated virtual machines and other resources, helping prevent unnecessary Azure charges.
</p>
<br />

