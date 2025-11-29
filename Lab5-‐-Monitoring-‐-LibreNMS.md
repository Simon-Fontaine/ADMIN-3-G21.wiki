**Group:** 21  

**Contributors:** FONTAINE Simon, PATUREAU Bastien, DELIME Thibault et HAUSMAN Pierre-Alexandre

**Last Updated:** 29 October 2025

## 1. LibreNMS Installation (LXC)

We will use the **Proxmox VE Helper-Scripts** (maintained by the community) for a fast, standardized, and error-free installation.

1. Open the **Shell** of your Proxmox node.
2. Execute the following command to launch the interactive installation wizard:
```bash
bash -c "$(wget -qLO - https://github.com/community-scripts/ProxmoxVE/raw/main/ct/librenms.sh)"
```

3. Follow the on-screen instructions:
4. Once the installation is complete, note the access URL.

> **Note**: The script automatically installs Nginx, PHP, MariaDB, and configures the dispatcher for polling.

***

## 2. Configuring Proxmox Nodes (SNMP Clients)

You must install and configure the SNMP service on **each** Proxmox node you wish to monitor (Node 1 and Node 2).

### Installing SNMP

Connect via SSH to each Proxmox node and install the daemon:

```bash
apt update && apt install snmpd -y
```


### Configuring `snmpd.conf`

Edit the configuration file:

```bash
nano /etc/snmp/snmpd.conf
```

Modify the following lines to authorize listening and define the ip that can querry:

1. **Network Listening**: Comment out the local line and uncomment/add the line to listen on all interfaces (or the specific IP of the management bridge).

```conf
# agentAddress  udp:127.0.0.1:161
agentAddress udp:161
```

2. **Community (Read-Only)**: Add your that can querry.

```conf
rocommunity public <ip of libreNMS>
```

***

## 3. pfSense Firewall Configuration

Since LibreNMS sits behind pfSense and needs to reach the Proxmox nodes management interface, you must allow the traffic flow.

### Traffic Analysis

* **Source**: LibreNMS Container IP.
* **Destination**: Proxmox Nodes IP.
* **Required Protocols**:
    * **UDP 161**: For SNMP requests (polling).
    * **ICMP (Echo Request)**: For ping (checking UP/DOWN status).


### Creating Rules

Go to **Firewall > Rules** and select the interface where LibreNMS is located. Add the following rules *before* any blocking rules:


| Action | Proto | Source | Port | Destination | Port | Description |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| **Pass** | **UDP** | Alias/IP LibreNMS | * | Alias/IP Proxmox Nodes | **161** (SNMP) | Allow LibreNMS Polling |
| **Pass** | **ICMP** | Alias/IP LibreNMS | * | Alias/IP Proxmox Nodes | * | Allow LibreNMS Ping |

*Tip: Create an Alias in pfSense named `Proxmox_Nodes` containing the IPs of your 2 nodes to simplify the rules.*

***

## 4. Adding Hosts in LibreNMS

1. Access the LibreNMS Web interface.
2. Go to **Devices > Add Device**.
3. Fill in the fields:
    * **Hostname**: IP of the Proxmox node.
4. Click **Add Device**.

If the pfSense rules are correct, LibreNMS will detect the operating system (Linux/Debian) and begin graphing traffic, CPU, RAM