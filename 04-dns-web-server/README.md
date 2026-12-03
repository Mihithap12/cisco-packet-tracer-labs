\# Lab 04 – DNS and Web Server Configuration Using Cisco Packet Tracer



\## 1. Objective



The objective of this lab is to configure a Domain Name System (DNS) server and a Web Server within a network using Cisco Packet Tracer.



This lab demonstrates how domain names are translated into IP addresses using DNS and how clients access websites using HTTP.



\## 2. Network Topology



!\[Network Topology](topology.png)



The network consists of two LANs connected through a Cisco router.



\- LAN 1 – HR Department

\- LAN 2 – IT Department



The IT department hosts the DNS server and Web server. Both departments can access the internal company website.



\## 3. Devices Used



| Device | Quantity |

|---|---|

| PC-PT | 4 |

| Cisco 2960 Switch | 2 |

| Cisco 2911 Router | 1 |

| Server-PT (DNS Server) | 1 |

| Server-PT (Web Server) | 1 |



\## 4. IP Addressing Scheme



\### Network 1 – HR Department



Network Address: `192.168.10.0/24`



| Configuration | Value |

|---|---|

| Router Gateway | 192.168.10.1 |

| DHCP Range | 192.168.10.100 – 192.168.10.199 |

| Subnet Mask | 255.255.255.0 |



\### Network 2 – IT Department



Network Address: `192.168.20.0/24`



| Device | IP Address |

|---|---|

| Router Gateway | 192.168.20.1 |

| DNS Server | 192.168.20.2 |

| Web Server | 192.168.20.10 |

| DHCP Range | 192.168.20.100 – 192.168.20.199 |



Subnet Mask: `255.255.255.0`



\## 5. DNS Server Configuration



The DNS server was assigned a static IP address.



Configuration:



\- IP Address: `192.168.20.2`

\- Subnet Mask: `255.255.255.0`

\- Default Gateway: `192.168.20.1`



DNS service was enabled through the Server-PT Services tab.



\### DNS Resource Record



An A record was created to map the company domain name to the Web Server IP address.



| Domain Name | Record Type | IP Address |

|---|---|---|

| www.company.local | A Record | 192.168.20.10 |



This allows clients to access the Web Server using its domain name instead of its IP address.



\## 6. Web Server Configuration



The Web Server was assigned a static IP address.



| Configuration | Value |

|---|---|

| IP Address | 192.168.20.10 |

| Subnet Mask | 255.255.255.0 |

| Default Gateway | 192.168.20.1 |

| DNS Server | 192.168.20.2 |



HTTP service was enabled through the Server-PT Services tab.



The default `index.html` page was customized to display an internal company website.



Website URL:



`http://www.company.local`



\## 7. DHCP DNS Configuration



The existing DHCP configuration was updated to distribute the internal DNS server address to all client devices.



The following Cisco IOS commands were used:



\### Update HR DHCP Pool



```bash

configure terminal



ip dhcp pool HR

dns-server 192.168.20.2

exit

```



\### Update IT DHCP Pool



```bash

ip dhcp pool IT

dns-server 192.168.20.2

exit



end

```



All client PCs were configured to obtain their network settings automatically using DHCP.



\## 8. Verification Commands



The following commands were used to verify network connectivity and DNS resolution.



\### Display Client Configuration



```bash

ipconfig

```



Displays the IP address, subnet mask, default gateway and DNS server assigned to a client.



\### Test DNS Server Connectivity



```bash

ping 192.168.20.2

```



\### Test Web Server Connectivity



```bash

ping 192.168.20.10

```



\### Verify DNS Resolution



```bash

nslookup www.company.local

```



Expected DNS resolution:



`www.company.local → 192.168.20.10`



\## 9. Website Access and Testing



The internal company website was accessed through the Web Browser application on client PCs.



Website URL:



`http://www.company.local`



Successful website access confirms that:



\- DNS resolution is working.

\- The Web Server is reachable.

\- HTTP service is operational.

\- Routing between the two networks is functioning.



\## 10. Network Protocols Used



| Protocol | Purpose | Port |

|---|---|---|

| DNS | Domain name resolution | UDP 53 |

| HTTP | Web communication | TCP 80 |

| DHCP | Automatic IP configuration | UDP 67/68 |

| ICMP | Network connectivity testing | No TCP/UDP port |



\## 11. Key Concepts Learned



\- Domain Name System (DNS)

\- DNS A records

\- DNS name-to-IP address resolution

\- DNS server configuration

\- Web server configuration

\- HTTP communication

\- DHCP DNS configuration

\- Static IP addressing for servers

\- Client-server communication

\- Inter-network communication



\## 12. Conclusion



This lab demonstrated how DNS and Web Server services can be configured within a computer network.



A DNS server was configured to resolve the domain name `www.company.local` to the Web Server's IP address.



The Web Server was configured to host an internal company website using HTTP. Client computers from both LANs were able to access the website using its domain name.



This practical exercise provided experience with DNS configuration, web hosting, DHCP integration and client-server communication.



\## 13. Tools Used



\- Cisco Packet Tracer

\- Cisco 2911 Router

\- Cisco 2960 Switch

\- Server-PT

\- Git and GitHub

