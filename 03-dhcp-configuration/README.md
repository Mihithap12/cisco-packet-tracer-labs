\# Lab 03 – DHCP Configuration Using Cisco Router



\## 1. Objective



The objective of this lab is to configure Dynamic Host Configuration Protocol (DHCP) on a Cisco router to automatically assign IP addresses and other network configuration details to client devices.



This lab demonstrates how DHCP simplifies network administration by eliminating the need to manually configure IP addresses on individual computers.



\## 2. Network Topology



!\[Network Topology](topology.png)



The network consists of two separate LANs connected through a Cisco router.



\- LAN 1 – HR Department

\- LAN 2 – IT Department



The Cisco router acts as both the default gateway and DHCP server for the two networks.



\## 3. Devices Used



| Device | Quantity |

|---|---|

| PC-PT | 4 |

| Cisco 2960 Switch | 2 |

| Cisco 2911 Router | 1 |



\## 4. IP Addressing Scheme



\### Network 1 – HR Department



Network Address: `192.168.10.0/24`



| Configuration | Value |

|---|---|

| Router Gateway | 192.168.10.1 |

| DHCP Address Range | 192.168.10.100 – 192.168.10.199 |

| Subnet Mask | 255.255.255.0 |

| DNS Server | 8.8.8.8 |



\### Network 2 – IT Department



Network Address: `192.168.20.0/24`



| Configuration | Value |

|---|---|

| Router Gateway | 192.168.20.1 |

| DHCP Address Range | 192.168.20.100 – 192.168.20.199 |

| Subnet Mask | 255.255.255.0 |

| DNS Server | 8.8.8.8 |



\## 5. DHCP Configuration



The Cisco router was configured to act as a DHCP server.



\### Step 1 – Exclude Reserved IP Addresses



```bash

ip dhcp excluded-address 192.168.10.1 192.168.10.99

ip dhcp excluded-address 192.168.20.1 192.168.20.99

```



These addresses are excluded from dynamic allocation to prevent conflicts with reserved network addresses.



\### Step 2 – Configure HR DHCP Pool



```bash

ip dhcp pool HR

network 192.168.10.0 255.255.255.0

default-router 192.168.10.1

dns-server 8.8.8.8

exit

```



\### Step 3 – Configure IT DHCP Pool



```bash

ip dhcp pool IT

network 192.168.20.0 255.255.255.0

default-router 192.168.20.1

dns-server 8.8.8.8

exit

```



\## 6. Client Configuration



All four PCs were configured to obtain their IP addresses automatically.



Configuration steps:



1\. Open the PC.

2\. Navigate to Desktop.

3\. Select IP Configuration.

4\. Select DHCP.



The router automatically assigns the following configuration details:



\- IP address

\- Subnet mask

\- Default gateway

\- DNS server



\## 7. Verification Commands



The following Cisco IOS commands were used to verify DHCP operation.



\### Display DHCP Bindings



```bash

show ip dhcp binding

```



Displays IP addresses leased to DHCP clients.



\### Display DHCP Pools



```bash

show ip dhcp pool

```



Displays DHCP pool information and address availability.



\### Check Router Interfaces



```bash

show ip interface brief

```



Verifies the status and IP addresses of router interfaces.



\### Check Client IP Configuration



```bash

ipconfig

```



Displays the network configuration assigned to a client.



\## 8. Connectivity Testing



Connectivity was tested using ICMP ping.



Example:



```bash

ping 192.168.20.100

```



The destination address should be replaced with the actual IP address assigned to the target PC.



Successful replies confirm that devices in different networks can communicate through the router.



\## 9. DHCP DORA Process



The DHCP address assignment process consists of four steps:



1\. \*\*Discover\*\* – The client broadcasts a request to find a DHCP server.

2\. \*\*Offer\*\* – The DHCP server offers an available IP address.

3\. \*\*Request\*\* – The client requests the offered IP address.

4\. \*\*Acknowledgment\*\* – The DHCP server confirms the IP assignment.



This process is commonly known as DORA.



\## 10. Key Concepts Learned



\- Dynamic Host Configuration Protocol (DHCP)

\- DHCP server and client

\- DHCP address pools

\- Excluded IP addresses

\- Automatic IP address allocation

\- Default gateway configuration

\- DNS server configuration

\- DHCP DORA process

\- Router configuration using Cisco IOS

\- Network connectivity testing



\## 11. Conclusion



This lab demonstrated how to configure a Cisco router as a DHCP server to automatically assign network configuration details to devices in two different LANs.



By creating separate DHCP pools for each subnet, client devices were able to obtain their IP addresses, subnet masks, default gateways, and DNS server addresses automatically.



This practical exercise provided experience with DHCP configuration and demonstrated how DHCP simplifies IP address management in computer networks.



\## 12. Tools Used



\- Cisco Packet Tracer

\- Cisco 2911 Router

\- Cisco 2960 Switch

\- Git and GitHub

