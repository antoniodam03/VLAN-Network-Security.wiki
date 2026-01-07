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