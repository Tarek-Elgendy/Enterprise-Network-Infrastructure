Emy Cosmetics – Enterprise Network Infrastructure

1. Project Overview

This project presents the design and implementation of a secure enterprise network infrastructure for Emy Cosmetics, developed and simulated using Cisco Packet Tracer.

The project aims to provide reliable network connectivity, department segmentation, centralized network management, secure communication, and controlled access between different network segments.
### Network Topology Diagram

![Emy Cosmetics Network Topology](screenshots/network-topology.png)

2. Network Architecture

ISP → ASA Firewall → Edge Router → Core Switch → Access Switches

The infrastructure includes:

* Cisco ASA 5505 Firewall
* Cisco 2911 Edge Router
* Cisco 3560 Core Switch
* Cisco 2960 Access Switches
* Servers and end-user devices
* Wireless and CCTV network segments

3. VLAN Segmentation and IP Addressing

VLAN ID	Name / Purpose	Network
10	IT & SOC	192.168.10.0/24
20	Sales & Cashier	192.168.20.0/24
30	Servers	192.168.30.0/24
40	Management	192.168.40.0/24
50	Wi-Fi	192.168.50.0/24
60	CCTV	192.168.60.0/24
70	Web Services	192.168.70.0/24
998	Native VLAN	—
999	Parking VLAN	—

Status: Implemented and Tested

4. Routing and Switching

* Inter-VLAN Routing.
* Trunk links between Core and Access Switches.
* Native VLAN configuration.
* Allowed VLAN configuration.
* Core and Access Switch configuration.

Status: Implemented and Tested

5. Network Services

* DHCP configuration.
* DNS configuration.
* Centralized Syslog service.
* Web Server deployment.
* Internal server connectivity.

Status: Implemented and Tested

6. Network Security

* Port Security.
* DHCP Snooping.
* Dynamic ARP Inspection (DAI).
* Unused switch-port shutdown.
* Trunk port hardening.
* Native VLAN security.
* VLAN-based network isolation.

Status: Implemented and Tested

7. Access Control Lists (ACLs)

* Traffic filtering between network segments.
* Administrative access restrictions.
* Server access control.
* SSH access restrictions for authorized IT/SOC devices.

Status: Implemented and Tested

8. Secure Remote Administration

* SSH access to network devices.
* Local user authentication.
* VTY line protection.
* Access restrictions for authorized IT/SOC devices.

Status: Implemented and Tested

9. Firewall and NAT

* Cisco ASA 5505 Firewall.
* Inside and Outside interfaces.
* Security-level configuration.
* Static NAT for the Web Server.
* Dynamic PAT for selected internal networks.
* Firewall access-control configuration.

Status: Implemented and Tested

10. Network Monitoring and Logging

Centralized Syslog Server

Server IP Address: 192.168.30.10

Network devices were configured to send logging messages to the centralized Syslog Server. Log delivery was tested successfully.

Network Traffic Analysis (NTA):

Network Traffic Analysis (NTA) was implemented on the centralized logging server to monitor and analyze network traffic activity.

This provides better network visibility and supports traffic monitoring, analysis, and troubleshooting.

Status: Tested Successfully.

11. Quality of Service (QoS)

QoS was configured on the Core Switch to classify and prioritize selected network traffic.

The intended priority order is:

1. Syslog traffic.
2. IT/SOC management traffic.
3. CCTV traffic.
4. Voice and Video traffic.
5. File-transfer traffic.

Management traffic classification was verified.

12. Testing and Validation

Testing included:

* VLAN and trunk configuration.
* Inter-VLAN connectivity.
* DHCP operation.
* DNS and server connectivity.
* SSH remote administration.
* ACL traffic restrictions.
* Port Security.
* DHCP Snooping and Dynamic ARP Inspection.
* ASA firewall and NAT operation.
* Syslog message delivery.
* QoS policy configuration and management traffic classification.

13. Tools and Technologies

* Cisco Packet Tracer
* Cisco IOS
* Cisco ASA
* VLANs
* Inter-VLAN Routing
* DHCP and DNS
* ACLs
* SSH
* Port Security
* DHCP Snooping
* Dynamic ARP Inspection
* Syslog
* NAT and PAT
* Quality of Service (QoS)
* Network Traffic Analysis (NTA)

14. Project Status

The project implementation is complete within its defined scope.

Author

Emy Cosmetics – Enterprise Network Infrastructure Project
