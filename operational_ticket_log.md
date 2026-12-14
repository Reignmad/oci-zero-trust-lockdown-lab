# Ticket Log - Zero Trust Lockdown Drill (`zero-trust-lab`)

**Goal:** Prove default-deny ingress with Zero Trust tunnel-only SSH access on Oracle Cloud.

---

## Environment
- **Cloud:** Oracle Cloud Infrastructure (South Africa Central / Johannesburg, AD-1)
- **VM:** `zero-trust-lab` - VM.Standard.E2.1.Micro (Always Free), Ubuntu 22.04.5 LTS
- **Network:** `zero-trust-vcn` (`10.0.0.0/16`), subnet `zero-trust-public-subnet` (`10.0.0.0/24`), public IPv4 assigned
- **Zero Trust Overlay:** Tailscale (VM + laptop on same tailnet)
- **SSH User:** `ubuntu`, key-based auth only

---

## Timeline / Changes

1. **Baseline (Before Lockdown)** - See `06-oci-security-list-ssh-open-before-lockdown.jpeg`:
   - Default Security List for `zero-trust-vcn` allowed inbound TCP port 22 from `0.0.0.0/0` (plus two ICMP rules).
2. **Overlay Setup:**
   - Installed Tailscale on the VM and laptop; authorized both on the same tailnet (`05-tailscale-admin-both-machines-connected.jpeg`).
3. **Pre-Lockdown Tunnel Verification:**
   - Verified SSH over Tailscale IP **before** touching firewall rules (`01-ssh-via-tailscale-tunnel-success.jpeg`):
   ```bash
   ssh -i ~/zero-trust-lab/ssh-key-2026-12-14.key ubuntu@<TAILSCALE_IP>
   ```
   - Connected to `ubuntu@zero-trust-lab` successfully.
4. **Hardening Action:**
   - Deleted the TCP port 22 ingress rule from the Default Security List (`03-oci-security-list-no-ssh-ingress.jpeg`). Only two ICMP rules remain.
5. **Verification (After Lockdown):**
   - Direct internet SSH:
   ```bash
   ssh -i ~/zero-trust-lab/ssh-key-2026-12-14.key ubuntu@<PUBLIC_IP>
   ```
   - Result: `Connection timed out` (`02-ssh-public-ip-timed-out-after-lockdown.jpeg`).
   - Tunnel SSH: `ssh -i ... ubuntu@<TAILSCALE_IP>` continues to connect successfully.
6. **Isolation Check:**
   - Confirmed `cloudops-vm` remained unaffected and running (`04-oci-instances-zero-trust-lab-and-cloudops.jpeg`).

---

## Outcome
- ✅ Direct inbound internet access to SSH fails.
- ✅ SSH works exclusively through the Tailscale Zero Trust tunnel.
- ✅ Default-deny inbound firewall proven on OCI.

---

## Lessons / Gotchas
- **Capacity:** A1.Flex ARM instances had no capacity in Johannesburg (single AD). Used E2.1.Micro (Always Free), which is sufficient for this drill.
- **SSH Key Permissions:** Private key must be `chmod 400` or SSH rejects it.
- **Lockout Prevention:** Verify tunnel SSH works *before* deleting port 22.
- **OCI Firewall Layers:** Security List controls VCN traffic; Docker/ufw rules can bypass host firewall, so VCN Security List is the authoritative boundary here.