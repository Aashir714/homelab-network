# 🧩 Homelab Network

A documentation project for my personal home lab setup — built to practice enterprise-style networking, VLAN segmentation, monitoring, and automation.

---

## 🌐 Overview
This homelab is designed to simulate a small enterprise network environment.  
It’s a hands-on space for learning VLAN configuration, SNMP-based monitoring, and basic network automation using PowerShell and Python.

**Goals:**
- Strengthen practical networking knowledge for CCNA-level concepts  
- Experiment with automation and monitoring tools used in enterprise settings  
- Build repeatable documentation similar to what’s used in IT operations

---

## 🖥️ Hardware & Equipment
| Device | Purpose | Notes |
|---------|----------|-------|
| Beelink EQ14 Mini PC | Primary lab host (Ubuntu Server / Windows) | Runs LibreNMS, network tools |
| TP-Link SG108E | Managed switch | VLAN & trunk testing |
| Frontier ONT | Fiber connection | WAN access |
| Eero Mesh Router | Routing and wireless access | VLAN passthrough setup |
| Misc Patch Cables | Connectivity | Cat6/Cat8 tested |

---

## 🧱 Network Design
### VLAN Layout
| VLAN | Purpose | Subnet |
|------|----------|--------|
| 10 | Management | 192.168.10.0/24 |
| 20 | Media Devices | 192.168.20.0/24 |
| 30 | Guest Network | 192.168.30.0/24 |

Each VLAN is tagged on the trunk port between the managed switch and router.  
Access ports are assigned for devices in specific VLANs.

---

## 🧠 Monitoring & Automation
**Tools Used:**
- **LibreNMS** – SNMP-based monitoring and uptime tracking  
- **PowerShell / Python Scripts** – Device pings, logging uptime, exporting results  
- **Wireshark** – Packet inspection for VLAN tagging verification  

**Example Automation:**
```powershell
# ping_log.ps1
$devices = @("192.168.10.1", "192.168.10.5")
foreach ($ip in $devices) {
    $result = Test-Connection -ComputerName $ip -Count 1 -Quiet
    "$ip,$result,$(Get-Date)" | Out-File "ping_log.csv" -Append
}
