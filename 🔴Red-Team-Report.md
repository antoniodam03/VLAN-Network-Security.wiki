# ⚔️ Phase 2: Red Team Operations
## VLAN Security Assessment & Attack Simulation

### 🎯 Scope and Objectives
The objective of this phase is to evaluate the security of the VLAN-based network by simulating common **Layer 2 attacks** in a controlled laboratory environment.

All attacks were executed within a single VLAN, demonstrating that VLANs provide logical segmentation but **do not inherently protect against internal threats** without additional security controls.

---

### 🧪 Test Environment
The attack simulations were performed on a lab setup replicating the configuration of **VLAN 20 (Laboratorio)**.
All hosts were connected to the same VLAN and subnet, ensuring realistic Layer 2 attack conditions.

| Role | OS / Device | Function |
| :--- | :--- | :--- |
| **Victim** | Windows Workstation | Target of the attacks |
| **Attacker** | Kali Linux | Penetration Testing Node |
| **Server** | Ubuntu Linux | FTP/HTTP Service Provider |

---

## ☠️ Attack Scenarios

### 1. ARP Spoofing (Man-in-the-Middle)
**Description:**
ARP Spoofing exploits the lack of authentication in the Address Resolution Protocol (ARP). The attacker sends forged ARP replies to poison the ARP caches of both the victim and the server, positioning itself as a **Man-in-the-Middle**.

**Impact:**
* 🔴 Interception of unencrypted network traffic.
* 🔴 Credential leakage when using clear-text protocols (e.g., FTP).
* 🔴 Stealthy attack with no immediate service interruption.

**Tools Used:**
* `arpspoof`
* `Wireshark` (for packet analysis)

### 2. VLAN Hopping
**Description:**
VLAN hopping is a technique that allows an attacker to gain access to traffic belonging to VLANs other than the one they are connected to. This attack exploits misconfigured switch ports and improper trunk or native VLAN settings.

**Techniques Analyzed:**
1.  **Switch Spoofing:** Dynamic Trunking Protocol (DTP) abuse.
2.  **Double Tagging:** IEEE 802.1Q frame manipulation.

**Impact:**
* 🔓 Breakdown of VLAN isolation.
* 🔓 Unauthorized access to inter-department traffic.
* 🔓 Increased risk of lateral movement.

### 3. MAC Flooding
**Description:**
MAC Flooding targets the switch’s MAC address table (CAM Table) by sending frames with spoofed source MAC addresses. Once the table is saturated, the switch may enter a **fail-open state** and forward traffic to all ports (acting like a hub).

**Impact:**
* 📉 Loss of selective forwarding.
* 👀 Exposure to passive traffic sniffing.
* 🐢 Network performance degradation.

---

## 🔑 Key Findings

> [!WARNING]
> **Critical Observations:**
> * **VLANs alone do not guarantee security:** Logical separation is easily bypassed if the switching infrastructure is not hardened.
> * **Layer 2 attacks are highly effective:** In a default configuration, local network attacks are trivial to execute.
> * **Internal threats are real:** Once inside the perimeter, an attacker has significant freedom of movement.

## 🏁 Conclusion
The Red Team phase demonstrates that VLAN-based segmentation must be reinforced with proper Layer 2 security mechanisms.
