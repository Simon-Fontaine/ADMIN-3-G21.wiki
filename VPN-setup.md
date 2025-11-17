### Overview

This guide sets up a Remote Access OpenVPN server on pfSense using SSL/TLS plus username/password with the local user database, including CA/cert creation, CRL, server setup, firewall rules, client export, and client profile edits tailored to the GID scheme.



### Create a Certificate Authority

Path: System → Certificates → Authorities → +Add.

- Descriptive name: openvpn.
- Common Name: openvpn-ca.
- Country Code: BE.


### Create the Server Certificate

Path: System → Certificates → Certificates → +Add/Sign (do not edit the GUI default HTTPS cert).

- Descriptive name: OpenVPN-Server.
- Certificate authority: previously created openvpn-ca.
- Common Name: openvpn.local.
- Type: Server Certificate.
- Subject Alternative Names: openvpn.local.


### Create a Revocation List (CRL)

Path: System → Certificates → Revocation → +Add.

- Certificate Authority: openvpn-ca.
- Descriptive name: openvpn-crl.


### Create the VPN User

Path: System → User Manager → +Add.

- Username: your user’s name.
- Password: strong secret; minimum 20 characters as per project policy (you may set a temporary weak password for initial tests, then change).
- Check “Create a user certificate”.
    - Descriptive name: openvpn-user-cert.
    - CA: openvpn-ca.


### Install Client Export Utility

Path: System → Package Manager → Available Packages → search “openvpn-client-export” → Install.

- Provides platform-specific and inline .ovpn exports for created users.


### Create the OpenVPN Server

Path: VPN → OpenVPN → Servers → +Add.

- Description: OpenVPN-RA-SSL-UserAuth.
- Server mode: Remote Access (SSL/TLS + User Auth).
- Peer Certificate Authority: openvpn-ca.
- Certificate Revocation List: openvpn-crl.
- Server Certificate: OpenVPN-Server (not GUI default, not user cert).
- Protocol/Port: UDP/1194 or your policy; later, client file will point to port 119GID.
- IPv4 Tunnel Network: 192.168.2GID.0/24.
- IPv4 Local network(s): 172.31.0.0/16, 10.GID.0.0/24.
- Concurrent connections: as needed.
- Allow duplicate connections: enabled.


### Configure Minimum Firewall Rules

<img width="1284" height="185" alt="image" src="https://github.com/user-attachments/assets/20f998a7-2b6a-4e8d-b25b-ce9b90850ad7" />
!!! TO ACCESS THE VPN FROM EPHEC CONNECTION WE NEED TO DISABLE THE `Block private networks and loopback addresses` AND `Block bogon networks` IN THE WAN INTERFACE !!!
<img width="1287" height="260" alt="image" src="https://github.com/user-attachments/assets/9a6b6e51-2163-4849-9613-714a6d15e103" />
Your rule could be more strict, this is the minimum, you can setup better one( OPT2 is the first VLAN, OPT3 is the second one)
  
  
- OpenVPN tab: allow traffic from OpenVPN net to required internal VLANs (OPT2, OPT3, etc.) per least privilege
- WAN tab: allow inbound UDP to the chosen port
- EPHEC access note: to permit VPN access from EPHEC, disable “Block private networks and loopback addresses” and “Block bogon networks” on the WAN interface as required by that upstream environment; re-enable if not needed later for security hygiene.


### Export User Configuration

Path: VPN → OpenVPN → Client Export.

- If setup is correct, the user appears at the bottom of the page.
- Export “Inline configuration (most clients)” for simplicity; this bundles keys and certs in one .ovpn file.


### Edit Client Profile Remote Line

- Open the exported .ovpn file.
- Find: remote 172.31.90.GID 1194 udp4.
- Change to: remote 193.190.65.82 119GID udp4 (matches your public IP and per-group port).


### Proxmox Hypervisor Default Gateway Change

- On the first hypervisor: Node → Network → vmbr0.
- Change gateway from 172.31.80.254 to 172.31.80.2GID to ensure return reachability over the VPN path.


### Client Usage Notes

- For the Dummies: Install OpenVPN Connect and import the edited .ovpn file; connect and verify access only to defined resources.
- For the Chosen one: Use your distro’s OpenVPN client; ensure split routing so the VPN is used only for resources on this connection per your routes and not as a full-tunnel.




### Troubleshooting

- If users can connect but cannot reach LAN, verify:
    - Server “IPv4 Local network(s)” includes all required subnets.
    - OpenVPN tab rules allow inter-VLAN traffic as intended; add interface assignments for granular policies.
    - No tunnel/local subnet overlaps; verify routes on clients and the Proxmox gateway adjustment is correct.


### Reference Notes

if you are very bad, here a tuto with lot a screenshot, this tuto is old and outdated for some options double check here the option : [https://rdr-it.com/pfsense-configuration-dun-vpn-client-a-site-avec-openvpn/](https://rdr-it.com/pfsense-configuration-dun-vpn-client-a-site-avec-openvpn/)
