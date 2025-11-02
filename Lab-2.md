### Scope and Overview

This document captures the current environment and provides procedures to deploy, operate, and troubleshoot:

- Two-node Proxmox cluster.
- Dedicated interfaces for management, VM migration, and SAN storage.
- pfSense firewall protecting VM networks.
- Jump host access from the management network.


### Topology Summary

- Two Proxmox hypervisors in a cluster: hyps2101 and hyps2102.
- Segmented networks:
    - StuMgm: management and admin access.
    - StuMig: live migration and cluster traffic tuning.
    - StuSAN: storage backend for VM disks.
    - VMStuNet: VM network behind pfSense.
- pfSense firewall provides segmentation and policy enforcement for VMs.
- Jump host on the management network for controlled access.

![network diagramme](https://github.com/Simon-Fontaine/ADMIN-3-G21/blob/main/network.png)


### Addressing Plan

#### StuMgm

| Appliance | IP |
| :-- | :-- |
| hyps2101 | 172.31.80.21 |
| hyps2102 | 172.31.80.121 |
| fwns2101 | 172.31.80.221 |
| jmps0001 | 172.31.80.151 |


#### StuMig

| Appliance | IP |
| :-- | :-- |
| hyps2101 | 10.250.1.21 |
| hyps2102 | 10.250.1.121 |


#### VMStuNet

| Appliance | IP |
| :-- | :-- |
| zucchini | dhcp |
| mango | dhcp |



#### StuSAN

| Appliance | IP |
| :-- | :-- |
| hyps2101 | 10.250.0.21 |
| hyps2102 | 10.250.0.121 |
| SAN | 10.250.0.205 |


### Roles and Naming

- hyps2101, hyps2102: Proxmox VE nodes.
- fwns2101: pfSense firewall for VM networks.
- jmps0001: jump host for administrative access from StuMgm.
- zucchini, mango: example VMs on VMStuNet.

### Proxmox Cluster Procedures

#### Create the Cluster

 - Datacenter > Cluster > Create cluster > copy all the credentials > go to second Hyp and use the credentials to join the cluster


#### Set Dedicated Migration Network

- Datacenter > Options > Migration Settings:
    - Type: Secure.
    - Network: 10.250.1.0/24.
- Node > System > Network: confirm vmbr1 IPs.

### Storage (SAN) Procedures


Proxmox storage configuration:

- Datacenter > Storage > Add > iSCSI:
    - Portal: 10.250.0.205.
    - Nodes: both.
- Datacenter > Storage > Add > LVM:
    - Base storage: the iSCSI LUN VG.
    - pool name: vmdata.
    - Content: Disk image, Container.

