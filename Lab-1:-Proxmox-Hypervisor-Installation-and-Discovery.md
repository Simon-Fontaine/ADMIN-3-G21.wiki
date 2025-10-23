**Group:** 21  

**Contributors:** FONTAINE Simon, PATUREAU Bastien, DELIME Thibault et HAUSMAN Pierre-Alexandre

**Last Updated:** 23 October 2025

## Overview

This lab focuses on setting up the foundational infrastructure for our network administration project. We installed and configured a pfSense firewall and a Proxmox Virtual Environment hypervisor, establishing the base for future work including Active Directory deployment and network segmentation.

<img width="772" height="406" alt="image" src="https://github.com/user-attachments/assets/2fde41f5-4ec7-49f1-bf71-60f8d089fb24" />

## Infrastructure Access

### Jump Server Connection

To access the lab environment from an EPHEC machine, connect via RDP:

```
Host: 193.190.65.82
Port: 33895
Username: stu21
Password: Test1234! (MUST be changed immediately upon first login)
```

**Purpose:** This Windows jump server allows you to access the management network (stuMgm) where you can manage both the Hyper-V host and your pfSense/Proxmox installations.

### Hyper-V Host Access

From the jump server, open a web browser and navigate to:

```
URL: https://hyp-01.lab.ephec-ti.be
Username: stu21
Password: (same as jump server - your changed password)
```

**Purpose:** This is the Hyper-V management interface where you can control your pre-created virtual machines.

You should see three VMs assigned to your group:
- **fwns2101**: pfSense firewall VM (to be configured in this lab)
- **hyps2101**: Proxmox hypervisor VM (to be configured in this lab)
- **jmps2101**: Your dedicated jump server VM (pre-configured)

### Proxmox Access (After Installation)

Once Proxmox is installed, access it from the jump server:

```
URL: https://172.31.80.21:8006
Username: root
Password: (set during Proxmox installation)
```

**Purpose:** This is the Proxmox web interface where you'll create and manage virtual machines.

## Network Architecture

Our infrastructure uses several network segments:

- **stuWan** (172.31.90.0/24): External connectivity to campus network, gateway at .254
- **stuMgm** (172.31.80.0/24): Management network for hypervisor and firewall administration
- **stuVmNet**: VLAN-capable trunk for virtual machine networks
- **stuMig**: Dedicated network for live VM migrations between hypervisors (configured in later labs)
- **stuSan**: Storage Area Network for shared storage, MTU 9000 (configured in later labs)

## Part 1: pfSense Firewall Installation

### Initial Setup

1. **Access Hyper-V** at https://hyp-01.lab.ephec-ti.be with credentials stu21
2. **Select** VM `fwns2101`
3. **Power on** the VM
4. **Open Console** tab to begin installation

### Network Interface Configuration

Before starting installation, **identify the MAC addresses** of each network interface to avoid confusion during setup:

1. In Hyper-V, select VM `fwns2101`
2. Go to the **Hardware** tab
3. **Note down** which MAC address corresponds to each bridge:
   - stuWan (will be WAN) → MAC: _____________
   - stuMgm (will be LAN/MGM) → MAC: _____________
   - stuVmNet (will be OPT1/VMNET) → MAC: _____________

**Why?** During installation, pfSense only shows interface system names (vtnet0, vtnet1, vtnet2) and MAC addresses-not which network they're connected to. This mapping ensures you assign the correct interface to each role.

### Installation Steps

1. **Boot from pfSense ISO** (should happen automatically)
2. **Accept** and proceed with installation
3. **Select WAN interface**: Match MAC address to stuWan interface from your notes
4. **Configure WAN with static IP**:
   ```
   IP Address: 172.31.90.21/24
   Gateway: 172.31.90.254
   DNS: 172.31.90.254
   ```
5. **Skip LAN configuration** during installation (press Enter/Continue without configuring)
6. **Complete installation** and let system reboot

### Post-Installation Interface Assignment

After reboot, the system will prompt for interface assignment:

```
WAN  → (select interface with stuWan MAC - typically vtnet0)
LAN  → (select interface with stuMgm MAC - typically vtnet1)  
OPT1 → (select interface with stuVmNet MAC - typically vtnet2)
```

**Important:** Do NOT enable DHCP server when prompted.

### IP Configuration via CLI

Use pfSense menu option 2 to assign IP addresses to each interface:

**WAN Interface:**
```
IP: 172.31.90.21/24
Upstream Gateway: 172.31.90.254
Configure IPv6 via DHCP6: n
Revert to HTTP webConfigurator: n
```

**LAN Interface (Management):**
```
IP: 172.31.80.221/24
Upstream Gateway: (press Enter for none)
Configure IPv6 via DHCP6: n
Enable DHCP server on LAN: n
Revert to HTTP webConfigurator: n
```

**Why no LAN gateway?** The LAN interface is internal-pfSense itself IS the gateway for this network.

### GUI Configuration

Access pfSense GUI from the jump server at `http://172.31.80.221`

**Initial login:**
- Username: admin
- Password: pfsense

Complete the setup wizard, then proceed with configuration:

#### 1. Rename Interfaces (Optional but Recommended)

Navigate to **Interfaces > Assignments**:
- Rename **LAN** → **MGM** (management)
- Rename **OPT1** → **VMNET** (for VM networks trunk)

#### 2. Create VLAN

Navigate to **Interfaces > Assignments > VLANs**:
- Click **Add**
- Parent Interface: **VMNET**
- VLAN Tag: **210**
- Description: **VM Network VLAN 210**
- Click **Save**

#### 3. Add and Configure VLAN Interface

Navigate to **Interfaces > Assignments**:
- Click **Add** (for the new VLAN)
- Click on the new **OPT2** interface to configure it:
  - **Enable:** ✓ (checked)
  - **Description:** VM_NET (or similar descriptive name)
  - **IPv4 Configuration Type:** Static IPv4
  - **IPv4 Address:** 10.21.0.254/24
  - Click **Save**
- Click **Apply Changes**

#### 4. Configure Firewall Rules

Navigate to **Firewall > Rules**, select **VM_NET** (OPT2) tab:
- Click **Add** (up arrow for top of list)
- **Action:** Pass
- **Protocol:** Any
- **Source:** Any
- **Destination:** Any
- **Description:** Allow all VM traffic (temporary - will be restricted later)
- Click **Save**
- Click **Apply Changes**

#### 5. Enable DHCP Server

Navigate to **Services > DHCP Server**, select **VM_NET** (OPT2) tab:
- **Enable:** ✓ (checked)
- **Range:** 
  - From: 10.21.0.1
  - To: 10.21.0.253
- **DNS Servers:** 172.31.90.254 (or leave blank to use firewall as DNS)
- Click **Save**

### Gateway Verification

Verify internet connectivity through the firewall:

1. **Navigate to** System > Routing > Gateways
2. **Verify WAN gateway** shows:
   ```
   Gateway: 172.31.90.254
   Monitor IP: (same)
   Status: Online (green checkmark)
   ```

3. **Test connectivity** from Diagnostics > Ping:
   ```
   8.8.8.8        → Should succeed
   google.com     → Should succeed (tests DNS + routing)
   ```

If the gateway shows offline or pings fail, verify the WAN interface IP configuration and physical connectivity.

### Verification Checklist

From the jump server:
- ✓ Can access pfSense GUI at http://172.31.80.221
- ✓ Can ping pfSense MGM interface: 172.31.80.221
- ✓ All interfaces show as "up" in pfSense status
- ✓ WAN gateway shows "Online" status
- ✓ pfSense can ping external IPs (8.8.8.8)

## Part 2: Proxmox Installation

### Prerequisites

- pfSense firewall operational with internet connectivity
- Access to Hyper-V at https://hyp-01.lab.ephec-ti.be

### Installation Process

1. In Hyper-V, **select** VM `hyps2101`
2. **Power on** the VM
3. **Open Console** tab
4. **Start installation** - Choose **"Install Proxmox VE (Graphical)"**
5. **Accept EULA**
6. **Select target disk:** 
   - Choose the **8 GB disk** (HYP-01_VM-vm-4051-disk-0)
   - This is the system disk - do NOT select the larger disks (those are for ZFS storage)
7. **Set country, timezone, keyboard layout**

### Network Configuration

**Important:** You must identify which network interface is connected to stuMgm (management network). Check the Hardware tab in Hyper-V to note the MAC address of the stuMgm interface.

Configure the management interface during installation:

```
Management Interface: (select the interface connected to stuMgm)
Hostname (FQDN): hyps2101.lab.ephec-ti.be
IP Address: 172.31.80.21/24
Gateway: 172.31.80.254
DNS Server: 172.31.80.254
```

8. **Set root password** (remember this - required for GUI and SSH access)
9. **Confirm email** (can be left as default)
10. **Review summary** and **Install**
11. **Reboot** when installation completes

**Note:** You can safely ignore the "low disk space" warning-this is expected with the 8GB system disk. Data will be stored on the ZFS pool.

### Post-Installation Configuration

#### Access Proxmox GUI

From the jump server, open a browser and navigate to:
```
https://172.31.80.21:8006
```

Login:
- Username: root
- Realm: Linux PAM standard authentication
- Password: (root password set during installation)

**Note:** You may need to accept the self-signed certificate warning.

#### Network Bridge Setup

The bridge will act as a VLAN-aware virtual switch for VM networking.

1. **Select your node** (hyps2101) in the left panel
2. **Navigate to** System > Network
3. **Create Linux Bridge** - Click **Create** > **Linux Bridge**:
   ```
   Name: vmnets
   IPv4/CIDR: (leave empty - no IP on the bridge itself)
   Gateway: (leave empty)
   Bridge ports: (select the interface connected to stuVmNet - check MAC in Hyper-V Hardware tab)
   VLAN aware: ✓ (MUST be checked)
   Comment: VLAN-aware bridge for student VMs
   ```
4. **Click OK**
5. **Click Apply Configuration** (top button)
6. **Confirm** the changes

#### Storage Configuration

Create a ZFS mirror for redundant VM storage:

1. **Navigate to** Datacenter > Storage, or select node > Disks > ZFS
2. **Click Create: ZFS**:
   ```
   Name: ZFS
   RAID Level: Mirror (RAID 1)
   Devices: ✓ Select both 17.18 GB disks (/dev/vdb and /dev/vdc)
   Compression: on
   ashift: 12
   Add Storage: ✓ (checked - automatically adds to Proxmox storage)
   ```
3. **Create**

The ZFS pool will now appear as available storage for VMs.

#### Download Installation Media

1. **Navigate to** Datacenter > Storage > local (in left panel)
2. **Select** ISO Images
3. **Click** Download from URL:
   ```
   URL: https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-13.1.0-amd64-netinst.iso
   Filename: debian-13.1.0-amd64-netinst.iso
   ```
4. **Click** Download

Wait for download to complete (check Task Log at bottom).

## Part 3: Test VM Deployment

### VM Creation

1. **Click** "Create VM" button (top right)
2. **Configure** each tab:

**General:**
- Node: hyps2101
- VM ID: (auto-assigned, e.g., 100)
- Name: test-debian

**OS:**
- ISO image: debian-13.1.0-amd64-netinst.iso
- Type: Linux
- Version: 6.x - 2.6 Kernel

**System:**
- Keep all defaults

**Disks:**
- Storage: ZFS
- Disk size: 8 GB
- Bus/Device: **VirtIO Block** (important for performance)
- Cache: Default
- Discard: ✓ (optional, for thin provisioning)

**CPU:**
- Sockets: 1
- Cores: 1

**Memory:**
- Memory: 2048 MB (2 GB)

**Network:**
- Bridge: **vmnets**
- VLAN Tag: **210** (MUST match pfSense VLAN)
- Firewall: ✗ (unchecked)
- Model: VirtIO (paravirtualized)

3. **Confirm** and **Finish**
4. **Do NOT** start yet - review configuration first

### VM Installation

1. **Select the VM** in left panel
2. **Start** the VM
3. **Open Console** (click Console, or click ">_ Console" button)
4. **Install Debian** normally:
   - Select graphical install
   - Configure language, location, keyboard
   - **Network:** Should auto-configure via DHCP
     - Verify IP is in range 10.21.0.1-253
     - Gateway should be 10.21.0.254
   - Configure users and passwords
   - Partition: Use entire disk (the 8GB virtual disk)
   - Install base system
   - Software selection: SSH server + standard utilities (minimal for testing)
   - Install GRUB bootloader
   - Reboot

### Verification

After installation and reboot:

1. **Login** to the VM console
2. **Check network configuration:**
   ```bash
   ip addr show
   # Should show IP like 10.21.0.X/24
   
   ip route
   # Default via 10.21.0.254
   ```

3. **Test connectivity:**
   ```bash
   ping -c 4 10.21.0.254          # pfSense gateway
   ping -c 4 172.31.90.254        # Upstream gateway
   ping -c 4 8.8.8.8              # Internet
   ping -c 4 google.com           # DNS resolution + internet
   ```

4. **Test package installation:**
   ```bash
   sudo apt update
   sudo apt install curl
   curl -I https://www.google.com
   ```

**Success criteria:**
- ✓ VM receives DHCP IP in 10.21.0.x range
- ✓ Can ping pfSense gateway (10.21.0.254)
- ✓ Has internet connectivity (can ping 8.8.8.8)
- ✓ DNS resolution works (can ping google.com by name)
- ✓ Can download and install packages from Debian repos

## Results

Successfully completed infrastructure deployment:

**pfSense Firewall:**
- ✓ Installed with WAN, management (MGM), and VM trunk (VMNET) interfaces
- ✓ WAN connectivity verified (can reach internet)
- ✓ VLAN 210 created on VMNET interface with gateway 10.21.0.254
- ✓ DHCP server operational for VLAN 210 (range 10.21.0.1-253)
- ✓ Firewall rules allowing traffic for testing

**Proxmox Hypervisor:**
- ✓ Installed with GUI on management network (172.31.80.21)
- ✓ VLAN-aware bridge (vmnets) configured and connected to stuVmNet
- ✓ ZFS mirror storage pool created for VM storage
- ✓ Debian installation ISO downloaded and ready

**Test VM:**
- ✓ Debian VM deployed on VLAN 210
- ✓ Received DHCP IP address (10.21.0.x)
- ✓ Full internet connectivity through pfSense
- ✓ DNS resolution functional
- ✓ Successfully installed packages from internet repositories

## Troubleshooting Tips

**pfSense WAN offline:**
- Verify IP configuration: 172.31.90.21/24
- Check gateway: 172.31.90.254
- Ensure correct physical interface assigned to WAN

**VMs can't get DHCP:**
- Verify VLAN tag matches on both pfSense (210) and VM network adapter
- Check DHCP enabled on pfSense for correct interface (VM_NET/OPT2)
- Verify vmnets bridge is VLAN-aware in Proxmox
- Check pfSense firewall rules allow DHCP (UDP 67-68)

**No internet access from VMs:**
- Verify pfSense WAN gateway is online
- Check firewall rules on VM_NET interface
- Test pfSense can ping internet: Diagnostics > Ping > 8.8.8.8
- Verify NAT is enabled on WAN interface (should be automatic)

**Can't access Proxmox GUI:**
- Verify IP from jump server: ping 172.31.80.21
- Check certificate warning accepted in browser
- Verify correct port: :8006
- Try accessing from Proxmox shell: `ip addr` to confirm IP