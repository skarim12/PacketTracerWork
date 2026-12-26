# Cisco Packet Tracer Labs

These are networking labs I completed in Cisco Packet Tracer as part of my CCNA coursework at St. John's University. They cover switch security, IPv4 and IPv6 addressing, redundancy, wireless, and troubleshooting.

I am a Cybersecurity Systems student, so the switch security labs interested me the most. Many attacks on a local network start at the switch, and a few commands can stop them.

## Labs

| Lab | Topic | File |
| --- | --- | --- |
| 6.4.1 | EtherChannel | [Open](6.4.1%20Packet%20Tracer%20-%20Implement%20Etherchannel.pka) |
| 7.4.1 | DHCPv4 | [Open](7.4.1%20Packet%20Tracer%20-%20Implement%20DHCPv4.pka) |
| 8.5.1 | SLAAC and DHCPv6 | [Open](8.5.1.pkt-SLAAC%20and%20DHCPv6%20config.pkt) |
| 9.3.3 | HSRP | [Open](9.3.3-packet-tracer---hsrp-configuration-guide.pka) |
| 11.1.10 | Port security | [Open](11.1.10-packet-tracer---implement-port-security.pka) |
| 11.6.1 | Switch security | [Open](11.6.1-packet-tracer---switch-security-configuration.pka) |
| 11.6.2 | Switch security, full configuration | [Open](11.6.2.pkt-switch%20security%20config.pkt) |
| 13.1.10 | Wireless network | [Open](13.1.10-packet-tracer---configure-a-wireless-network.pka) |
| 13.3.1 | Testing connectivity with ICMP | [Open](13.3.1%20Packet%20Tracer%20-%20Use%20ICMP%20to%20Test%20and%20Correct%20Network%20Connectivity-1-2.pka) |
| 16.5.1 | Securing network devices | [Open](16.5.1-packet-tracer---secure-network-devices.pka) |

## Featured lab: Switch security (11.6.2)

**Devices:** 1 router (R1), 2 switches (S1 and S2), 2 PCs

In this lab, I secured a small network against common Layer 2 attacks.

<!-- Upload your screenshot to a folder named images, then delete this line and the one below it.
![Switch security topology](images/switch-security-topology.png)
-->

| VLAN | Name | Purpose |
| --- | --- | --- |
| 10 | Management | PCs and switch management, 192.168.10.0/24 |
| 333 | Native | Native VLAN on the trunk |
| 999 | ParkingLot | Unused ports |

**What I configured**

- **Trunking:** I set the link between S1 and S2 as a trunk, moved the native VLAN to 333, and turned off negotiation with `switchport nonegotiate`. This helps prevent VLAN hopping.
- **Unused ports:** I shut down 47 unused ports across both switches and moved them to VLAN 999, so plugging into an open port does not give anyone access.
- **Port security:** I limited the number of MAC addresses on each PC port. S1 allows 3 and uses `restrict`, and S2 allows 2 and uses `protect`. Both drop traffic from unknown devices, but only `restrict` logs the violation.
- **DHCP snooping:** I enabled it on S2 for VLAN 10 and trusted only the trunk port, which blocks rogue DHCP servers.
- **PortFast and BPDU guard:** I enabled both on the PC ports, so a port shuts down if someone connects a switch to it.
- **DHCP:** R1 gives out addresses for VLAN 10, with the router and switch addresses excluded.

```
interface FastEthernet0/6
 switchport access vlan 10
 switchport mode access
 switchport port-security
 switchport port-security maximum 3
 switchport port-security violation restrict
 switchport port-security aging time 60
 spanning-tree portfast
 spanning-tree bpduguard enable
```

## Featured lab: SLAAC and DHCPv6 (8.5.1)

**Devices:** 2 routers (R1 and R2), 2 switches (S1 and S2), 2 PCs

In this lab, I configured two ways for a PC to get its IPv6 settings.

<!-- Upload your screenshot to a folder named images, then delete this line and the one below it.
![DHCPv6 topology](images/dhcpv6-topology.png)
-->

| Network | Prefix | Method |
| --- | --- | --- |
| R1 LAN | 2001:db8:acad:1::/64 | SLAAC with stateless DHCPv6 |
| R1 to R2 | 2001:db8:acad:2::/64 | Static |
| R2 LAN | 2001:db8:acad:3::/64 | Stateful DHCPv6 |

**What I configured**

- **Stateless DHCPv6:** On the R1 LAN, the PC creates its own address with SLAAC and gets the DNS server and domain name from DHCPv6. I set this with `ipv6 nd other-config-flag`.
- **Stateful DHCPv6:** On the R2 LAN, `ipv6 nd managed-config-flag` tells the PC to get its address from the DHCPv6 server.
- **Routing:** I added an IPv6 default route on each router so both LANs can reach each other.
- **Device access:** I set console, VTY, and enable passwords, turned on password encryption, and added a login banner.

## Other labs

- **EtherChannel (6.4.1):** Combines several links between switches into one logical link for more bandwidth and redundancy.
- **DHCPv4 (7.4.1):** Uses a router to assign IPv4 addresses automatically.
- **HSRP (9.3.3):** Lets two routers share one virtual gateway, so users stay connected if one router fails.
- **Port security (11.1.10):** Controls which devices can use a switch port.
- **Switch security (11.6.1):** Applies several Layer 2 protections together.
- **Wireless network (13.1.10):** Sets up a wireless network and connects devices to it.
- **ICMP (13.3.1):** Uses `ping` and `traceroute` to find and fix connectivity problems.
- **Securing network devices (16.5.1):** Hardens a router and switch against unauthorized access.

## How to open these labs

1. Install [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer). It is free with a Cisco Networking Academy account.
2. Download a file from the table above.
3. Open it in Packet Tracer. The `.pka` files include instructions and a completion check.

## Contact

- LinkedIn: [saminur-karim](https://www.linkedin.com/in/saminur-karim-46bb65306)
- Medium: [@karimsaminur123](https://medium.com/@karimsaminur123)
