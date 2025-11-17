First we need to create a CA to sign the server and the client certs:
system -> certificates -> Authorities -> +Add
 - give it a descriptive name (eg openvpn)
 - give a common name (eg openvpn-ca)
 - choose the correct country code (BE)

Next will create a server certs:
system -> certificates -> certificates -> +Add/sign (there are already a GUI default cert, it's for https do not touch it)
 - give it a descriptive name
 - use the previously create certificat authorities
 - give it a common name (eg openvpn.local)
 - choose server certificates for certificates type
 - give it a alternative names (eg openvpn.local)

Next will create a revokation list:
system -> certificates -> revokation -> +Add (choose your previously create CA)
 - give it a descriptive name (eg openvpn-crl)

Next will create the user:
system -> user manager -> +Add
 - give it a name
 - give it a strong password (you can setup a weak password first, then change it when the vpn work, MINIMUM 20 CHAR !!!)
 - check `create a user cert`
 - give it a descriptive name (eg openvpn-user-cert)
 - choose previously create CA

Next will install a package to export the user cert:
system -> package maneger -> available packages -> search for openvpn-client-export and install it

Next will create the server
vpn -> openvpn -> +Add
 - give it a descriptive name
 - change server mode to : `Remote access - (SSL/TLSS + User auth)
 - choose the correct peer certificat authorities
 - choose the correct revokation list
 - choose the correct server certificat (not the GUI default or the user one)
 - For the `IPv4 Tunnel subnet` : `192.168.2*GID*.0/24`
 - give it 2 `IPv4 Local network(s)` : `172.31.0.0/16, 10.*GID*.0.0/24`
 - concurrent connection : choose what you want
 - allow duplicate connection (no need to specify duplicate connection limit)

Next will setup the firewall rule:
<img width="1284" height="185" alt="image" src="https://github.com/user-attachments/assets/20f998a7-2b6a-4e8d-b25b-ce9b90850ad7" />
!!! TO ACCESS THE VPN FROM EPHEC CONNECTION WE NEED TO DISABLE THE `Block private networks and loopback addresses` AND `Block bogon networks` IN THE WAN INTERFACE !!!
<img width="1287" height="260" alt="image" src="https://github.com/user-attachments/assets/9a6b6e51-2163-4849-9613-714a6d15e103" />
Your rule could be more strict, this is the minimum, you can setup better one( OPT2 is the first VLAN, OPT3 is the second one)

Now we can export the user cert:
vpn -> openvpn -> client export
if all work, you should have a user in the bottom of the page
export the first option (Inline-configuration, most clients)(we need to change some options in this file)

Change remote ip in the .ovpn file:
open the file, in the first section find the `remote 172.31.90.*GID* 1194 udp4` line change it to `remote 193.190.65.82 119*GID* udp4`

Last we need to change the default gateway of the proxmox hyp to access it from the vpn:
Go to yout first hyp -> Network -> vmbr0 and change the gateway from `172.31.80.254` to `172.31.80.2*GID*`

For the dumies download openvpn connect and import the ovpn file
For the choosen ONE refer to your dsitro to import the ovpn file (don't forget to use this connection only for ressources on this connection in the routes)


---  

if you are very bad, here a tuto with lot a screenshot, this tuto is old and outdated for some options double check here the option : https://rdr-it.com/pfsense-configuration-dun-vpn-client-a-site-avec-openvpn/