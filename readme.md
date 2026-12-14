# Project 1: Zero Trust Lockdown Drill (`zero-trust-lab`)

> **Objective:** Demonstrate core cloud networking and security fundamentals on Oracle Cloud Infrastructure (OCI) using the Always Free tier: **Virtual Cloud Networks (VCN)**, **Subnetting**, **Default-Deny Ingress Firewalls**, and **Zero Trust Network Access (ZTNA)** via a Tailscale overlay tunnel.

---

## Wiki Navigation
- [1. Concept Overview](#1-concept-overview)
- [2. Architecture & Network Design](#2-architecture--network-design)
- [3. The Security Model (Before vs. After)](#3-the-security-model-before-vs-after)
- [4. Implementation Walkthrough](#4-implementation-walkthrough)
- [5. Verification & Visual Evidence](#5-verification--visual-evidence)
- [6. Operational Log & Lessons Learned](#6-operational-log--lessons-learned)

---

## 1. Concept Overview

In traditional cloud setups, administrators expose management ports (like SSH port `22`) directly to the public internet (`0.0.0.0/0`) and rely solely on passwords or SSH keys for protection. Under a **Zero Trust** architecture, the network assumes no implicit trust based on network location:

1. **Default-Deny Ingress:** Every inbound port is blocked at the cloud firewall level (`Security List`). If a port is not explicitly allowed, traffic is dropped.
2. **Outbound-Initiated Overlay Tunnel:** Instead of punching holes in the firewall for administrators to connect inbound, the server initiates an outbound encrypted connection to a coordination plane (Tailscale).
3. **Identity-Based Access:** Once on the private overlay network (tailnet), access is routed peer-to-peer over WireGuard using device identity, completely bypassing the public internet exposure surface.

---

## 2. Architecture & Network Design

### Resource Inventory

| Component | Configuration | Purpose |
| :--- | :--- | :--- |
| **Cloud Region** | South Africa Central (Johannesburg) - `AD-1` | Home region (required for Always Free resources) |
| **Compute Shape** | `VM.Standard.E2.1.Micro` (1 OCPU, 1 GB RAM) | Lightweight AMD x86_64 host for access drill |
| **Operating System** | Canonical Ubuntu 22.04.5 LTS | Standard cloud Linux instance |
| **Virtual Cloud Network** | `zero-trust-vcn` (`10.0.0.0/16`) | Isolated private network boundary |
| **Subnet** | `zero-trust-public-subnet` (`10.0.0.0/24`) | Hosts the VM with a public IPv4 for initial bootstrap |
| **Security List** | `Default Security List for zero-trust-vcn` | Enforces default-deny inbound traffic |
| **Overlay Network** | Tailscale (WireGuard-based mesh VPN) | Provides identity-based private access (`100.x.y.z` CGNAT range) |

### Traffic Flow

```text
[ Public Internet ]
        |
        +--> TCP Port 22 --> ❌ BLOCKED (Default-Deny Security List)
        |
[ Laptop (oabusa-pc) ] ===(Encrypted WireGuard Mesh)===> [ zero-trust-lab (100.x.y.z) ]
                                                              +--> SSH Port 22 (Allowed inside tailnet)
```

> **Why `E2.1.Micro` instead of ARM (`A1.Flex`)?**  
> The Johannesburg region contains only a single Availability Domain (`AD-1`), and Always Free `A1.Flex` ARM capacity was exhausted. Because this drill tests networking boundaries rather than CPU performance, the Always Free AMD Micro shape fulfills the requirement without cost.

---

## 3. The Security Model (Before vs. After)

| Layer | Initial State (Default OCI Wizard) | Hardened State (After Drill) |
| :--- | :--- | :--- |
| **Public IP SSH (`:22`)** | Allowed from `0.0.0.0/0` | ❌ Removed - Connection times out |
| **ICMP (Network Diagnostics)** | Allowed (Type 3, 4 + VCN internal Type 3) | Unchanged |
| **Tailscale Tunnel SSH** | N/A | ✅ Allowed via encrypted tailnet |
| **Exposure Surface** | Public internet can probe port 22 | Zero listening ports exposed publicly |

---

## 4. Implementation Walkthrough

### Step 1: Provision Network & Instance
- Created a dedicated VCN (`zero-trust-vcn` with `10.0.0.0/16`) rather than using the default VCN, isolating it from the `cloudops-vm`.
- Created `zero-trust-public-subnet` (`10.0.0.0/24`) with **Assign public IPv4 = Yes** so initial package installation and key setup could occur.
- Launched `zero-trust-lab` (`VM.Standard.E2.1.Micro`) with an SSH key pair and left Shielded/Confidential options disabled for standard compatibility.

### Step 2: Secure Local Key Permissions
OpenSSH rejects private keys with overly permissive file modes. Restricted the key to read-only by owner:
```bash
chmod 400 ~/zero-trust-lab/ssh-key-2026-12-14.key
```

### Step 3: Establish the Zero Trust Overlay (Before Closing Port 22)
Installed Tailscale on both the OCI VM and the local Ubuntu workstation:
```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```
Authenticated both machines to the same tailnet and verified peer-to-peer SSH connectivity using the tailnet IP while public access was still open, preventing accidental lockout.

### Step 4: Enforce Default-Deny
- Navigated to **Networking -> Virtual Cloud Networks -> `zero-trust-vcn` -> Security Lists -> Default Security List**.
- Deleted the Ingress Rule: **Source `0.0.0.0/0`, IP Protocol `TCP`, Destination Port `22`**.
- Left only the non-SSH ICMP diagnostic rules.

---

## 5. Verification & Visual Evidence

### 5.1 Tunnel SSH Succeeds (Control Plane & Data Plane Verified)
Connected from the local machine to the VM's `100.x` Tailscale address, confirming identity-based tunnel access works:

![SSH via Tailscale Tunnel Success](./01-ssh-via-tailscale-tunnel-success.jpeg)

### 5.2 Security List - Before Lockdown
Baseline capture showing the default `0.0.0.0/0` TCP port 22 rule present (3 total ingress rules):

![OCI Security List SSH Open Before Lockdown](./06-oci-security-list-ssh-open-before-lockdown.jpeg)

### 5.3 Security List - After Lockdown
Post-hardening capture showing the TCP port 22 rule removed; only 2 ICMP rules remain:

![OCI Security List No SSH Ingress](./03-oci-security-list-no-ssh-ingress.jpeg)

### 5.4 Public SSH Fails (Default-Deny Proven)
Attempting to SSH to the VM's public IPv4 on port 22 after removing the rule results in a timeout:

![SSH Public IP Timed Out After Lockdown](./02-ssh-public-ip-timed-out-after-lockdown.jpeg)

### 5.5 Tailscale Admin Console
Both the local workstation and `zero-trust-lab` show as **Connected** within the same tailnet:

![Tailscale Admin Both Machines Connected](./05-tailscale-admin-both-machines-connected.jpeg)

### 5.6 Instance Isolation Check
Confirmed both the new `zero-trust-lab` and the existing `cloudops-vm` are **Running** independently in the compartment:

![OCI Instances Zero Trust Lab and CloudOps](./04-oci-instances-zero-trust-lab-and-cloudops.jpeg)

---

## 6. Operational Log & Lessons Learned

For the chronological troubleshooting record, timestamps, and interview-ready incident notes, see the companion [`ticket-log.md`](./ticket-log.md).

### Key Takeaways
- **Concept over Vendor:** The pattern `VCN -> Subnet -> Security List -> Deny Inbound -> Overlay Connector` maps 1:1 to AWS (VPC / Security Group / Tailscale) and GCP (VPC / Firewall Rules / IAP).
- **Safe Change Order:** Always verify out-of-band management access (Tailscale) before revoking primary SSH ingress; otherwise the instance becomes unreachable without console recovery.
- **Cloud vs. Host Firewall:** OCI Security Lists govern traffic at the VCN boundary before it reaches the VM's OS; in containerised workloads (such as Project 2), Docker's `iptables` rules can bypass `ufw`, making VCN security lists essential.