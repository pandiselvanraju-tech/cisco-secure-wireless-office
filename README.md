# Secure Wireless & Cloud-Connected Office Network

A simulated corporate network built in **Cisco Packet Tracer** featuring wired/wireless segmentation, **WPA2-PSK Wi-Fi security**, **Layer 2 Switch Port Security**, **Router-based DHCP**, **NAT Overload (PAT)**, **Extended ACLs**, and external **DNS, HTTP, and FTP** server operations.

---

## Network Topology

![Network Topology](topology.png)

---

## Architecture & Technologies Used

* **Segmented Office & Guest Architecture:** Separates internal corporate workstations (`192.168.10.0/24`) from wireless guest devices (`192.168.20.0/24`) through a centralized `CORE-ROUTER`.
* **Wireless LAN (WPA2-PSK):** Configures `Access Point0` with SSID `Techcorp-GUEST` and **WPA2-PSK** authentication so `Smartphone` and `Tablet` connect over encrypted Wi-Fi.
* **Layer 2 Port Security (`Sticky MAC`):** Locks `SWITCH-STAFF` access ports (`Fa0/1–2`) to the authorized MAC addresses of `PC ADMIN` and `Laptop HR`, automatically shutting down ports if an unauthorized device connects.
* **Router-Based DHCP:** Configures separate DHCP pools (`STAFF_POOL` and `GUEST_POOL`) on `CORE-ROUTER` to dynamically assign IP addresses, default gateways, and DNS server (`8.8.8.8`).
* **NAT Overload (PAT):** Translates internal private IPv4 subnets (`192.168.10.0/24` & `192.168.20.0/24`) onto `CORE-ROUTER`'s public WAN IP (`203.0.113.1`) to reach external services.
* **Extended Access Control Lists (ACLs):** Blocks Guest Wi-Fi devices (`192.168.20.0/24`) from accessing the internal Staff LAN (`192.168.10.0/24`) while permitting external web browsing.
* **External DNS, HTTP & FTP Services:** Simulates an ISP/Cloud server (`8.8.8.8`) resolving `://techcorp.com`, hosting a web portal, and serving files via authenticated **FTP**.

---

## IP Addressing Table

| Device / Interface | Subnet / Network | IP Address | Subnet Mask | Default Gateway | Role / Feature |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **ISP SERVER** (`Fa0`) | `8.8.8.0/24` | `8.8.8.8` | `255.255.255.0` | `8.8.8.1` | DNS, HTTP & FTP Server |
| **ISP ROUTER** (`Gig0/1`) | `8.8.8.0/24` | `8.8.8.1` | `255.255.255.0` | — | ISP Gateway |
| **ISP ROUTER** (`Gig0/0`) | `203.0.113.0/30` | `203.0.113.2` | `255.255.255.252` | — | WAN Link |
| **CORE ROUTER** (`Gig0/0`) | `203.0.113.0/30` | `203.0.113.1` | `255.255.255.252` | — | WAN / PAT Outside Interface |
| **CORE ROUTER** (`Gig0/1`) | `192.168.10.0/24` | `192.168.10.1` | `255.255.255.0` | — | Staff LAN Gateway (DHCP) |
| **CORE ROUTER** (`Gig0/2`) | `192.168.20.0/24` | `192.168.20.1` | `255.255.255.0` | — | Guest Wi-Fi Gateway (DHCP + ACL) |
| **PC ADMIN** | `192.168.10.0/24` | `DHCP` | `255.255.255.0` | `192.168.10.1` | Staff Workstation (Port Security + FTP Client) |
| **Laptop HR** | `192.168.10.0/24` | `DHCP` | `255.255.255.0` | `192.168.10.1` | Staff Laptop (Port Security) |
| **Smartphone / Tablet** | `192.168.20.0/24` | `DHCP` | `255.255.255.0` | `192.168.20.1` | Guest Wi-Fi Clients (WPA2-PSK) |

---

## Verification & Testing

1. **Dynamic IP & DNS Allocation:** Verified all wired (`PC ADMIN`, `Laptop HR`) and wireless (`Smartphone`, `Tablet`) clients receive valid DHCP leases and DNS (`8.8.8.8`).
2. **External Web Access (`HTTP + DNS`):** Verified both Staff and Guest devices resolve `http://://techcorp.com` via DNS and load the hosted webpage through PAT.
3. **Authenticated File Transfer (`FTP`):** Connected from `PC ADMIN` (`ftp 8.8.8.8`) to `ISP SERVER` and downloaded system image files (`get c2960-lanbase-mz.122-25.FX.bin`) across NAT/PAT.
4. **Guest Network Isolation (`ACL 110`):** Verified traffic from `192.168.20.0/24` to `192.168.10.0/24` is dropped at `CORE-ROUTER`.
5. **Switch Port Security:** Verified learned Sticky MAC addresses on `SWITCH-STAFF` via `show port-security interface fa0/1`.
