# 🛡️ Phase 3: Blue Team Operations
## Network Hardening & Countermeasures

### 🎯 Scope and Objectives
This section documents the defensive configurations applied to secure the VLAN-based network against the Layer 2 attacks identified during the Red Team phase.

All countermeasures follow **Cisco IOS best practices** and are designed to strengthen switch security while preserving network functionality.

---

## 🔒 Implemented Security Controls

### 1. Port Security (MAC Flooding Mitigation)
**Description:**
Port Security is used to limit the number of MAC addresses that can be learned on a switch access port. This prevents an attacker from flooding the CAM table with fake addresses.

**⚙️ Configuration:**
```cisco
interface range FastEthernet 0/1 - 24
 switchport mode access
 switchport port-security
 switchport port-security maximum 1
 switchport port-security violation restrict
 switchport port-security mac-address sticky
✅ Effect:

Prevents MAC table exhaustion.

Blocks traffic from unauthorized MAC addresses immediately.

Mitigates MAC Flooding attacks completely.

2. Disable Dynamic Trunking Protocol (DTP)
Description: Dynamic trunk negotiation allows ports to automatically become trunk links. Attackers can abuse this to perform VLAN Hopping (Switch Spoofing). We force ports to stop negotiating.

⚙️ Configuration:

Cisco CLI

interface range FastEthernet 0/1 - 24
 switchport nonegotiate
✅ Effect:

Prevents unauthorized trunk formation.

Mitigates Switch Spoofing attacks.

Ensures access ports operate only in access mode.

3. Secure Native VLAN
Description: To mitigate Double-Tagging attacks, the Native VLAN is moved from the default (VLAN 1) to an unused VLAN ID (e.g., 999) that is not used for any user traffic.

⚙️ Configuration:

Cisco CLI

! Create the dummy VLAN
vlan 999
 name NativeVLAN_Blackhole

! Apply to trunk interfaces
interface GigabitEthernet 0/1
 switchport trunk native vlan 999
✅ Effect:

Reduces exposure to VLAN Hopping.

Removes un-tagged traffic from user data VLANs.

4. ARP Spoofing Countermeasures
Description: Standard ARP lacks authentication. To secure IP-to-MAC bindings, the following mechanisms are recommended.

🛡️ Recommended Controls:

Static ARP entries: For critical infrastructure (Gateways, Servers).

DHCP Snooping: Builds a trusted binding database.

Dynamic ARP Inspection (DAI): Validates ARP packets against the DHCP snooping database.

✅ Effect:

Prevents forged ARP replies.

Validates IP-to-MAC bindings in real-time.

Significantly reduces Man-in-the-Middle risks.

📋 Best Practices Checklist
[!TIP] General Hardening Guidelines:

✅ Disable unused ports: shutdown any port not in use.

✅ VLAN Assignment: Assign all unused ports to a "Parking VLAN" (unused ID).

✅ Native VLAN: Never use VLAN 1 for data or management.

✅ Least Privilege: Apply strict ACLs on SVIs (Switch Virtual Interfaces).

✅ Logging: Enable syslog to monitor security violations.

🏁 Conclusion
The Blue Team phase demonstrates how proper switch configuration significantly reduces the attack surface of VLAN-based networks.

By combining logical segmentation (VLANs) with active Layer 2 security controls, the network achieves a stronger security posture and improved resilience against internal threats.