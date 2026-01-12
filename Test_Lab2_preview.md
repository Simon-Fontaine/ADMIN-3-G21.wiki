# Lab 2: Proxmox Clustering \& Shared Storage Configuration

***

## 1. Laboratory Objectives

This laboratory exercise focused on establishing a high-availability Proxmox cluster architecture consisting of two hypervisor nodes. The primary objectives included configuring shared storage via iSCSI and LVM technologies, and implementing seamless live virtual machine migration capabilities between cluster nodes.

***

## 2. Infrastructure Deployment

### 2.1 Second Hypervisor Installation

The second Proxmox hypervisor `hyp0202` was deployed following the identical installation methodology documented in Lab 1. A second Debian virtual machine was provisioned on the newly installed hypervisor using the established procedures from the previous laboratory.


## 3. Network Architecture Configuration

### 3.1 Dedicated Network Bridges

Three specialized network bridges were configured on both hypervisors to segregate traffic types:


| Bridge Type | Purpose | hyp0201 IP | hyp0202 IP | Notes |
| :-- | :-- | :-- | :-- | :-- |
| SAN Bridge | High-speed storage communication | 10.250.0.21/24 | 10.250.0.121/24 | MTU 9000 |
| Migration Bridge | Live VM migration traffic | 10.250.1.21/24 | 10.250.1.121/24 | Cluster network |
| VM Network Bridge | Virtual machine traffic | No IP | No IP | VLAN-aware |

The SAN bridge was configured with an MTU of 9000 to optimize storage transfer performance. The migration bridge was designated as the cluster communication network to prevent interference with management and storage operations.

***

## 4. Cluster Implementation

### 4.1 Cluster Creation

A Proxmox cluster was initialized on the primary hypervisor `hyp2101` using the migration bridge as the cluster network interface.

### 4.2 Node Addition

After extracting the cluster join credentials from `hyp2101`, the second hypervisor `hyp2102` was successfully added to the cluster. Both nodes became visible and operational within the unified Proxmox cluster management interface.

### 4.3 Migration Network Configuration

The cluster migration settings were configured to exclusively utilize the dedicated migration bridge. This configuration ensures that virtual machine migration traffic operates independently from management and storage communication channels.

***

## 5. Shared Storage Architecture

### 5.1 iSCSI Target Configuration

An iSCSI storage target was integrated into the cluster infrastructure. The iSCSI protocol enables multiple hypervisors to access networked Logical Unit Numbers (LUNs) as if they were locally attached physical storage devices. This shared access capability forms the foundation for live migration by allowing virtual machines to relocate between physical hosts without data transfer.

### 5.2 LVM Storage Layer Implementation

A Logical Volume Manager (LVM) storage layer was created on top of the iSCSI target. LVM provides storage partition management and virtual disk creation capabilities for the cluster. By layering LVM on the iSCSI connection and enabling the "shared" attribute, both Proxmox nodes gained simultaneous management access to the storage volume.

***

## 6. Validation Testing

### 6.1 Network Connectivity Verification

Basic network connectivity was confirmed from a test virtual machine using ICMP ping commands.

### 6.2 Live Migration Testing

A live migration operation was executed to transfer a virtual machine from `hyp2101` to `hyp2102`. During the migration process, network connectivity was monitored through a continuous ping test comprising 90 packets.

**Migration Performance Metrics:**

- Total packets transmitted: 90
- Packets lost: 3
- Packet loss percentage: 3.33%
- Migration status: Successful

The minimal packet loss of 3% during the migration operation demonstrates successful live VM migration implementation. This brief connectivity interruption falls within acceptable parameters for production environments, confirming proper configuration of both the cluster and migration network.

### 6.3 Post-Migration Validation

Following migration completion, the virtual machine was confirmed operational on `hyp2102` with immediate restoration of network connectivity. These results validated successful completion of the clustering and SAN configuration objectives.

***

## 7. Technical Procedures

### 7.1 SAN Integration Process

The shared storage configuration requires a layered approach combining iSCSI and LVM technologies.

**iSCSI Configuration Steps:**

Navigate to `Datacenter > Storage > Add > iSCSI` in the Proxmox GUI. Configure the iSCSI target parameters to establish the network storage connection.

**LVM Configuration Steps:**

Add a new LVM volume through `Datacenter > Storage > Add > LVM`. Select the iSCSI disk as the base storage device. Enable the "Shared" option to permit simultaneous access from both cluster nodes. This configuration creates a functional SAN that integrates both the iSCSI raw block storage and the LVM management layer.

### 7.2 Virtual Machine Migration Procedures

**Pre-Migration Requirements:**

Before initiating migration, all local resources including mounted ISO images and hardware passthrough configurations must be detached from the virtual machine.

**Migration Modes:**

Live Migration (VM powered on): Provides maximum flexibility, allowing migration between different storage types and filesystems while maintaining VM operation.

Offline Migration (VM powered off): Imposes stricter storage compatibility requirements, typically restricting migration between different filesystem types.

**Migration Performance Characteristics:**

For VMs with locally-stored disks, the entire disk contents must transfer across the network, resulting in approximately 3 seconds of connection loss (approximately 3% packet loss).

For VMs with SAN-based storage (LVM), only RAM and CPU register states require transfer, resulting in near-zero downtime (as low as 0.01 seconds), making the transition virtually imperceptible.

### 7.3 Cluster Creation and Node Addition

**Prerequisites:**

Two hypervisors are required, with the joining node containing no existing virtual machines.

**Cluster Creation:**

On the primary hypervisor, navigate to `Datacenter > Cluster > Create Cluster`. After cluster creation, access the join information and copy the provided key.

**Node Addition:**

On the secondary hypervisor, navigate to `Datacenter > Cluster > Join Cluster`. Paste the join key and provide the root password of the primary node to complete the join operation.
