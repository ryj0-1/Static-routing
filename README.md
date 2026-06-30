# Static-routing

# Cisco L3 Static Routing & Inter-Network Connectivity Lab

## 📝 Project Overview
This project demonstrates the implementation of static routing across a multi-router topology utilizing three Cisco routers equipped with HWIC-2T serial modules[cite: 6]. The primary objective of this lab was to establish full end-to-end connectivity between a client infrastructure and key network services (DNS and WWW servers for the `ryjo.pl` domain) hosted across separate subnets[cite: 6]. Additionally, the lab evaluates two distinct methods of defining static routes: via Next-Hop IP and via Exit Interface[cite: 6].

---

## 🗺️ Network Addressing Scheme & Topology
The topology combines Serial WAN links with DCE clock rate configurations and local area networks (LANs) built on GigabitEthernet interfaces[cite: 6].

*   **LAN Subnet 1 (Client Network):** `192.168.1.0/24` (Gateway: `192.168.1.1`)[cite: 6]
*   **LAN Subnet 2 (WWW Server):** `172.16.10.0/24` (Gateway: `172.16.10.2`)[cite: 6]
*   **LAN Subnet 3 (DNS Server):** `10.0.0.0/24` (Server IP: `10.0.0.2`)[cite: 6]
*   **WAN Link R1-R2:** `83.84.85.0/30`[cite: 6]
*   **WAN Link R2-R3:** `100.100.100.0/30`[cite: 6]

---

## 🛠️ Device Configuration

### 1. Interface Initialization (R1 Example)
Setting up the DCE clock rate on the serial interface and assigning IP addressing[cite: 6]:

```text
Router# configure terminal
Router(config)# hostname R1
R1(config)# interface serial 0/1/0
R1(config-if)# clock rate 64000
R1(config-if)# ip address 83.84.85.1 255.255.255.252
R1(config-if)# no shutdown
R1(config-if)# exit

R1(config)# interface gigabitEthernet 0/0
R1(config-if)# ip address 192.168.1.1 255.255.255.0
R1(config-if)# no shutdown
```[cite: 6]

### 2. Device Hardening (Security Best Practices)
To ensure infrastructure security, access to the privileged mode on all routers has been secured using a strong, hashed enable secret password[cite: 5]:

```text
R1(config)# enable secret YourStrongHashedPassword Here
```[cite: 5]

---

## 🔀 Static Routing Implementation

### Method A: Next-Hop IP Routing
In the initial phase, static routes were defined by explicitly pointing to the next-hop IP address of the adjacent router[cite: 6]. Configuring asymmetric return paths on remote routers was critical to allow successful bi-directional ICMP (ping) traffic exchange[cite: 6].

**R1 Configuration (Defining remote networks via R2):**
```text
R1(config)# ip route 172.16.10.0 255.255.255.0 83.84.85.2
R1(config)# ip route 100.100.100.0 255.255.255.252 83.84.85.2
R1(config)# ip route 10.0.0.0 255.255.255.0 83.84.85.2
```[cite: 6]

**Routing Table Verification on R1 (`show ip route`):**
```text
S     172.16.10.0/24 [1/0] via 83.84.85.2
C     192.168.1.0/24 is directly connected, GigabitEthernet0/0
```[cite: 6]

**Return Path Configuration (R2 & R3):**
```text
R2(config)# ip route 192.168.1.0 255.255.255.0 83.84.85.1
R2(config)# ip route 10.0.0.0 255.255.255.0 100.100.100.2

R3(config)# ip route 172.16.10.0 255.255.255.0 100.100.100.1
R3(config)# ip route 83.84.85.0 255.255.255.0 100.100.100.1
R3(config)# ip route 192.168.1.0 255.255.255.0 100.100.100.1
```[cite: 6]

### Method B: Exit Interface Routing
An alternative routing method was tested by removing the next-hop IP addresses and forcing the router to forward traffic directly out of its local physical interface[cite: 6].

```text
R1(config)# no ip route 172.16.10.0 255.255.255.0 83.84.85.2
R1(config)# ip route 172.16.10.0 255.255.255.0 serial 0/1/0
```[cite: 6]

---

## 🌐 Application Layer Services Configuration (DNS & WWW)
To simulate a production corporate environment, functional network services were deployed at the edge of the topology[cite: 6]:
1.  **DNS Server (`10.0.0.2`):** Enabled the DNS service and configured a forward lookup zone with an A Record: `ryjo.pl -> 10.0.0.2`[cite: 6].
2.  **Client Endpoint:** Configured the host to point to the authorized DNS server IP[cite: 6].
3.  **Verification:** The client endpoint within the `192.168.1.0/24` subnet successfully resolved the domain name and rendered the `ryjo.pl` website via the web browser simulation[cite: 6].

---

## 🚀 How to Run the Lab
1. Download the `.pkt` (Cisco Packet Tracer) file from this repository.
2. Open the file in Cisco Packet Tracer (v8.0 or higher recommended).
3. Verify the routing tables using the `show ip route` command or use the Packet Tracer Simulation mode to inspect ICMP and DNS packet traversal across the network[cite: 6].
