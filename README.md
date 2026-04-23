# 🧪 Proxmox Dual-Network Lab Setup (Windows VM)

## 📌 Overview

This guide walks through setting up a **Windows virtual machine in Proxmox** with:

- 🌐 Internet access (for downloads, updates, agents like Wazuh)
- 🔒 An isolated lab network (for testing, detection engineering, etc.)
- 🧠 Clear separation between home network and lab environment

---

## 🎯 Goal

Create a VM with **two network interfaces (NICs):**

| Network | Purpose | IP Type |
|--------|--------|--------|
| vmbr0 | Internet / Home Network | DHCP (192.168.x.x) |
| vmbr2 | Lab / Isolated Network | Static (10.x.x.x) |

---

## 🧠 Concept (Simple)

Think of your VM like a computer with **two Ethernet cables**:

- One cable → Internet (vmbr0)
- One cable → Private lab (vmbr2)

The VM automatically chooses which one to use based on destination.

---

## 🧱 Step 1 — Create an Isolated Bridge (vmbr2)

### In Proxmox:

1. Go to:
   Node → Network

2. Click:
   Create → Linux Bridge

3. Configure:
   - Name: vmbr2
   - IPv4/CIDR: (leave blank)
   - Bridge ports: none

4. Click:
   Apply Configuration

---

## 🧱 Step 2 — Add Network Interfaces to VM

### Navigate to:
VM → Hardware

### 🌐 NIC 1 — Internet

Verify or configure:
Bridge: vmbr0  
Model: VirtIO (or E1000)

### 🔒 NIC 2 — Lab Network

1. Click:
   Add → Network Device

2. Configure:
Bridge: vmbr2  
Model: VirtIO  

---

## 🖥️ Step 3 — Configure Network in Windows

Open:
Control Panel → Network and Sharing Center → Change adapter settings

You should see:
- Ethernet
- Ethernet 2

---

## 🔍 Identify Each Adapter

Open Command Prompt:
ipconfig

- 192.168.x.x → Internet adapter  
- No IP or 10.x.x.x → Lab adapter  

---

## 🌐 Step 4 — Configure Internet Adapter

1. Right-click adapter → Properties  
2. Select Internet Protocol Version 4 (IPv4)  
3. Set:

Obtain IP address automatically  
Obtain DNS server address automatically  

---

## 🔒 Step 5 — Configure Lab Adapter

1. Right-click adapter → Properties → IPv4  
2. Set:

IP address: 10.20.30.10  
Subnet mask: 255.255.255.0  
Default gateway: (leave blank)  
DNS: (leave blank)  

---

## ⚠️ Critical Rule

Only ONE adapter should have a gateway

Internet adapter → YES  
Lab adapter → NO  

---

## 🧪 Step 6 — Test Connectivity

### Test Internet
ping 8.8.8.8  
ping google.com  

### Test Lab Network
ping 10.20.30.10  

---

## 🧠 How It Works

- Traffic to 10.20.30.x → uses lab adapter  
- Everything else → uses internet adapter  

---

## 🧱 Network Diagram

           INTERNET
               |
            vmbr0
               |
           [ VM ]
           /    \
     vmbr2      vmbr0
      |            |
  Lab VMs      Home Network

---

## 🔐 Isolation Explained

- Lab VMs only connect to vmbr2  
- They do NOT have internet  
- This VM connects to both networks intentionally  

---

## ⚠️ Security Considerations

- This VM bridges lab + internet  
- Be careful what you run  
- Disable internet NIC after setup if needed  

---

## 🧩 Common Issues

### No Internet
- Missing gateway or DNS  
- Fix: use DHCP  

### Cannot Ping VMs
- Windows Firewall blocking ICMP  
- Enable: File and Printer Sharing (Echo Request - ICMPv4-In)  

### VM Won’t Start on vmbr2
- Bridge not applied  
- Fix: Apply Configuration or reboot Proxmox  

---

## 🎯 Summary

- vmbr0 = internet  
- vmbr2 = isolated lab  
- 2 NICs = both networks at once  
- only one gateway = correct routing  

---

## 🚀 Next Steps

- Add Kali Linux (attacker VM)  
- Add Wazuh (logging/detection)  
- Add pfSense (network control)  

---

## 💡 Final Thought

This is a real-world lab foundation.

Keep it simple. Build it right. Expand later.
