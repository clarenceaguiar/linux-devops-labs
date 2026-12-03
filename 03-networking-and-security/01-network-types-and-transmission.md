# Network Types, Data Transmission & Performance Metrics

Foundational networking concepts covering network topologies by geographic scale, data transmission units/modes, and the distinction between theoretical bandwidth and actual throughput.

---

## 1. Network Types by Scale & Scope

| Network Type | Full Name | Geographic Scope | Typical Use Case & Technologies |
| :--- | :--- | :--- | :--- |
| **PAN** | Personal Area Network | ~1-10 meters (individual workspace) | Connecting personal devices via Bluetooth, USB, or NFC (headsets, smartphones, laptops) |
| **LAN** | Local Area Network | Single room, home, office, or building | High-speed internal connectivity owned by a single organization via Ethernet (`802.3`) and Wi-Fi (`802.11`) |
| **WLAN** | Wireless Local Area Network | Local building or campus area | Wireless extension of a LAN using Access Points (APs) and radio frequencies (`2.4 GHz`, `5 GHz`, `6 GHz`) |
| **MAN** | Metropolitan Area Network | City or multi-building university/corporate campus | Interconnecting multiple LANs across a city using high-capacity fiber-optic backbones |
| **WAN** | Wide Area Network | Regional, national, or global distances | Connecting geographically dispersed LANs over ISP infrastructure, MPLS, VPNs, or submarine cables (e.g., the Internet) |

* **Peer-to-Peer (P2P) vs. Client-Server:** In **P2P**, devices act simultaneously as clients and servers without centralized administration (simple, low cost, harder to secure/scale). In **Client-Server**, dedicated servers provide centralized resources, authentication, and backups to client endpoints.

---

## 2. Data Transmission Fundamentals

* **Bits vs. Bytes:** Network transmission speeds are measured in **bits per second (`bps`)**, whereas file sizes and storage are measured in **Bytes (`B`, where `1 Byte = 8 bits`)**.
* **Packetization:** Data is segmented into small chunks (**packets/frames**) containing headers (source/destination addresses, sequencing) and payload, allowing multiple communications to share the same physical medium efficiently.
* **Transmission Media:**
  * **Copper Cables (Twisted Pair / Coaxial):** Transmit data as electrical pulses; susceptible to electromagnetic interference (EMI) and distance attenuation (~100m limit for standard Ethernet).
  * **Fiber-Optic Cables:** Transmit data as pulses of light; immune to EMI, ultra-low latency, and supports long-distance high-bandwidth links.
  * **Wireless (RF):** Transmits data via electromagnetic waves; convenient mobility, shared medium subject to interference and signal degradation.
* **Duplex & Traffic Modes:**
  * **Simplex:** Unidirectional communication (e.g., broadcast radio/TV).
  * **Half-Duplex:** Bidirectional, one direction at a time (e.g., walkie-talkies, legacy hubs).
  * **Full-Duplex:** Simultaneous bidirectional transmission (e.g., modern switched Ethernet).

---

## 3. Bandwidth vs. Throughput

| Metric | Definition | Key Characteristics |
| :--- | :--- | :--- |
| **Bandwidth** | Maximum theoretical capacity of a communication link to transmit data over a given time (`Mbps`, `Gbps`). | Fixed physical/configured ceiling of the medium or ISP plan (analogous to the number of lanes on a highway). |
| **Throughput** | Actual measured volume of data successfully transferred across the link over a given time. | Always **equal to or less than bandwidth**; impacted by latency, packet loss, network congestion, protocol overhead, and server processing speed. |
| **Goodput** | Usable application-level data delivered per unit of time, excluding protocol headers and retransmitted packets. | Represents the real user experience (e.g., actual file download speed seen in a browser or `curl`). |
