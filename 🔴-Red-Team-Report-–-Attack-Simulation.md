Scope and Objectives

The goal of this phase is to evaluate the security of the VLAN-based network by simulating common Layer 2 attacks in a controlled laboratory environment.

All attacks were performed inside a single VLAN, demonstrating that VLANs provide logical separation but do not inherently prevent internal attacks if additional security controls are not applied.

Test Environment

The attack simulations were conducted using a dedicated lab that replicates the configuration of VLAN 20 (Laboratorio).

Hosts involved:

Victim: Windows workstation

Attacker: Kali Linux

Server: Ubuntu Linux

All hosts were connected to the same VLAN and subnet, ensuring realistic Layer 2 attack conditions.

1️⃣ ARP Spoofing (Man-in-the-Middle)
Attack Description

ARP Spoofing exploits the lack of authentication in the Address Resolution Protocol (ARP).
The attacker sends forged ARP replies to poison the ARP cache of both the victim and the server, positioning itself as a Man-in-the-Middle (MITM).

Attack Execution

IP forwarding enabled on the attacker

ARP spoofing performed in both directions (victim ↔ server)

Network traffic intercepted using packet sniffing tools

Impact

Interception of unencrypted traffic

Credential theft (FTP username and password)

No service disruption, making the attack stealthy

Tools Used

arpspoof

Wireshark