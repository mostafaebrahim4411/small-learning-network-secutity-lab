# small-learning-network-secutity-lab
I’m excited to share a practical lab project I recently completed, focusing on network security policies and traffic control using a FortiGate Next-Generation Firewall (NGWF) integrated with Cisco Switches!

The main objective was to simulate a real-world enterprise environment, strictly controlling internet access based on user roles, custom time schedules, and MAC address filtering.

🔑 Key Implementations & Configurations:
1️⃣ Network Infrastructure & VLAN Segmentation
Designed and configured the core architecture using a Core Multilayer Switch and Access Switches.

Partitioned the network into 3 isolated VLANs:

VLAN 10: Internal Users

VLAN 20: Guests

VLAN 30: Managers

2️⃣ Core Routing & DHCP Services
Configured Inter-VLAN Routing and SVI interfaces on the Core Switch.

Set up DHCP Pools for automated IP distribution across all VLANs.

Configured Static Routes on the FortiGate (Default route pointing to ISP/Internet and summary routes pointing back to internal subnets).

3️⃣ FortiGate System & Interface Setup
Connected FortiGate WAN interface (port1) to the Internet and LAN interface (port2) to the Core Switch.

Configured System Time Zone and DNS settings to ensure accurate schedule execution and domain resolution.

4️⃣ Security Policies & Time Schedules (Core Task)
Created dedicated Address Objects for each VLAN network.

Applied strict IPv4 Security Policies bound to specific Time Schedules:

🧑‍💻 Users (VLAN 10): Internet access allowed only from 8:00 AM to 5:00 PM.

👤 Guests (VLAN 20): Internet access allowed only from 10:00 AM to 5:00 PM.

👔 Managers (VLAN 30): Internet access set to Always available.

5️⃣ MAC Filtering & Policy Ordering
Implemented a specific rule to Deny host PC-1 from accessing the internet based on its MAC Address.

Properly arranged the Policy Order (Top-Down evaluation) to avoid policy conflicts and ensure precise enforcement.

6️⃣ Verification & CLI Monitoring
Verified end-to-end connectivity using ICMP (ping).

Monitored live traffic using the FortiGate CLI Console (diagnose sniffer packet / policy execution) to confirm traffic flow and rule enforcement in real time.

Building and troubleshooting labs hands-on is always the best way to solidify network security concepts and master real-world firewall behavior. Looking forward to the next challenge! 💡💻

#CyberSecurity #NetworkSecurity #Fortinet #FortiGate #Cisco #Firewall #RoutingAndSwitching #EVENG #Networking #InformationSecurity
