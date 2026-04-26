# Enterprise VLAN Segmentation & Security Lab

## Overview

This project demonstrates a small enterprise network implementing VLAN segmentation, inter-VLAN routing, and layered security controls using Cisco Packet Tracer.

The design focuses on network isolation, controlled access, and secure management.

---

## 🗺️ Topology

![Network Topology](images/topology.png)

---

## VLAN Design

| VLAN | Purpose       |
| ---- | ------------- |
| 10   | Admin         |
| 20   | Staff (wired) |
| 30   | Guest WiFi    |
| 40   | Staff WiFi    |
| 50   | Printers      |
| 60   | Voice         |
| 99   | Management    |
| 100  | Native        |

## IP Addressing

| VLAN | Subnet          | Gateway      |
| ---- | --------------- | ------------ |
| 10   | 192.168.10.0/24 | 192.168.10.1 |
| 20   | 192.168.20.0/24 | 192.168.20.1 |
| 30   | 192.168.30.0/24 | 192.168.30.1 |
| 40   | 192.168.40.0/24 | 192.168.40.1 |
| 50   | 192.168.50.0/24 | 192.168.50.1 |
| 60   | 192.168.60.0/24 | 192.168.60.1 |
| 99   | 192.168.99.0/24 | 192.168.99.1 |

---

## 🔐 Security Implementation

### VLAN Segmentation

Traffic is separated by function and trust level using dedicated VLANs.

---

### Access Control Lists (ACLs)

Extended ACLs are applied to enforce inter-VLAN security:

- Guest VLAN is fully isolated from internal networks
- Staff networks are restricted from Admin, Voice, and Management VLANs
- Management VLAN is accessible only from Admin VLAN

---

### Management Protection

A dedicated ACL protects network devices by restricting access to the Management VLAN.

---

### Secure Remote Access (SSH)

- SSH configured on network devices
- Telnet disabled
- Local authentication enabled

---

### Switch Port Hardening

- Unused switch ports are administratively disabled
- Reduces risk of unauthorized physical access

This reduces the attack surface and aligns with enterprise hardening practices.

---

## 🧪 Verification

### Allowed

- Admin → Management VLAN
  ![Admin to Mgmt VLAN](images/admin_access_mgmt.png)
- Staff → Printers
- ![Staff VLAN to printers](images/staff_printers_success.png)

### Blocked

- Guest WiFi → Internal VLANs
  ![Guest WiFi blocked to internal VLANs](images/guestwifi_isolation.png)
- Staff → Management VLAN
  ![Staff to Mgmt VLAN](images/staff_block_mgmt.png)
- Staff WiFi → Admin VLAN
  ![Staff VLAN blocked to Admin VLAN](images/staffwifi_block_admin_allow_printers.png)

---

## 🔎 Validation

ACL Verification

ACL behavior was verified through real traffic testing and DHCP troubleshooting.

![ACL counters](images/acl_counters.png)

---

## Key Takeaways

- Implemented VLAN-based network segmentation
- Applied ACLs for controlled inter-VLAN communication
- Secured management plane using SSH and dedicated VLAN
- Practiced troubleshooting (DHCP behavior under ACL filtering)

---

## 🚀 Future Improvements

- Add DHCP server separation
- Implement NAT and internet edge
- Introduce monitoring/logging
