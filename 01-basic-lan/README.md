\# Lab 01 - Basic LAN Configuration



\## Objective



Build a simple Local Area Network using

four computers and one Cisco 2960 switch.



\## Network Topology



!\[Network Topology](topology.png)



\## Devices Used



| Device | Quantity |

|---|---|

| PC-PT | 4 |

| Cisco 2960 Switch | 1 |



\## IP Addressing



| Device | IP Address | Subnet Mask |

|---|---|---|

| PC0 | 192.168.10.1 | 255.255.255.0 |

| PC1 | 192.168.10.2 | 255.255.255.0 |

| PC2 | 192.168.10.3 | 255.255.255.0 |

| PC3 | 192.168.10.4 | 255.255.255.0 |



\## Network Configuration



\- Network Address: 192.168.10.0/24

\- Topology: Star

\- Connection: Ethernet

\- Switching: Layer 2



\## Testing



Connectivity is tested using ICMP ping.



Example:



ping 192.168.10.2



\## Expected Result



All four computers should communicate

successfully within the same LAN.



\## Key Concepts Learned



\- IPv4 addressing

\- Subnet masks

\- Ethernet connections

\- MAC addresses

\- ARP

\- ICMP

\- LAN switching

