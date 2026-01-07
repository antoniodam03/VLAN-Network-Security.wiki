# 🛡️ Blue Team Report

## 🛡️ Phase 3: Blue Team Operations

### Network Hardening & Countermeasures

### 🎯 Scope and Objectives

[cite_start]The objective of this phase is to mitigate the vulnerabilities identified during the Red Team assessment by implementing **Layer 2 security controls** on the switching infrastructure[cite: 381, 407].
[cite_start]All countermeasures follow Cisco IOS best practices and are designed to strengthen the network posture without disrupting legitimate traffic flow[cite: 407].

---

### 🔒 Implemented Security Controls

#### 1. Port Security (MAC Flooding Mitigation)

**Description:** Port Security limits the number of MAC addresses allowed on an access port. [cite_start]This prevents an attacker from flooding the switch with fake source addresses to saturate the CAM table[cite: 398, 626].

**⚙️ Configuration Applied:**
```cisco
switchport port-security
switchport port-security maximum 1
switchport port-security violation restrict
switchport port-security mac-address sticky 
```

✅ Effect:


Prevents CAM Table Exhaustion: The switch stops learning new MACs once the limit is reached.

Blocks Unauthorized Devices: Only the legitimate host is allowed connectivity.


Logging: The restrict violation mode logs security attempts without shutting down the port.

2. DTP Disabling (VLAN Hopping Mitigation)
Description: Attackers can abuse the Dynamic Trunking Protocol (DTP) to negotiate a trunk link with a switch (Switch Spoofing). Disabling negotiation ensures access ports remain access ports.


⚙️ Configuration Applied:

```Cisco CLI

switchport mode access
switchport nonegotiate

```

✅ Effect:


Prevents Switch Spoofing: An attacker cannot force a trunk link creation.

Enforces Port Roles: Ensures strict separation between user ports and uplink ports.

3. Secure Native VLAN

Description: To mitigate Double Tagging attacks, the Native VLAN is moved from the default (VLAN 1) to an unused VLAN ID (e.g., 999) that carries no user traffic.


⚙️ Configuration Applied:

```cisco

vlan 999
name NativeVLAN_Blackhole
!
interface GigabitEthernet 0/1
 switchport trunk native vlan 999
```


✅ Effect:


Mitigates Double Tagging: Frames tagged for the native VLAN are dropped or isolated.

Traffic Isolation: Removes untagged traffic from sensitive data VLANs.

4. ARP Security Controls

Description: To prevent Man-in-the-Middle attacks via ARP Spoofing, IP-to-MAC bindings must be validated.

🛡️ Techniques Analyzed:


Static ARP Entries: Manually binding critical hosts (Gateways/Servers) to their MAC addresses.



Dynamic ARP Inspection (DAI): Validates ARP packets against a trusted DHCP snooping database.

✅ Effect:

Prevents Cache Poisoning: Forged ARP replies are dropped by the switch/host.

Secures Critical Paths: Protects communication with the Gateway.

📋 Best Practices Checklist
[!TIP] Hardening Guidelines Applied: * Disable Unused Ports: Administratively shutdown any interface not in use.

VLAN Segmentation: Ensure every user port is assigned to a specific VLAN (never VLAN 1). * Least Privilege: Restrict management access (SSH/Telnet) to specific Admin VLANs.

🏁 Conclusion
The Blue Team phase demonstrates that VLANs alone are insufficient for security. By combining logical segmentation with active Layer 2 hardening (Port Security, Native VLAN tagging, DTP disabling), the network achieves a robust defense against internal threats.