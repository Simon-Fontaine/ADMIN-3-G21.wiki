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
<img alt="Screenshot_2025-11-10_at_15 03 00" src="https://github.com/user-attachments/assets/dec9a5b7-5f1a-4077-998f-3e59839f10bb" />

***

## Questions and Answers

### 1. What does the acronym "fsmo" stand for in this course? Briefly explain the associated concept.

**FSMO** stands for **Flexible Single Master Operations** (also called "operation masters").

**What it means:**

In Active Directory (AD), most changes can be made on any domain controller (DC) - a server that manages the domain. This is called "multi-master replication," meaning multiple servers can make changes.

However, some special tasks must be done by only ONE server at a time to avoid conflicts. These special tasks are called FSMO roles.

**There are 5 FSMO roles:**

**For the entire forest** (a forest = a collection of domains):

- **Schema Master**: The only server allowed to change the AD structure (what types of objects exist)
- **Domain Naming Master**: The only server allowed to add or remove domains

**For each domain** (a domain = a group of computers and users):

- **RID Master**: Gives out unique ID numbers so each user/computer has a unique identifier
- **PDC Emulator**: Handles password changes, keeps time synchronized, and manages Group Policies
- **Infrastructure Master**: Updates information about objects from other domains

**Think of it like:** In a company, most decisions can be made by any manager (multi-master), but some critical decisions (like hiring/firing or changing the budget) need approval from a specific executive (FSMO role).

***

### 2. What is a GPO? What is it for?

**GPO** stands for **Group Policy Object**.

A GPO is like a set of rules that automatically applies settings to computers and users in your domain.

**What it's used for:**

- **Security settings**: Force strong passwords, lock accounts after failed login attempts
- **System configuration**: Set the time server (NTP), configure regional settings, set up printers
- **User experience**: Control desktop wallpapers, map network drives, install software
- **Access control**: Allow or block remote desktop access (RDP)

**Example:** Instead of manually configuring 100 computers to have the same password policy, you create one GPO that applies to all of them automatically.

**How it works:**

GPOs are applied to different levels:

- **Site**: Physical network locations
- **Domain**: Your entire domain
- **OU (Organizational Unit)**: Specific groups like "students" or "computers"

This allows you to apply different rules to different groups of users or computers.

***

### 3. In User Groups, what is the difference between a Security Group and a Distribution Group? What are the possible scopes of a Security Group and what does each scope mean?

#### Security Groups vs Distribution Groups

**Security Groups:**

- Used to give permissions (like access to folders, printers, or RDP)
- Can also be used for email distribution
- **Example**: Create a "Students" security group and give it access to a shared folder

**Distribution Groups:**

- Only used for sending emails to multiple people at once
- Cannot be used to give permissions
- Only useful if you have an email server (like Microsoft Exchange)

**In most cases, you'll use Security Groups.**

***

#### Security Group Scopes

There are 3 types of Security Groups, each with different rules:

**1. Domain Local Group (DLG)**

- **Contains**: Users and groups from anywhere in the forest
- **Gives access to**: Resources only in its own domain
- **Best for**: Giving permissions to local resources like shared folders
- **Example**: "Printer_Users_DLG" group that gives access to a printer in your domain

**2. Global Group (GG)**

- **Contains**: Users and groups from its own domain only
- **Gives access to**: Resources in all domains
- **Best for**: Grouping users with similar roles (like "Students" or "Teachers")
- **Example**: "Students_GG" group containing all student users

**3. Universal Group**

- **Contains**: Users and groups from all domains
- **Gives access to**: Resources in all domains
- **Downside**: Uses more network resources (replication traffic), so use sparingly
- **Best for**: Groups that need to work across multiple domains

***

#### Simple Best Practice: A-G-DL-P Rule

A common approach is:

1. **A**ccounts (Users) -> go into -> **G**lobal Groups
2. **G**lobal Groups -> go into -> **D**omain **L**ocal Groups
3. **D**omain **L**ocal Groups -> get **P**ermissions on resources

**Example:**

- Put student users -> in "Students_GG" (Global Group)
- Put "Students_GG" -> in "SharedFolder_Access_DLG" (Domain Local Group)
- Give "SharedFolder_Access_DLG" -> permission to access the shared folder

This makes management easier, especially in multi-domain environments.