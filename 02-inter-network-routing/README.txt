# Lab 02 – Inter-Network Routing Using Cisco Router

## 1. Objective

The objective of this lab is to connect two different Local Area Networks (LANs) using a Cisco router and enable communication between devices belonging to different IP networks.

This lab demonstrates how routers forward packets between different subnets using their routing tables.

## 2. Network Topology

![Network Topology](topology.png)

The network consists of two separate LANs connected through a Cisco router.

- LAN 1 – HR Department
- LAN 2 – IT Department

## 3. Devices Used

| Device | Quantity |
|---|---|
| PC-PT | 4 |
| Cisco 2960 Switch | 2 |
| Cisco 2911 Router | 1 |

## 4. IP Addressing Scheme

### Network 1 – HR Department

Network Address: `192.168.10.0/24`

| Device | Interface | IP Address | Subnet Mask |
|---|---|---|---|
| PC0 | FastEthernet0 | 192.168.10.10 | 255.255.255.0 |
| PC1 | FastEthernet0 | 192.168.10.11 | 255.255.255.0 |
| Router | G0/0 | 192.168.10.1 | 255.255.255.0 |

Default Gateway: `192.168.10.1`

### Network 2 – IT Department

Network Address: `192.168.20.0/24`

| Device | Interface | IP Address | Subnet Mask |
|---|---|---|---|
| PC2 | FastEthernet0 | 192.168.20.10 | 255.255.255.0 |
| PC3 | FastEthernet0 | 192.168.20.11 | 255.255.255.0 |
| Router | G0/1 | 192.168.20.1 | 255.255.255.0 |

Default Gateway: `192.168.20.1`

## 5. Router Configuration

The Cisco router was configured using its Command Line Interface (CLI).

### Configure GigabitEthernet 0/0

```bash
enable
configure terminal

interface gigabitEthernet 0/0
ip address 192.168.10.1 255.255.255.0
no shutdown
exit
```

### Configure GigabitEthernet 0/1

```bash
interface gigabitEthernet 0/1
ip address 192.168.20.1 255.255.255.0
no shutdown
exit

end
```

## 6. Verification Commands

The following commands were used to verify the router configuration.

### Check interface status

```bash
show ip interface brief
```

### Check the routing table

```bash
show ip route
```

The routing table contains two directly connected networks:

- `192.168.10.0/24`
- `192.168.20.0/24`

No static routes were required because both networks are directly connected to the router.

## 7. Connectivity Testing

Connectivity was tested using the `ping` command.

### Test communication within LAN 1

From PC0:

```bash
ping 192.168.10.11
```

### Test communication between LAN 1 and LAN 2

From PC0:

```bash
ping 192.168.20.10
```

### Test communication with another device in LAN 2

```bash
ping 192.168.20.11
```

All tests were successful.

## 8. Key Concepts Learned

- Local Area Networks (LANs)
- IPv4 addressing and subnetting
- Different IP networks and subnets
- Cisco router configuration
- Router interfaces
- Default gateways
- Routing tables
- Directly connected routes
- Inter-network communication
- ICMP and ping

## 9. Conclusion

This lab demonstrated how two separate LANs can communicate through a router.

By configuring router interfaces with appropriate IP addresses and setting default gateways on end devices, communication between different IP networks was successfully established.

This practical exercise provided an introduction to router configuration and the fundamentals of IP routing.

## 10. Tools Used

- Cisco Packet Tracer
- Cisco 2911 Router
- Cisco 2960 Switch
- Git and GitHub