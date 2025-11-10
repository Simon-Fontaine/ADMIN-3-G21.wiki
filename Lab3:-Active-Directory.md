**Group:** 21

**Contributors:** FONTAINE Simon, PATUREAU Bastien, DELIME Thibault, HAUSMAN Pierre-Alexandre

**Last Updated:** 10 November 2025

***

## Scope and Overview

This document describes the Active Directory lab environment, including installation, configuration, and management steps for a domain controller on Windows Server 2025:

- Deployment of a Windows Server 2025 VM as domain controller (DC)
- Static network setup and system parameters (hostname, timezone)
- Installation of Active Directory Domain Services (AD DS) and DNS roles
- Server promotion as domain controller with a .lab domain
- Management of AD objects via Active Directory Users and Computers (ADUC) console
- Client configuration to join the domain and connectivity testing

***

## Topology Summary

The setup includes:

- One Windows Server 2025 VM configured as domain controller (named DC01)
- One Windows client VM joined to the domain
- Static IP configuration on the DC: 10.21.0.101, DNS: 10.21.0.101
- Two separate subnets for server and client isolation
- Installation of required virtio drivers for the Windows VM

***

## Addressing Plan

| Appliance            | IP Address      |
| :------------------- | :------------- |
| DC01 (Domain Controller) | 10.21.0.101 |
| DNS Server (on DC01) | 10.21.0.101    |
| Client Workstation   | DHCP or static in a different subnet |

***

## Roles and Naming

- **DC01**: Windows Server 2025 domain controller
- **Client**: Windows workstation joined to the domain
- **Domain Name**: .lab (e.g., example.lab)

***

## Active Directory Deployment Procedures

### Windows Server 2025 Installation and Preparation

1. Install Windows Server 2025 on your VM.
2. Install virtio drivers from the D: disk (if required for virtual hardware).
3. Set the server name to "DC01".
4. Set the timezone to Brussels.
5. Assign a static IP: 10.21.0.101.
6. Set the DNS address to 10.21.0.101 (i.e., the server itself).

### Installing AD DS and DNS Roles

1. Open Server Manager.
2. Go to **Manage > Add Roles and Features**.
3. Select and install **Active Directory Domain Services**.
4. Also install **DNS Server** in the same wizard.

### Promoting the Server to Domain Controller

1. After installing roles, promote the server as a domain controller.
2. Choose a domain name in the .lab TLD (e.g., example.lab).
3. Reboot the server after promotion.

### Post-installation Verification

1. Open Command Prompt.
2. Run the following commands:
   - `dcdiag`
   - `dcdiag /test:DNS`
3. Explore both **DNS** and **Active Directory Users and Computers (ADUC)** consoles.

### Managing Active Directory via ADUC

1. In Server Manager, open **Tools > Active Directory Users and Computers**.
2. Create Organizational Units (OUs) to structure AD objects:
   - users
   - groups
   - computers
3. Create a user (your name) in the "users" OU.
4. Create a group named "students" in the "groups" OU.
5. Add the created user to the "students" group.

### Client Workstation Setup

1. Configure the client to use the AD server as its DNS server.
2. Join the client workstation to your .lab domain.
3. Verify that the client appears in the "computers" OU in ADUC.
4. Test logging in with the user account you created.

***

## Advanced Configuration and Management

- Deploy GPOs to:
  - Configure NTP settings
  - Set a password complexity policy
  - Allow RDP connections for all members of the "students" group
<img width="1800" height="1130" alt="Screenshot_2025-11-10_at_15 03 00" src="https://github.com/user-attachments/assets/dec9a5b7-5f1a-4077-998f-3e59839f10bb" />

