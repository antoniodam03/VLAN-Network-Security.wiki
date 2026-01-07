# 🏗️ Network Architecture & Design

The network is designed to segment traffic based on organizational departments in order to reduce broadcast domains and improve the overall security posture.
Logical separation is achieved through VLANs, allowing multiple isolated networks to coexist on the same physical infrastructure.

---

## VLAN Segmentation Strategy

The network uses **IEEE 802.1Q VLAN tagging** to divide the physical infrastructure into four logical networks.
Each VLAN corresponds to a specific department and is mapped to a dedicated IPv4 subnet.

| VLAN ID | Name              | Subnet (CIDR)    | Description          | Devices                           |
| :---:   | :---              | :---             | :---                 | :---                              |
| **10** | `Amministrazione` | `192.168.1.0/26` | Administrative Staff | PC0, PC1, PC2, PC5                |
| **20** | `Laboratorio`     | `192.168.1.64/26`| Laboratory Network   | Laptop0, Laptop1, Laptop2, Server |
| **30** | `AulaFormazione`  | `192.168.1.128/26`| Training / Classroom| PC3, PC4                          |
| **40** | `Servizi`         | `192.168.1.192/26`| Shared Resources    | Printer, Laptop3                  |

This segmentation ensures that each department operates within its own **broadcast domain**, limiting unnecessary traffic and improving isolation between groups.

---

## Addressing Plan (Subnetting)

The base network `192.168.1.0/24` (Class C) was subnetted using a `/26` subnet mask (`255.255.255.192`) to create **four equal-sized subnets**.

Each subnet provides:
* **62 usable host addresses**
* A dedicated network address
* A dedicated broadcast address

Subnetting operates at **OSI Layer 3**, while VLAN segmentation operates at **Layer 2**, allowing clear separation between logical networks.

---

## Inter-VLAN Communication

By design, hosts belonging to different VLANs **cannot communicate directly**.
Communication between VLANs requires **inter-VLAN routing**, which must be performed by a Layer 3 device (router or multilayer switch).

This behavior enforces isolation by default and ensures that traffic between VLANs can be explicitly controlled and filtered.