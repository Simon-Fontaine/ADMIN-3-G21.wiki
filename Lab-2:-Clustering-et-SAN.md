**Group:** 21

**Contributors:** FONTAINE Simon, PATUREAU Bastien, DELIME Thibault, HAUSMAN Pierre-Alexandre

**Last Updated:** 3 November 2025

***

## Scope and Overview

This document describes the current lab environment and provides procedures for deploying, operating, and troubleshooting the core infrastructure:

- Two-node Proxmox cluster deployment
- Dedicated interfaces for management, VM migration, and SAN storage
- pfSense firewall protecting VM networks
- Jump host access from the management network

***

## Topology Summary

Our setup consists of:

- Two Proxmox hypervisors in cluster (**hyps2101**, **hyps2102**)
- Segmented networks:
    - **StuMgm:** management and administrator access
    - **StuMig:** dedicated for VM live migration and cluster traffic
    - **StuSAN:** storage backend for VM disks
    - **VMStuNet:** VM network, segmented and firewalled by pfSense
- pfSense firewall to enforce network policies for VMs
- Jump host accessible on the management network

<img width="772" height="406" alt="network diagramme" src="https://github.com/Simon-Fontaine/ADMIN-3-G21/blob/main/network.png" />

<img width="867" height="644" alt="image" src="https://github.com/user-attachments/assets/80f961ff-7c65-417b-bffc-f5058619fc2e" />

***

## Addressing Plan

### StuMgm Network

| Appliance | IP |
| :-- | :-- |
| hyps2101 | 172.31.80.21 |
| hyps2102 | 172.31.80.121 |
| fwns2101 | 172.31.80.221 |
| jmps0001 | 172.31.80.151 |

### StuMig Network

| Appliance | IP |
| :-- | :-- |
| hyps2101 | 10.250.1.21 |
| hyps2102 | 10.250.1.121 |

### VMStuNet Network

| Appliance | IP |
| :-- | :-- |
| zucchini | dhcp |
| mango | dhcp |

### StuSAN Network

| Appliance | IP |
| :-- | :-- |
| hyps2101 | 10.250.0.21 |
| hyps2102 | 10.250.0.121 |
| SAN | 10.250.0.205 |

***

## Roles and Naming

- **hyps2101**, **hyps2102**: Proxmox VE nodes
- **fwns2101**: pfSense firewall for VM networks
- **jmps0001**: jump host for administrative access
- **zucchini**, **mango**: example VMs hosted on VMStuNet

***

## Proxmox Cluster Procedures

### Cluster Creation

To form the Proxmox cluster:

1. On first node:  
   - Navigate to **Datacenter > Cluster > Create cluster**
   - Save generated credentials

2. On second node:  
   - Use saved credentials to **join** the cluster

### Dedicated Migration Network Setup

- Go to **Datacenter > Options > Migration Settings**
  - Set **Type:** Secure
  - Set **Network:** 10.250.1.0/24

- On each node (**Node > System > Network**), verify **vmbr1** IPs for migration traffic

***

## Storage (SAN) Configuration Procedures

To provision shared storage for VMs:

- **Datacenter > Storage > Add > iSCSI**
  - **Portal:** 10.250.0.205
  - **Nodes:** Select both (hyps2101, hyps2102)

- **Datacenter > Storage > Add > LVM**
  - **Base storage:** iSCSI LUN volume group
  - **Pool name:** vmdata
  - **Content:** Disk image, Container

