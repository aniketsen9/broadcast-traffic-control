# 📡 Broadcast Traffic Control System

## 📌 Project Overview
This project controls excessive broadcast traffic in a network using Software Defined Networking (SDN). A POX controller monitors broadcast packets and limits them to prevent network congestion while allowing normal communication.

---

## ❗ Problem Statement
Excessive broadcast traffic (like ARP requests) can:
- Cause network congestion
- Reduce performance
- Increase unnecessary load on devices

This project aims to detect and control such traffic efficiently.

---

## 🎯 Objectives
- Detect broadcast packets in the network
- Limit excessive broadcast flooding
- Install selective forwarding rules for unicast traffic
- Evaluate network performance improvement

---

## 🛠️ Technologies Used
- Python  
- POX Controller  
- Mininet  
- OpenFlow 1.0  

---

## 🧠 How It Works
- Broadcast packets are identified using MAC: `ff:ff:ff:ff:ff:ff`
- Each host is allowed a fixed number of broadcasts (e.g., 10 per 10 seconds)
- If the limit is exceeded:
  - A drop rule is installed
  - Further broadcasts are blocked temporarily
- Unicast traffic is handled using selective forwarding

---

## 🏗️ Network Topology
    
**Description:**
- 1 Switch (s1)
- 4 Hosts (h1, h2, h3, h4)
- All hosts connected to a single switch
- Switch connected to POX Controller

---

## 🚀 How to Run the Project

### 🔧 Prerequisites
Make sure you have:
- Python 3 installed
- Mininet installed
- POX controller downloaded

---

### 📂 Step 1: Place Files
- Copy `broadcast_control.py` into the `pox/` directory  
- Keep `topology_broadcast.py` anywhere (e.g., home directory)

---

### ▶️ Step 2: Start POX Controller
Open **Terminal 1** and run:

```bash
cd ~/pox
python3 pox.py broadcast_control
```
---
### 🌐 Step 3: Run Mininet Topology

Open a new terminal and run:

```bash
sudo python3 topology_broadcast.py
```
---
### Step 4: Run pingall in Mininet

**Results:**
- 0% dropped (X/X received)
---
### 📡 Step 5: Test Normal Broadcast (Allowed)
In mininet, Run
```bash
mininet> h1 arping -c 5 -I h1-eth0 10.0.0.2
```
---
### ❌ Step 6: Test Excessive Broadcast (Blocked)
In mininet,Run
```bash
mininet> h2 arping -c 15 -I h2-eth0 10.0.0.2
```
---
### Step 7: Observe Controller Logs
Check POX terminal:
```bash
BCAST → allowed
BLOCKED → rate exceeded
UNICAST → selective forwarding
```
---
### 📊 Step 8: View Flow Rules (Optional)
In mininet,Run
```bash
mininet> sh ovs-ofctl dump-flows s1
```
---
### Step 9: Exit
```bash
mininet> exit
```
Then stop POX using:
```bash
Ctrl + C
```
---

---

## 📈 Performance Evaluation

- Before control:
  - High broadcast traffic
  - Network congestion

- After control:
  - Reduced broadcast packets
  - Improved throughput
  - Efficient packet forwarding

---

## ⚙️ Configuration Parameters

| Parameter                | Value |
|-------------------------|------|
| Broadcast Rate Limit    | 10 packets |
| Time Window            | 10 seconds |
| Block Duration         | 30 seconds |

---

## 🔍 Key Features

- Broadcast packet detection  
- Rate limiting mechanism  
- Dynamic flow rule installation  
- Temporary host blocking  
- Selective unicast forwarding  

---

## 🧠 Learning Outcomes

- Understanding of SDN concepts  
- Working with POX controller  
- Implementing OpenFlow rules  
- Network traffic analysis  

---

## 🔮 Future Scope

- Adaptive rate limiting  
- AI-based traffic analysis  
- Support for large-scale networks  

---

## 👨‍💻 Author

**Aniket Sen**  
Computer Science Engineering  

---

## ⭐ Acknowledgment

This project was developed as part of a Computer Networks course using SDN concepts.

---


