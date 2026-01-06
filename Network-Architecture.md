# 🏗️ Network Architecture & Design

[cite_start]The network is designed to segment traffic based on departments to reduce broadcast domains and improve security posture[cite: 37, 42].

## VLAN Segmentation Strategy
[cite_start]We utilized **IEEE 802.1Q** tagging to divide the physical infrastructure into 4 logical networks[cite: 43].

| VLAN ID | Name | Subnet (CIDR) | Description | Devices |
| :--- | :--- | :--- | :--- | :--- |
| **10** | `Amministrazione` | `192.168.1.0/26` | Administrative Staff | [cite_start]PC0, PC1, PC2, PC5 [cite: 164] |
| **20** | `Laboratorio` | `192.168.1.64/26` | R&D and Servers | [cite_start]Laptop0-2, Server LAB [cite: 165] |
| **30** | `AulaFormazione` | `192.168.1.128/26` | Training/Classroom | [cite_start]PC3, PC4 [cite: 166] |
| **40** | `Servizi` | `192.168.1.192/26` | Shared Resources | [cite_start]Printer, Laptop3 [cite: 167] |

## Addressing Plan (Subnetting)
[cite_start]The base network `192.168.1.0/24` (Class C) was subnetted using a `/26` mask (255.255.255.192) to create 4 equal subnets[cite: 142].
* [cite_start]**Total Hosts per Subnet:** 62 usable hosts[cite: 143].
* [cite_start]**Routing:** Inter-VLAN routing is required for communication between different VLANs[cite: 74].

## Topology Diagram
Refer to the main repository `img` folder for the visual topology diagram.