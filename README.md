# Lab 4: Dynamic NAT and PAT with Minimum Public IP Wastage

## Objective
1. Configure all interfaces as per the networks in the topology.
2. Document the approach taken.
3. Perform **Dynamic NAT (DNAT)** on the **Red box** and **PAT** on the **Green box**, choosing the public IP addresses with **minimum host wastage** (subnetting).

---

## Topology

<img width="598" height="474" alt="WhatsApp Image 2026-11-27 at 11 16 07 AM" src="https://github.com/user-attachments/assets/fd77490d-6e81-4c1d-985a-6b24d66d0aa5" />

## How I approached this lab

1. **Read the objective** and identified the three jobs: addressing, NAT, and public IP planning.
2. **Counted the public IPs needed.** Private IPs can't go on the internet, so only the following need public addresses:
   - EDGE to ISP link: **2** (one on each router)
   - DNAT pool for the Red box (2 devices): **2**
   - PAT for the Green box (all devices share one IP): **1**
   - Total = **5 public addresses**
3. **Subnetted for minimum wastage.** The smallest block that holds 5 usable hosts is a **/29** (2^3 - 2 = 6 usable). A /30 only gives 2 and a /28 gives 14, so /29 wastes the least: **1 spare address**.
4. **Assigned the addresses** (table below) and configured interfaces.
5. **Added default routes**: internal devices point to EDGE, and EDGE points to the ISP.
6. **Configured NAT on EDGE**: a pool for the Red box, and a pool with `overload` for the Green box.
7. **Marked inside and outside interfaces.**
8. **Tested** with pings to 4.4.4.4 and verified with `show ip nat translations`.

---

## IP addressing plan

**Public block: 200.0.0.0/29** (mask 255.255.255.248, usable 200.0.0.1 to 200.0.0.6)

| Address | Use |
|---|---|
| 200.0.0.1 | ISP (link to EDGE) |
| 200.0.0.2 | EDGE outside interface |
| 200.0.0.3 to 200.0.0.4 | DNAT pool (Red box) |
| 200.0.0.5 | PAT address (Green box) |
| 200.0.0.6 | Spare (the only wasted address) |

**Private and device addressing**

| Device | Interface | IP address |
|---|---|---|
| ISP | f1/0 | 200.0.0.1/29 |
| ISP | Loopback 0 | 4.4.4.4/24 |
| EDGE | f1/0 (Red side) | 10.0.0.1/8 |
| EDGE | f1/1 (Green side) | 192.168.25.1/24 |
| EDGE | f2/0 (ISP side) | 200.0.0.2/29 |
| R2 | f1/0 | 10.0.0.2/8 |
| R3 | f1/0 | 10.0.0.3/8 |
| R4 | f1/0 | 192.168.25.2/24 |
| R5 | f1/0 | 192.168.25.3/24 |

Interface names are examples. Change them to match your GNS3 modules.

---

## Configuration

### ISP
```
ISP(config)# interface f1/0
ISP(config-if)# ip address 200.0.0.1 255.255.255.248
ISP(config-if)# no shutdown
ISP(config-if)# exit
ISP(config)# interface loopback 0
ISP(config-if)# ip address 4.4.4.4 255.255.255.0
```

### EDGE: interfaces and default route
```
EDGE(config)# interface f1/0
EDGE(config-if)# ip address 10.0.0.1 255.0.0.0
EDGE(config-if)# ip nat inside
EDGE(config-if)# no shutdown
EDGE(config-if)# exit
EDGE(config)# interface f1/1
EDGE(config-if)# ip address 192.168.25.1 255.255.255.0
EDGE(config-if)# ip nat inside
EDGE(config-if)# no shutdown
EDGE(config-if)# exit
EDGE(config)# interface f2/0
EDGE(config-if)# ip address 200.0.0.2 255.255.255.248
EDGE(config-if)# ip nat outside
EDGE(config-if)# no shutdown
EDGE(config-if)# exit
EDGE(config)# ip route 0.0.0.0 0.0.0.0 200.0.0.1
```

### EDGE: Dynamic NAT (Red box)
```
EDGE(config)# ip nat pool RED 200.0.0.3 200.0.0.4 netmask 255.255.255.248
EDGE(config)# access-list 1 permit 10.0.0.0 0.255.255.255
EDGE(config)# ip nat inside source list 1 pool RED
```

### EDGE: PAT (Green box)
```
EDGE(config)# ip nat pool GREEN 200.0.0.5 200.0.0.5 netmask 255.255.255.248
EDGE(config)# access-list 2 permit 192.168.25.0 0.0.0.255
EDGE(config)# ip nat inside source list 2 pool GREEN overload
```

### Internal routers (default route to EDGE)
```
R2(config)# interface f1/0
R2(config-if)# ip address 10.0.0.2 255.0.0.0
R2(config-if)# no shutdown
R2(config-if)# exit
R2(config)# ip route 0.0.0.0 0.0.0.0 10.0.0.1
```
Repeat for R3 (10.0.0.3, gateway 10.0.0.1), R4 (192.168.25.2) and R5 (192.168.25.3), with gateway 192.168.25.1 for the Green routers.

---

## Verification

```
R2# ping 4.4.4.4
R4# ping 4.4.4.4
EDGE# show ip nat translations
EDGE# show ip nat statistics
EDGE# clear ip nat translation *
```

**Expected results**
- Red box (R2, R3): each device gets its **own** public IP from 200.0.0.3 to 200.0.0.4. A third active device would have to wait, since the pool has only 2 addresses.
- Green box (R4, R5): both devices appear as **200.0.0.5**, separated by **port numbers**.

---

## Notes
- Dynamic NAT: 1 private IP = 1 public IP from the pool. PAT: many private IPs share one public IP, using ports.
- The ISP needs no extra routes, because all the public addresses sit inside the 200.0.0.0/29 network it is directly connected to.
- The switches need no configuration.
- Alternative: PAT can use the EDGE's outside interface IP (`ip nat inside source list 2 interface f2/0 overload`), which would free 200.0.0.5.
