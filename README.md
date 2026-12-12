# Campus Network Project (Cisco Packet Tracer)

A full 3-tier campus network built from scratch in Cisco Packet Tracer 9.0.1: redundant core and distribution layers, 7 VLANs, HSRP, OSPF, DHCP relay, inter-VLAN ACLs, NAT, and a wireless LAN controller.

![Topology](Screen%20Project/Screenshot%202026-12-12%20053208.png)

## Design

| Layer | Devices |
| --- | --- |
| Edge | 1 router (Cisco 2911), dual-homed to both cores |
| Core | CS1, CS2 (Layer 3 switches) |
| Distribution | DS1, DS2 (Layer 3 switches, HSRP) |
| Access | AS1 to AS4 |
| Wireless | 1 WLC and 2 lightweight APs |
| Servers | DHCP/DNS server (10.10.40.10) and an "internet" web server (8.8.8.8) |

## VLANs

| VLAN | Name | Subnet | Gateway (HSRP) | Active |
| --- | --- | --- | --- | --- |
| 10 | HR | 10.10.10.0/24 | 10.10.10.1 | DS1 |
| 20 | Accounts | 10.10.20.0/24 | 10.10.20.1 | DS2 |
| 30 | Student Affairs | 10.10.30.0/24 | 10.10.30.1 | DS1 |
| 40 | Data | 10.10.40.0/24 | 10.10.40.1 | DS2 |
| 50 | Wireless | 10.10.50.0/24 | 10.10.50.1 | DS2 |
| 60 | IT | 10.10.60.0/24 | 10.10.60.1 | DS1 |
| 100 | Management | 10.10.100.0/24 | 10.10.100.1 | DS1 |

## Features

- **HSRP v2** with preempt and split Active roles between DS1 and DS2, so load is shared and either switch can take over.
- **OSPF Area 0** over routed point-to-point /30 links, with loopback router IDs and equal-cost paths.
- **Default route** originated by the edge router (`default-information originate`).
- **Central DHCP** with relay (`ip helper-address`) on every VLAN.
- **Inter-VLAN ACLs**: HR, Accounts, Student Affairs and Wireless are isolated from each other. IT can reach every VLAN.
- **NAT/PAT overload** on the edge router.
- **Wireless**: WLC with 2 lightweight APs, WPA2-PSK SSID on VLAN 50.
- **802.1Q trunks** with native VLAN 100.

## Verification

**HSRP split roles**

![DS1 standby](Screen%20Project/Screenshot%202026-12-02%20141140.png)
![DS2 standby](Screen%20Project/Screenshot%202026-12-02%20141242.png)

**OSPF neighbors (CS1)**

![OSPF neighbors](Screen%20Project/Screenshot%202026-12-02%20141350.png)

**NAT translations**

![NAT](Screen%20Project/Screenshot%202026-12-02%20141715.png)

**ACLs (DS1)**

![ACLs](Screen%20Project/Screenshot%202026-12-02%20141837.png)

## Files

- `Campus_Network_Project.pkt`: the Packet Tracer project (open with Packet Tracer 9.0.1 or later).
- `Screen Project/`: screenshots of the topology and verification outputs.
- `CS1.txt`, `CS2.txt`: core switch configurations.
- `DS1.txt`, `DS2.txt`: distribution switch configurations (HSRP, SVIs, ACLs, DHCP relay).
- `AS1.txt` to `AS4.txt`: access switch configurations.
- `CAMP_Router.txt`: edge router configuration (OSPF default route, NAT).

## Author

Omar Abd-Elmonaem, junior network engineer.
