# local-network-mapping
# Network Mapping & Connectivity Analysis
### Course: The Bits and Bytes of Computer Networking

## 1. Project Overview
This project involves mapping a local area network (LAN) and verifying connectivity using command-line diagnostic tools. The objective is to demonstrate proficiency in identifying network configurations and troubleshooting connectivity issues within the TCP/IP suite.

---

## 2. Network Topology Diagram
The following diagram illustrates the Star Topology of the tested network environment.

<img width="1024" height="1024" alt="image" src="https://github.com/user-attachments/assets/4b0e4748-0fff-4489-a785-587318aefe85" />


## 3. Host Configuration Details
Using the `ipconfig` command on the host machine, the following Layer 3 details were identified:

| Parameter | Value |
| :--- | :--- |
| **IPv4 Address** | 172.20.7.233 |
| **Subnet Mask** | 255.255.254.0 |
| **Default Gateway** | 172.20.6.1 |

### Subnet Analysis
The mask **255.255.254.0** (/23 prefix) allows for 510 usable host addresses. This explains why the Host PC (`172.20.7.233`) can communicate with the Smartphone (`172.20.7.29`) despite the difference in the third octet.

---

## 4. Connectivity Testing (Ping Results)

### Test 1: Internal Node (Smartphone)
* **Target IP:** 172.20.7.29
* **Result:** Success (0% packet loss)
* **Latency:** Average 144ms
* **Observation:** Connectivity is established, though latency is higher than expected for a local network.

### Test 2: External/Remote Node
* **Target IP:** 172.10.6.178
* **Result:** Failed (100% packet loss / Request Timed Out)
* **Observation:** The target is outside the local subnet and may be blocking ICMP traffic.

---

## 5. Security & Firewall Analysis
To allow the host machine to be discoverable for testing, the following **Windows Defender Firewall** rule was verified:

* **Rule Name:** File and Printer Sharing (Echo Request - ICMPv4-In)
* **Profile:** Private
* **Status:** Enabled (Yes)

---

## 6. OSI Model Application
This assignment utilized the following layers of the OSI model:
* **Layer 1 (Physical):** Verified through hardware media states (e.g., Bluetooth "Media disconnected").
* **Layer 2 (Data Link):** Facilitated by MAC addressing within the LAN.
* **Layer 3 (Network):** Primary layer for IP addressing and ICMP (Ping) protocol.
* **Layer 4 (Transport):** Managed through Firewall filtering of protocols.

---

## 7. Conclusion
This project demonstrates how subnetting and firewall configurations directly impact network visibility. By analyzing the relationship between the host, gateway, and remote nodes, I have successfully mapped and diagnosed a standard network environment.
