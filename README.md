# Secure Multi-Site Enterprise Network (Cisco Packet Tracer)

CSCI368 Network Security project, University of Wollongong in Dubai (UOWD).

Group members: Hriday Pradeep (8890766), Sibi Varghese (8935166), Ahan Sunil (8398112).

## Overview

This project builds and verifies a two-site corporate network in Cisco Packet Tracer 9.0. The Headquarters (HQ) side runs three segmented VLANs for IT, wireless Developers, and internal Servers, while the Branch office hosts a separate Sales VLAN. Two Cisco 2811 routers link both sites over a simulated WAN (`10.0.0.0/30`), enforce extended access control lists (ACLs), and encrypt branch-to-server traffic through a site-to-site ISAKMP/IPsec VPN. Wireless access for developers uses WPA2-Enterprise backed by a dedicated RADIUS server instead of a shared pre-shared key.

![Network Topology](screenshots/01_network_topology.png)

## Network topology and IP addressing

| Device | Interface / Port | IP Address | Gateway | VLAN / Switch Port |
| :--- | :--- | :--- | :--- | :--- |
| IT-PC | Fa0 | 192.168.10.10/24 | 192.168.10.1 | VLAN 10 (HQ-Switch Fa0/2) |
| Dev-Laptop (wireless) | WPC300N | 192.168.20.10/24 | 192.168.20.1 | VLAN 20 (via Corp-WiFi) |
| Corp-WiFi (WRT300N) | LAN (Ethernet 1) | 192.168.20.2/24 | None | VLAN 20 (HQ-Switch Fa0/5) |
| Web-Mail Server | Fa0 | 192.168.30.10/24 | 192.168.30.1 | VLAN 30 (HQ-Switch Fa0/3) |
| RADIUS Server | Fa0 | 192.168.30.20/24 | 192.168.30.1 | VLAN 30 (HQ-Switch Fa0/4) |
| Sales-PC | Fa0 | 192.168.40.10/24 | 192.168.40.1 | VLAN 40 (Branch-Switch Fa0/2) |
| HQ-Router | Fa0/0.10 / .20 / .30 | 192.168.10.1 / 20.1 / 30.1 (/24) | None | 802.1Q trunk to HQ-Switch Fa0/1 |
| HQ-Router | Fa0/1 (WAN) | 10.0.0.1/30 | Peer 10.0.0.2 | WAN link |
| Branch-Router | Fa0/0 | 192.168.40.1/24 | None | VLAN 40 (Branch-Switch Fa0/1) |
| Branch-Router | Fa0/1 (WAN) | 10.0.0.2/30 | Peer 10.0.0.1 | WAN link |

## VLANs, routing, and switching

Four VLANs separate departmental traffic at Layer 2: VLAN 10 (IT), VLAN 20 (DEVELOPERS), VLAN 30 (SERVERS), and VLAN 40 (SALES). HQ-Router uses router-on-a-stick with three 802.1Q sub-interfaces (`Fa0/0.10`, `Fa0/0.20`, `Fa0/0.30`) over a trunk link to HQ-Switch `Fa0/1`. Because the Branch office only has VLAN 40, Branch-Switch uses access ports for both the workstation and the router uplink.

Static routes on both routers handle reachability across the `10.0.0.0/30` WAN link:

```text
! HQ-Router
interface FastEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
interface FastEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
 ip access-group DEVELOPERS-ACL in
interface FastEthernet0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
interface FastEthernet0/1
 ip address 10.0.0.1 255.255.255.252
 crypto map VPN-MAP
ip route 192.168.40.0 255.255.255.0 10.0.0.2

! Branch-Router
interface FastEthernet0/0
 ip address 192.168.40.1 255.255.255.0
 ip access-group SALES-ACL in
interface FastEthernet0/1
 ip address 10.0.0.2 255.255.255.252
 crypto map VPN-MAP
ip route 192.168.10.0 255.255.255.0 10.0.0.1
ip route 192.168.20.0 255.255.255.0 10.0.0.1
ip route 192.168.30.0 255.255.255.0 10.0.0.1
```

## Access control lists and internal services

Traffic filtering is handled by two extended named ACLs applied inbound on the Developer sub-interface (`HQ-Router Fa0/0.20`) and the Sales gateway (`Branch-Router Fa0/0`). Both ACLs end with an explicit `deny ip any any` rule.

- `DEVELOPERS-ACL` permits UDP 1645 from Corp-WiFi (`192.168.20.2`) to the RADIUS Server (`192.168.30.20`), TCP 443 (HTTPS), TCP 25 (SMTP), and TCP 110 (POP3) to the Web-Mail Server (`192.168.30.10`), and ICMP echo-replies back to IT-PC (`192.168.10.10`). All other ICMP and IP traffic from `192.168.20.0/24` is dropped.
- `SALES-ACL` permits TCP 443, 25, and 110 to the Web-Mail Server (`192.168.30.10`) and ICMP echo-replies back to the IT subnet (`192.168.10.0/24`), while blocking all other pings and IP traffic from `192.168.40.0/24`.

Because of these rules, IT-PC can ping every device in both offices, while Dev-Laptop and Sales-PC cannot initiate pings to IT, servers, or each other.

| HQ-Router (`DEVELOPERS-ACL`) | Branch-Router (`SALES-ACL`) |
| :---: | :---: |
| ![HQ-Router DEVELOPERS-ACL](screenshots/02_hq_router_developers_acl.png) | ![Branch-Router SALES-ACL](screenshots/03_branch_router_sales_acl.png) |

The Web-Mail Server (`192.168.30.10`) serves the corporate page over HTTPS (`https://192.168.30.10`) with plain HTTP disabled, and hosts `company.com` email accounts (`it@`, `developer@`, and `sales@company.com`). Packet Tracer's email client supports POP3 rather than IMAP, so POP3 (TCP 110) is used for mail retrieval.

## WPA2-Enterprise and RADIUS authentication

Instead of a static pre-shared Wi-Fi passphrase, Corp-WiFi (Linksys WRT300N) is wired from its LAN port directly into HQ-Switch `Fa0/5` (VLAN 20), leaving its WAN port disconnected. That keeps Dev-Laptop directly on the `192.168.20.0/24` subnet without introducing NAT.

Corp-WiFi broadcasts the `HQ-Developers` SSID using WPA2-Enterprise with AES encryption and forwards authentication requests to the RADIUS server at `192.168.30.20` on UDP port 1645. Dev-Laptop connects using the `developer1` account configured under the RADIUS AAA service.

| RADIUS Server AAA Configuration | WRT300N Wireless Security GUI |
| :---: | :---: |
| ![RADIUS AAA Service](screenshots/04_radius_aaa_service.png) | ![WRT300N Wireless Security](screenshots/05_wrt300n_wpa2_enterprise.png) |

## Site-to-site IPsec VPN

HQ-Router and Branch-Router protect WAN traffic between the Branch Sales subnet (`192.168.40.0/24`) and the HQ Servers subnet (`192.168.30.0/24`) using an ISAKMP/IPsec tunnel over `10.0.0.1` and `10.0.0.2`.

- IKE Phase 1 (`crypto isakmp policy 10`): AES-256 encryption, SHA hash, pre-shared key authentication, Diffie-Hellman group 5.
- IPsec Phase 2 (`VPN-SET`): `esp-aes` and `esp-sha-hmac` in tunnel mode.
- Crypto map (`VPN-MAP 10 ipsec-isakmp`): matched against mirrored crypto ACL 110 on both routers and applied to `Fa0/1`.

Running `show crypto isakmp sa` confirms an active `QM_IDLE` security association between `10.0.0.1` and `10.0.0.2`. Loading `https://192.168.30.10` from Sales-PC increased the IPsec encapsulated packet counter from 7 to 10 and the decapsulated counter from 12 to 17 in `show crypto ipsec sa`.

![ISAKMP Security Association](screenshots/08_isakmp_sa_active.png)

| Before Sales HTTPS Session | After Sales HTTPS Session |
| :---: | :---: |
| ![IPsec SA Before HTTPS](screenshots/06_ipsec_sa_before_https.png) | ![IPsec SA After HTTPS](screenshots/07_ipsec_sa_after_https.png) |

## Verification results

1. Switch VLAN assignments and the 802.1Q trunk on HQ-Switch `Fa0/1` are active.
2. Router interfaces, sub-interfaces, and static routes are up and match the addressing plan.
3. IT-PC successfully pings its gateway, Dev-Laptop, Corp-WiFi, Web-Mail Server, RADIUS Server, and Sales-PC (6/6).
4. Dev-Laptop and Sales-PC are blocked from pinging IT-PC, Web-Mail Server, and each other (6/6 blocked by ACLs).
5. Dev-Laptop authenticates to `HQ-Developers` using `developer1` via RADIUS.
6. `https://192.168.30.10` loads from IT-PC, Dev-Laptop, and Sales-PC while plain HTTP connections are refused.
7. Email delivery works between Dev-Laptop, Sales-PC, and IT-PC over SMTP and POP3.
8. IPsec `encaps` and `decaps` counters increment during Sales-to-Server HTTPS traffic.

## Files in this repository

- `Secure_MultiSite_Enterprise_Network.pkt`: Cisco Packet Tracer 9.0 topology and device configurations.
- `CSCI368_Project_Report.docx`: Full project report with configuration details and verification notes.
- `screenshots/`: Packet Tracer topology, router ACL outputs, RADIUS/WRT300N GUIs, and IPsec/ISAKMP verification captures.
- `LICENSE`: MIT license.

## How to open the Packet Tracer file

1. Install Cisco Packet Tracer 9.0 (or a compatible version).
2. Open `Secure_MultiSite_Enterprise_Network.pkt`.
3. Wait about 30 seconds (or click Fast Forward Time) for Spanning Tree ports on the switches to converge before testing connectivity.

## Team contributions

- Hriday Pradeep (8890766): Configured `DEVELOPERS-ACL` and `SALES-ACL`, set up Web-Mail HTTPS and SMTP/POP3 accounts, and ran connectivity and email tests.
- Sibi Varghese (8935166): Configured WPA2-Enterprise on the WRT300N, set up the RADIUS server and AAA user account, and built the ISAKMP/IPsec site-to-site VPN.
- Ahan Sunil (8398112): Designed the IP addressing plan and configured VLANs, the HQ trunk, router-on-a-stick sub-interfaces, the Branch LAN, and WAN static routes.
