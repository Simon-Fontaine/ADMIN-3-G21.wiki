**Group:** 21  

**Contributors:** FONTAINE Simon, PATUREAU Bastien, DELIME Thibault et HAUSMAN Pierre-Alexandre

# Lab 1: Proxmox Installation \& Configuration Guide

***

## 1. Jump Server Access

Established connection to the jump server using Remote Desktop Protocol (RDP) at `193.190.65.82:33891` with initial credentials `stu021/Test1234!`. Upon successful authentication and security certificate acceptance, the default password was immediately changed for security purposes.

***

## 2. pfSense Firewall Deployment

### 2.1 Preparation Phase

The VM `fwns2101` was started through the web interface at `https://hyp-01.lab.ephec-ti.be`. Prior to installation, the MAC address of the **stuWan** network interface was documented from the Hardware tab for later reference.

### 2.2 Installation Steps

Navigation through the NetGate installer menus was accomplished using **Shift + U** and arrow keys from the Console tab. The WAN interface configuration required the following parameters:

- Interface selection based on the previously noted stuWan MAC address
- Static IP address: `172.31.90.21/24`
- Gateway address: `172.31.90.254`
- DNS server: `172.31.90.254`


### 2.3 Interface Assignment

Following system reboot, three network interfaces were assigned through the command-line interface:[^1]

- **WAN** – Connected to stuWan network
- **LAN** – Connected to stuMgm with IP `172.31.80.221/24`
- **OPT1** – Third available interface

DHCP services were disabled on all interfaces during this configuration phase.[^1]

### 2.4 Web Interface Configuration

Access to the pfSense administrative panel was established at `https://172.31.80.221` using default credentials `admin/pfsense`. Interface renaming was performed for operational clarity, changing LAN to **MGM** (Management) and OPT1 to **VMNet**.

A VLAN interface was created on the VMNet parent interface with tag `20` (corresponding to GID0 for group 2), resulting in the OPT2 interface. This interface was enabled and assigned IP address `10.21.0.1/24`.

### 2.5 Services Configuration

Firewall policy was configured with a permissive rule allowing all traffic on the OPT2 interface. DHCP services were activated on OPT2 with an address pool ranging from `10.21.0.100` to `10.21.0.200`.


***

## 3. Proxmox Hypervisor Installation

### 3.1 Virtual Machine Initialization

VM `hyp2101` was powered on through `https://hyp-01.lab.ephec-ti.be`, and the graphical installation method was selected. The 8GB disk was designated as the system installation target.

### 3.2 Network Configuration

The correct network interface was identified by cross-referencing the MAC address in the Hardware tab with the stuMgm interface. The following network parameters were configured:

- Hostname: `hyps2101.lab.ephec-ti.be`
- IP address: `172.31.80.21/24`
- Gateway: `172.31.80.254`
- DNS server: `172.31.80.254`

Administrator credentials were established using the "AC" password, and an email address was provided for the root account. The low disk space warning was acknowledged and bypassed during installation.

***

## 4. Proxmox Post-Installation Configuration

### 4.1 Initial Login

The Proxmox web interface was accessed at `https://172.31.80.21:8006` using the root account and previously configured AC password.

### 4.2 Network Bridge Creation

A Linux Bridge named `vmnets` was created with VLAN awareness enabled. The bridge was configured without an IP address and connected to the interface linked to stuVmNet, verified by MAC address comparison. Configuration changes were applied to activate the bridge.

### 4.3 Storage Configuration

A ZFS storage pool was established using RAID 1 (mirror) configuration across two available disks, excluding the 8GB system disk. This provided redundant storage for virtual machine data.

### 4.4 ISO Image Acquisition

The Debian network installation ISO was downloaded directly to local storage from the official repository: `https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-13.1.0-amd64-netinst.iso`.

***

## 5. System Validation

### 5.1 VLAN Connectivity Testing

A VLAN interface `vmnets.210` was created on Proxmox with IP address `10.21.0.253/24`. Successful ping responses to the pfSense gateway at `10.21.0.1` from the Proxmox shell confirmed proper VLAN operation.

### 5.2 Virtual Machine Deployment Test

A test virtual machine was provisioned with the following specifications:

- Operating system: Debian (from downloaded ISO)
- Storage: 8GB VirtIO Block device on ZFS pool
- Network: vmnets bridge with VLAN tag 20, firewall disabled

The VM successfully obtained an IP address in the `10.21.0.x` range via DHCP and demonstrated full internet connectivity, validating the complete infrastructure setup.

***

## 6. Access Procedures \& Troubleshooting

### 6.1 Infrastructure Access Requirements

Direct external access to the infrastructure is not available. All connections must be routed through a jump server, and remote work requires VDI connection.

### 6.2 Connection Procedure

**Step 1:** Establish RDP connection to `193.190.65.82:33891` using username `stu021`.

**Step 2:** Authenticate at the Xrdp login screen with username `stu021` and assigned password.

**Step 3:** Access the xfce desktop environment and open a web browser.

**Step 4:** Navigate to `https://hyp-01.lab.ephec-ti.be` and authenticate with `stu021` credentials.

**Step 5:** Access the group-specific infrastructure on hyp-01.

**Step 6:** Open a new browser tab to `https://172.31.80.21:8006` for direct Proxmox access using root credentials.



