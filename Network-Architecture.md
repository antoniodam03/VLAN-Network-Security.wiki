<h1 data-start="362" data-end="397">🏗️ Network Architecture &amp; Design</h1>
<p data-start="399" data-end="688">The network is designed to segment traffic based on organizational departments in order to reduce broadcast domains and improve the overall security posture.<br data-start="556" data-end="559">
Logical separation is achieved through VLANs, allowing multiple isolated networks to coexist on the same physical infrastructure.</p>
<hr data-start="690" data-end="693">
<h2 data-start="695" data-end="724">VLAN Segmentation Strategy</h2>
<p data-start="726" data-end="928">The network uses <strong data-start="743" data-end="771">IEEE 802.1Q VLAN tagging</strong> to divide the physical infrastructure into four logical networks.<br data-start="837" data-end="840">
Each VLAN corresponds to a specific department and is mapped to a dedicated IPv4 subnet.</p>
| VLAN ID | Name              | Subnet (CIDR)    | Description          | Devices                           |
| :---:   | :---              | :---             | :---                 | :---                              |
| **10** | `Amministrazione` | `192.168.1.0/26` | Administrative Staff | PC0, PC1, PC2, PC5                |
| **20** | `Laboratorio`     | `192.168.1.64/26`| Laboratory Network   | Laptop0, Laptop1, Laptop2, Server |
| **30** | `AulaFormazione`  | `192.168.1.128/26`| Training / Classroom| PC3, PC4                          |
| **40** | `Servizi`         | `192.168.1.192/26`| Shared Resources    | Printer, Laptop3                  |
</div>
<p data-start="1591" data-end="1752">This segmentation ensures that each department operates within its own <strong data-start="1662" data-end="1682">broadcast domain</strong>, limiting unnecessary traffic and improving isolation between groups.</p>
<hr data-start="1754" data-end="1757">
<h2 data-start="1759" data-end="1790">Addressing Plan (Subnetting)</h2>
<p data-start="1792" data-end="1935">The base network <code data-start="1809" data-end="1825">192.168.1.0/24</code> (Class C) was subnetted using a <code data-start="1858" data-end="1863">/26</code> subnet mask (<code data-start="1877" data-end="1894">255.255.255.192</code>) to create <strong data-start="1906" data-end="1934">four equal-sized subnets</strong>.</p>
<p data-start="1937" data-end="1958">Each subnet provides:</p>
<ul data-start="1959" data-end="2051">
<li data-start="1959" data-end="1989">
<p data-start="1961" data-end="1989"><strong data-start="1961" data-end="1989">62 usable host addresses</strong></p>
</li>
<li data-start="1990" data-end="2019">
<p data-start="1992" data-end="2019">A dedicated network address</p>
</li>
<li data-start="2020" data-end="2051">
<p data-start="2022" data-end="2051">A dedicated broadcast address</p>
</li>
</ul>
<p data-start="2053" data-end="2193">Subnetting operates at <strong data-start="2076" data-end="2091">OSI Layer 3</strong>, while VLAN segmentation operates at <strong data-start="2129" data-end="2140">Layer 2</strong>, allowing clear separation between logical networks.</p>
<hr data-start="2195" data-end="2198">
<h2 data-start="2200" data-end="2227">Inter-VLAN Communication</h2>
<p data-start="2229" data-end="2445">By design, hosts belonging to different VLANs <strong data-start="2275" data-end="2306">cannot communicate directly</strong>.<br data-start="2307" data-end="2310">
Communication between VLANs requires <strong data-start="2347" data-end="2369">inter-VLAN routing</strong>, which must be performed by a Layer 3 device (router or multilayer switch).</p>
<p data-start="2447" data-end="2572">This behavior enforces isolation by default and ensures that traffic between VLANs can be explicitly controlled and filtered.</p>