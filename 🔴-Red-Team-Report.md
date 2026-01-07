Scope and Objectives

The objective of this phase is to evaluate the security of the VLAN-based network by simulating common Layer 2 attacks in a controlled laboratory environment.

All attacks were executed within a single VLAN, demonstrating that VLANs provide logical segmentation but do not inherently protect against internal threats without additional security controls.

Test Environment

The attack simulations were performed on a lab setup replicating the configuration of VLAN 20 (Laboratorio).

Hosts involved:

Victim: Windows workstation

Attacker: Kali Linux

Server: Ubuntu Linux

All hosts were connected to the same VLAN and subnet, ensuring realistic Layer 2 attack conditions.

ARP Spoofing (Man-in-the-Middle)
Attack Description

ARP Spoofing exploits the lack of authentication in the Address Resolution Protocol (ARP).
The attacker sends forged ARP replies to poison the ARP caches of both the victim and the server, positioning itself as a Man-in-the-Middle.

Impact

Interception of unencrypted network traffic

Credential leakage when using clear-text protocols (e.g. FTP)

Stealthy attack with no service interruption

Tools Used

arpspoof

Wireshark

VLAN Hopping
Attack Description

VLAN hopping is a technique that allows an attacker to gain access to traffic belonging to VLANs other than the one they are connected to.

This attack exploits misconfigured switch ports and improper trunk or native VLAN settings.

Techniques Analyzed

Switch Spoofing (Dynamic Trunking Protocol abuse)

Double Tagging (IEEE 802.1Q frame manipulation)

Impact

Breakdown of VLAN isolation

Unauthorized access to inter-department traffic

Increased risk of lateral movement.

MAC Flooding
Attack Description

MAC Flooding targets the switch’s MAC adKey Findings

VLANs alone do not guarantee security

Layer 2 attacks are effective in poorly hardened networks

Internal threats must be considered in enterprise environmentsdress table by sending frames with spoofed source MAC addresses.

Once the table is saturated, the switch may enter a fail-open state and forward traffic to all ports.

Impact

Loss of selective forwarding

Exposure to passive traffic sniffing

Network performance degradation.

Conclusion

The Red Team phase demonstrates that VLAN-based segmentation must be reinforced with proper Layer 2 security mechanisms.

The next section describes the Blue Team countermeasures applied to mitigate the identified vulnerabilities.
