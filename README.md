# Network Mapping and Connectivity Troubleshooting Report
### Course: The Bits and Bytes of Computer Networking

## 1. Project Overview
This project serves as a comprehensive technical case study into the fundamentals of **local area networking (LAN)** and the **TCP/IP protocol suite**. In a modern computing environment, understanding how data moves from a local host to a destination is critical for troubleshooting and security.

### Core Objectives:
* **Logical Mapping:** Translating physical hardware connections into a logical **Network Topology** (Star Topology) using visual tools.
* **Host Identification:** Utilizing the Command Line Interface (CLI) to extract critical network parameters such as IPv4 addresses, Subnet Masks, and Default Gateways.
* **Connectivity Validation:** Implementing the **ICMP (Internet Control Message Protocol)** via the `ping` command to test reachability across both internal and external network boundaries.
* **Performance & Latency Analysis:** Investigating the "round-trip time" of data packets to identify potential bottlenecks like wireless interference or hardware power-management states.
* **Security Configuration:** Analyzing how host-based firewalls (Windows Defender Firewall) manage inbound traffic to balance network visibility with system security.

By documenting these processes, this project demonstrates the ability to diagnose common networking issues, explain the flow of data through the **OSI Model**, and provide actionable insights into network performance.

---

## 2. Visualizing the Network (Topology)
In networking, a **Star Topology** means every device connects to one central "hub." In this environment, that hub is the **Wireless Router**.

![Network Mapping Diagram][(<img width="1024" height="1024" alt="image" src="https://github.com/user-attachments/assets/0515e53c-f463-4046-911c-8f92ad8d4290" />)

* **Host PC:** My computer, acting as the starting point for all tests.
* **Smartphone:** A local wireless device used to verify internal communication.
* **Default Gateway:** The router that acts as the "doorway" to the internet.
* **Remote PC:** A device outside my network used to test external connectivity.

---

## 3. Investigating the Host Configuration
To understand the network, I used the `ipconfig` command. This identifies the machine's "digital address" and the "manager" (the router).

| Component | Technical Value | Simple Explanation |
| :--- | :--- | :--- |
| **IPv4 Address** | 172.20.7.233 | My computer's specific name on this network. |
| **Subnet Mask** | 255.255.254.0 | Defines how many neighbors I can have (510 hosts). |
| **Default Gateway** | 172.20.6.1 | The IP address of my Router. |

## IPConfig Screenshot

<img width="588" height="238" alt="image" src="https://github.com/user-attachments/assets/1f5fc42f-b13f-47ca-a61c-9f06a81e1bcc" />


### Subnet Math Breakdown
The mask **255.255.254.0** (a /23 prefix) allows for a larger network than a standard home setup. It covers every IP address from `172.20.6.1` to `172.20.7.254`. This explains why my PC can talk to the smartphone even though their "third octet" numbers (6 and 7) are different.

---

## 4. Connectivity Testing with Ping
The `ping` command uses the **ICMP** protocol to check if another device is reachable.

### Test A: Local Smartphone (Success)
* **Target IP:** 172.20.7.29
* **Result:** Success (0% Packet Loss).
* **Analysis:** The devices are in the same subnet and can communicate freely.

## Successful Ping
<img width="652" height="213" alt="image" src="https://github.com/user-attachments/assets/3f9fcd0c-22af-4ccc-b09d-32c47ecd2683" />



### Test B: Remote PC 142 (Failure)
* **Target IP:** 172.10.6.178
* **Result:** Request Timed Out (100% Loss).
* **Analysis:** This device is on a different network. The failure suggests the remote device is offline or its firewall is blocking ICMP traffic.

## Failed Ping
<img width="683" height="180" alt="image" src="https://github.com/user-attachments/assets/5342d4e9-ec80-46fb-a2bc-6d25f78e88c8" />


---

## 5. Performance Troubleshooting: The 144ms Latency
During the ping test to the Smartphone, results showed an average latency of **144ms**. In a local network, this is high. Potential causes include:
1. **Wireless Interference:** Physical obstacles or other electronics slowing Wi-Fi signals.
2. **Power Saving Mode:** Smartphones often put Wi-Fi chips to sleep to save battery.
3. **Congestion:** Other devices using bandwidth for video or downloads.

---

## 6. Security and the Firewall
I verified my **Windows Defender Firewall** settings to ensure my PC was discoverable for troubleshooting.

* **Rule Name:** "File and Printer Sharing (Echo Request - ICMPv4-In)"
* **Status:** **Enabled**.
* **Logic:** This allows the machine to respond to Pings while maintaining security for other ports.

## Firewall Settings Screenshot

(.<img width="735" height="412" alt="image" src="https://github.com/user-attachments/assets/2963cb0a-d92d-4af2-8429-94790cf62cc6" />)

---

## 7. Deep Dive: The OSI Model in Action
This project exercised several layers of the OSI model:



* **Layer 1 (Physical):** My Wi-Fi signal and the physical network adapters.
* **Layer 2 (Data Link):** Finding the Router's hardware (MAC) address via ARP.
* **Layer 3 (Network):** Using **IP Addresses** and the **ICMP** protocol.
* **Layer 4 (Transport):** The **Firewall** filtering protocols and ports.

---

## 8. Final Conclusion
This project demonstrated that networking is a balance of correct addressing, gateway routing, and security rules. By mapping the topology and analyzing the data, I have successfully diagnosed the connectivity of this environment.
