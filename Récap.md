## ZFS

### Principe

ZFS est à la fois un **gestionnaire de volumes** et un **système de fichiers**. Il contrôle toute la chaîne du stockage afin de garantir l’intégrité des données.

### Concepts clés

* **Pool** : ensemble de disques physiques.
* **Vdev** : groupe de disques (mirror, raidz).
* **Dataset** : système de fichiers ZFS.
* **Zvol** : volume bloc (pour VM).

### Avantages

* Checksums et auto-réparation.
* Snapshots instantanés.
* Compression et déduplication.

**Phrase orale :**

> ZFS garantit l’intégrité des données en contrôlant le stockage du disque jusqu’au fichier.

---

## LVM

### Principe

LVM est une **couche d’abstraction** entre les disques physiques et les systèmes de fichiers.

### Structure

Disque → PV (Physical Volume) → VG (Volume Group) → LV (Logical Volume) → FS.

### Avantages

* Extension à chaud.
* Flexibilité (redimensionnement aisé).
* Standard Linux.

**Phrase orale :**

> LVM permet de séparer le stockage physique du stockage logique pour plus de flexibilité.

---

## Cluster Proxmox

### Principe

Regroupement de plusieurs serveurs (nœuds) pour une **gestion centralisée** et le partage de ressources.

### Concepts clés

* **Quorum** : Nombre minimal de votes nécessaires pour fonctionner (Majorité = N/2 + 1).
* **Corosync** : Protocole réseau de communication du cluster.
* **HA (High Availability)** : Redémarrage automatique des VM si un nœud tombe.

### Ajout d'un nœud

* Le nœud doit être **vide** (pas de VM).
* Commande : `pvecm add <IP_DU_CLUSTER>`.

**Phrase orale :**

> Le cluster unifie la gestion des hyperviseurs et permet la haute disponibilité.

---

## Stockage Partagé (SAN)

### Principe

Stockage externe (via iSCSI/NFS) accessible par **tous les nœuds** du cluster simultanément.

### Configuration Proxmox (iSCSI + LVM)

Pour utiliser un SAN en mode bloc dans un cluster :

1. **Couche iSCSI** : Connexion au serveur.
* *Option critique :* Décocher **"Use LUNs directly"** (pour permettre la gestion par LVM).


2. **Couche LVM** : Création des disques VM.
* *Option critique :* Cocher **"Shared"** (indispensable pour la migration).



### Avantages

* **Live Migration** : Déplacement de VM sans coupure.
* **Indépendance** : Les données ne sont pas liées au serveur physique.

**Phrase orale :**

> Le SAN permet aux nœuds de voir les mêmes données, rendant possible la migration à chaud.

---

## Active Directory

### Principe

Active Directory est un **service d’annuaire centralisé** (LDAP + Kerberos).

### Éléments

* **Domaine** : Frontière de sécurité.
* **DC (Domain Controller)** : Serveur qui héberge l'AD.
* **OU** : Conteneur pour organiser les objets.

### Points clés

* Authentification unique (SSO).
* Dépendance critique au **DNS**.
* Réplication multi-maîtres.

**Phrase orale :**

> Active Directory centralise l’identité et les droits dans un environnement Windows.

---

## Rôles FSMO (dont PDC)

### Principe

Bien que l'AD soit "multi-maîtres", 5 tâches spécifiques nécessitent un maître unique : les rôles **FSMO**.

### Le rôle PDC Emulator

C'est le rôle le plus sollicité. Il gère :

* La **synchronisation du temps** (Time Server).
* Les **mots de passe** (reçoit les changements en priorité).
* Le verrouillage des comptes.
* L'édition des GPO par défaut.

**Phrase orale :**

> Le PDC Emulator est le gardien du temps et des mots de passe du domaine.

---

## GPO (Group Policy Objects)

### Principe

Les **GPO** appliquent des **règles de configuration** aux utilisateurs et ordinateurs.

### Ordre d’application (LSDOU)

**L**ocal → **S**ite → **D**omaine → **OU** (La dernière appliquée gagne).

### Concepts clés

* **Héritage** : Les règles descendent l'arborescence.
* **Loopback** : Appliquer une config utilisateur selon l'ordinateur utilisé.

**Phrase orale :**

> Les GPO automatisent la sécurité et la configuration du parc informatique.




<h2>Overview</h2>

This lab focused on deploying and configuring a complete Active Directory infrastructure on Windows Server 2025 within our Proxmox cluster. The goal was to set up a Domain Controller (DC) with integrated DNS, DHCP, and File Services, then join a client workstation to the domain and implement centralized management through Group Policy Objects (GPOs).




<h2>Prerequisites and Storage Configuration</h2>

### Storage Issue and Resolution

Before starting the lab, we encountered a critical issue with our existing ZFS storage taking up too much space. According to the lab instructions, we needed to store relatively large ISO files (Windows Server 2025 and VirtIO drivers).

**Problem**: The existing ZFS storage on local disks was consuming significant space and wasn't suitable for large ISOs.

![1](https://github.com/NicoHoed/Admin-III/blob/main/doc/3-1.png)

![2](https://github.com/NicoHoed/Admin-III/blob/main/doc/3-2.png)

### Creating Directory Storage

We created a new Directory storage at the hypervisor level (not Datacenter level, since we're in a cluster):

![3](https://github.com/NicoHoed/Admin-III/blob/main/doc/3-3.png)

We needed two ISOs for this lab:

- Windows Server 2025
- VirtIO drivers for Windows (`virtio-win.iso`) from https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso

![4](https://github.com/NicoHoed/Admin-III/blob/main/doc/3-4.png)

![5](https://github.com/NicoHoed/Admin-III/blob/main/doc/3-5.png)




<h2>Virtual Machine Creation</h2>

![6](https://github.com/NicoHoed/Admin-III/blob/main/doc/3-6.png)

![7](https://github.com/NicoHoed/Admin-III/blob/main/doc/3-7.png)

![8](https://github.com/NicoHoed/Admin-III/blob/main/doc/3-8.png)

![9](https://github.com/NicoHoed/Admin-III/blob/main/doc/3-9.png)

⚠️ **Critical Note**: We initially tried using OVMF (UEFI) but encountered boot issues. Switching resolved all boot problems :

![10](https://github.com/NicoHoed/Admin-III/blob/main/doc/3-10.png)




<h2>Windows Server Installation</h2>

### Installing Windows Server 2025

We started the VM and launched the Windows Server 2025 installer.

![11](https://github.com/NicoHoed/Admin-III/blob/main/doc/3-11.png)

![12](https://github.com/NicoHoed/Admin-III/blob/main/doc/3-12.png)

### Drivers

During installation, the installer couldn't detect the 50GB disk because Windows doesn't include drivers natively.

**Solution**: 

![13](https://github.com/NicoHoed/Admin-III/blob/main/doc/3-13.png)

![14](https://github.com/NicoHoed/Admin-III/blob/main/doc/3-14.png)

![15](https://github.com/NicoHoed/Admin-III/blob/main/doc/3-15.png)

Installation took approximately 15-20 minutes.

![16](https://github.com/NicoHoed/Admin-III/blob/main/doc/3-16.png)

### Post-Installation VirtIO Drivers

After installing Windows, we spent a long time debugging Wi‑Fi and driver issues :

![17](https://github.com/NicoHoed/Admin-III/blob/main/doc/3-17.png)

![18](https://github.com/NicoHoed/Admin-III/blob/main/doc/3-18.png)

![19](https://github.com/NicoHoed/Admin-III/blob/main/doc/3-19.png)

After hours of troubleshooting and exploring all the Windows menus, we realized that we had forgotten to specify VLAN 20 there :

![20](https://github.com/NicoHoed/Admin-III/blob/main/doc/3-20.png)




<h2>Domain Controller Configuration</h2>

### Basic Server Configuration

#### Renaming the Server

```powershell
# Rename server
Rename-Computer -NewName "DC-LAB01" -Restart
```

#### Network Configuration

We configured a static IP:

```powershell
# Configure static IP
$InterfaceName = "Ethernet"
Remove-NetIPAddress -InterfaceAlias $InterfaceName -Confirm:$false -ErrorAction SilentlyContinue
Remove-NetRoute -InterfaceAlias $InterfaceName -Confirm:$false -ErrorAction SilentlyContinue

New-NetIPAddress -InterfaceAlias $InterfaceName -IPAddress 10.2.0.10 -PrefixLength 24 -DefaultGateway 10.2.0.254

# Configure DNS to point to itself
Set-DnsClientServerAddress -InterfaceAlias $InterfaceName -ServerAddresses "127.0.0.1"

# Verify
Get-NetIPAddress -InterfaceAlias $InterfaceName
Get-DnsClientServerAddress -InterfaceAlias $InterfaceName
```

#### Time Zone Configuration

```powershell
Set-TimeZone -Id "Romance Standard Time"
Get-TimeZone
```

#### Firewall (Disabled for Lab)

```powershell
Set-NetFirewallProfile -Profile Domain,Public,Private -Enabled False
Get-NetFirewallProfile | Select-Object Name, Enabled
```

### Installing Server Roles

We installed all required roles using PowerShell:

```powershell
# Install Active Directory Domain Services
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools

# Install DNS Server
Install-WindowsFeature -Name DNS -IncludeManagementTools

# Install DHCP Server
Install-WindowsFeature -Name DHCP -IncludeManagementTools

# Install File Server
Install-WindowsFeature -Name FS-FileServer -IncludeManagementTools
```

Installation took about 2-5 minutes.

![alt](https://github.com/NicoHoed/Admin-III/blob/main/doc/Screenshot%202025-11-23%20at%2017.56.42.png)

### Promoting to Domain Controller

We promoted the server as a Domain Controller with our chosen domain name:

```powershell
Install-ADDSForest `
  -DomainName "grp2_hyps1.lab" `
  -DomainNetbiosName "GRP2HYPS1" `
  -InstallDns `
  -SafeModeAdministratorPassword (ConvertTo-SecureString "Password123!" -AsPlainText -Force) `
  -Force
```

Parameters used:
- **DomainName**: grp2_hyps1.lab (DNS domain name, using .lab TLD as instructed)
- **DomainNetbiosName**: GRP2HYPS1 (NetBIOS name)
- **InstallDns**: Automatic DNS installation and configuration
- **SafeModeAdministratorPassword**: DSRM (Directory Services Restore Mode) password

The promotion took 3-5 minutes and **automatically restarted** the server.

### Post-Promotion Login

After reboot, we logged in with:
- Username: `GRP2HYPS1\Administrator`
- Password: `*****`

### Verifying Active Directory Installation

```powershell
# Complete AD diagnostic
dcdiag

# DNS-specific test
dcdiag /test:DNS

# Check FSMO roles
netdom query fsmo

# Verify domain
Get-ADDomain | Select-Object Name, Forest, DomainMode, NetBIOSName

# Verify domain controller
Get-ADDomainController | Select-Object Name, IPv4Address, IsGlobalCatalog
```

**Expected results**:[1][4]
- dcdiag: All tests "passed"
- FSMO: All 5 roles on DC-LAB01
- Domain: grp2_hyps1.lab with NetBIOS GRP2HYPS1




<h2>DHCP Configuration</h2>

### Configuring DHCP Server

We configured the DHCP server according to lab requirements:

```powershell
# Authorize DHCP server in Active Directory
Add-DhcpServerInDC -DnsName "DC-LAB01.grp2_hyps1.lab" -IPAddress 10.2.0.10

# Create DHCP scope
Add-DhcpServerv4Scope `
  -Name "Lab-Clients" `
  -StartRange 10.2.0.101 `
  -EndRange 10.2.0.111 `
  -SubnetMask 255.255.255.0 `
  -State Active

# Configure DHCP options (Gateway, DNS, Domain)
Set-DhcpServerv4OptionValue -ScopeId 10.2.0.0 `
  -Router 10.2.0.254 `
  -DnsServer 10.2.0.10 `
  -DnsDomain "grp2_hyps1.lab"

# Verify configuration
Get-DhcpServerv4Scope
Get-DhcpServerv4OptionValue -ScopeId 10.2.0.0
```

**DHCP Configuration**:
- Scope: 10.2.0.101 - 10.2.0.111
- Gateway (Router): 10.2.0.254
- DNS Server: 10.2.0.10 (DC itself)
- DNS Domain: grp2_hyps1.lab




<h2>Active Directory Structure</h2>

### Creating Organizational Units (OUs)

Following the lab instructions, we created three OUs:

```powershell
# Create Users OU
New-ADOrganizationalUnit -Name "Users" -Path "DC=grp2_hyps1,DC=lab"

# Create Groups OU
New-ADOrganizationalUnit -Name "Groups" -Path "DC=grp2_hyps1,DC=lab"

# Create Computers OU
New-ADOrganizationalUnit -Name "Computers" -Path "DC=grp2_hyps1,DC=lab"

# Verify
Get-ADOrganizationalUnit -Filter * | Select-Object Name, DistinguishedName
```

### Creating Users

We created a user account in our name as instructed:

```powershell
# Create user
New-ADUser -Name "Melmzn" `
  -GivenName "Melmzn" `
  -Surname "MOHAMED" `
  -SamAccountName "melmzn" `
  -UserPrincipalName "melmzn@grp2_hyps1.lab" `
  -Path "OU=Users,DC=grp2_hyps1,DC=lab" `
  -AccountPassword (ConvertTo-SecureString "Password123!" -AsPlainText -Force) `
  -Enabled $true `
  -PasswordNeverExpires $true

# Verify
Get-ADUser -Identity "melmzn" | Select-Object Name, SamAccountName, UserPrincipalName, Enabled
```

### Creating Groups

We created the "Students" security group as required:

```powershell
# Create Students group (Global Security Group)
New-ADGroup -Name "Students" `
  -GroupScope Global `
  -GroupCategory Security `
  -Path "OU=Groups,DC=grp2_hyps1,DC=lab"

# Add user to group
Add-ADGroupMember -Identity "Students" -Members "melmzn"

# Verify
Get-ADGroupMember -Identity "Students"
Get-ADUser -Identity "melmzn" -Properties MemberOf | Select-Object Name, MemberOf
```




<h2>Client Configuration and Domain Join</h2>

### Client Network Configuration

#### Critical Issue: VLAN Tag (Again)

**Problem**: When trying to join the domain, the domain join menu was grayed out and we couldn't connect to the DC.

**Cause**: We forgot to configure the **VLAN Tag 20** on CLIENT-LAB01 as well.

**Solution**:
1. Proxmox → VM 4023 → Hardware → Network Device → Edit
2. Set **VLAN Tag: 20**
3. Restarted the VM

> This was our second time making this mistake

#### Renaming the Client

```powershell
Rename-Computer -NewName "CLIENT-LAB01"
```

#### DNS Configuration

We configured the client to use DHCP but manually set the DNS to point to our DC:

```powershell
# Enable DHCP
Set-NetIPInterface -InterfaceAlias "Ethernet" -Dhcp Enabled

# Configure DNS manually (pointing to DC)
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses "10.2.0.10"

# Verify
Get-NetIPAddress -InterfaceAlias "Ethernet"
Get-DnsClientServerAddress -InterfaceAlias "Ethernet"
```

#### Connectivity Tests

Before joining the domain, we verified connectivity:

```powershell
# Ping DC by IP
Test-Connection -ComputerName 10.2.0.10 -Count 2

# DNS resolution of domain
nslookup grp2_hyps1.lab

# DNS resolution of DC
nslookup DC-LAB01.grp2_hyps1.lab

# Test LDAP port
Test-NetConnection -ComputerName 10.2.0.10 -Port 389
```

All tests passed

### Joining the Domain

We joined the domain using PowerShell:

```powershell
# Join domain (prompts for credentials and restarts)
Add-Computer -DomainName "grp2_hyps1.lab" -Credential (Get-Credential) -Restart
```

The system automatically restarted after successful domain join.

### Testing Domain User Login

After reboot, we tested logging in with our domain user:

1. On login screen, clicked **Other user**
2. Entered credentials
3. **Login successful**

**Verification**:
```powershell
# Check logged-in account
whoami
# Result: grp2hyps1\melmzn

# Check domain membership
(Get-WmiObject -Class Win32_ComputerSystem).Domain
# Result: grp2_hyps1.lab

# Check group membership
whoami /groups
# Should include: GRP2HYPS1\Students
```

### Moving Computer to Computers OU

By default, computers are placed in the built-in "Computers" container (not an OU). We moved CLIENT-LAB01 to our custom OU:

On **DC-LAB01**, in Active Directory Users and Computers (ADUC):
1. Navigate to **grp2_hyps1.lab** → **Computers** container
2. Found **CLIENT-LAB01**
3. Right-click → Move...
4. Selected **OU=Computers**
5. OK




<h2>Group Policy Configuration</h2>

### Understanding GPOs

Group Policy Objects (GPOs) allow centralized management of users and computers. We created three GPOs as required by the lab.

### GPO 1: Password Complexity Policy

We configured a password policy for the domain:

1. Opened **Group Policy Management** console
2. Created new GPO named **"Password Policy"**
3. Linked to **grp2_hyps1.lab** domain
4. Edited GPO:
   - Computer Configuration → Policies → Windows Settings → Security Settings → Account Policies → Password Policy
   - Configured:
     - Minimum password length: **8 characters**
     - Password must meet complexity requirements: **Enabled**
     - Enforce password history: **5 passwords**
     - Maximum password age: **90 days**

### GPO 2: NTP Configuration

We configured time synchronization for all domain computers:

1. Created new GPO named **"NTP Configuration"**
2. Linked to domain
3. Edited GPO:
   - Computer Configuration → Policies → Administrative Templates → System → Windows Time Service → Time Providers
   - Configured:
     - Configure Windows NTP Client: **Enabled**
     - NtpServer: **time.windows.com,0x9**
     - Type: **NTP**

### GPO 3: Allow RDP for Students

We enabled Remote Desktop access for the Students group:

1. Created new GPO named **"Allow RDP for Students"**
2. Linked to **OU=Computers**
3. Edited GPO:
   - Computer Configuration → Policies → Windows Settings → Security Settings → Restricted Groups
   - Added **GRP2HYPS1\Students** to **Remote Desktop Users** group

**Testing RDP**:
```powershell
# On CLIENT-LAB01, verify Students group is in Remote Desktop Users
Get-LocalGroupMember -Group "Remote Desktop Users"

# Force GPO update
gpupdate /force

# From another machine, test RDP connection
mstsc /v:CLIENT-LAB01.grp2_hyps1.lab
```

### Verifying GPO Application

```powershell
# On CLIENT-LAB01, check applied GPOs
gpresult /r

# Generate detailed HTML report
gpresult /h C:\gpo_report.html

# Check specific GPO
Get-GPResultantSetOfPolicy -ReportType Html -Path C:\rsop.html
```




<h2>Final Configuration Summary</h2>

### Group Policy Objects

**GPO 1: Password Policy** (Linked to domain)
- Minimum length: 8 characters
- Complexity: Enabled
- History: 5 passwords
- Max age: 90 days

**GPO 2: NTP Configuration** (Linked to domain)
- NTP Server: time.windows.com
- Type: NTP

**GPO 3: Allow RDP for Students** (Linked to OU=Computers)
- Students → Remote Desktop Users




<h1>Tips, Troubleshooting & FAQ</h1>


<h2>How can I manage the windows server ?</h2>

This is the win-serv machine :

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/32-1.png)

When you log in, you should see this dashboard which is usefull to configure and manage everything :

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/32-2.png)

You can acces a lot of tools using the `Tools` button :

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/32-3.png)

In the `Active Directory Users and Computers` tool. You can see our windows client machine :

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/32-16.png)




<h2>How to add an OU (organizational Unit) ?</h2>

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/32-14.png)




<h2>How to add a user ?</h2>

With the `Active Directory Users and Computers` tool. You can see all of the users :

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/32-4.png)

To create a new one, you can do this :

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/32-5.png)

Then you enter the user informations :

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/32-6.png)

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/32-7.png)

You can see the user has been added successfully :

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/32-8.png)




<h2>How can I add a user to a group ?</h2>

You can see in the Groups OU (Organizational Units) that we already have a `Students` group :

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/32-9.png)

To add a user to this group, you should go in the Users OU, then, right click on the user and select `Add to a group...`

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/32-10.png)

Then you can enter the object name (the `Students` group) :

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/32-11.png)

You can see that the user was successfully added to the group :

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/32-12.png)

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/32-13.png)




<h2>How to create a new group ?</h2>

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/32-15.png)




<h2>How to manage Group Policy ?</h2>

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/32-17.png)

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/32-18.png)

Here, i'm gonna create a `test` group policy. You can go to security settings > account policies and change settings about passwords and accounts.

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/32-19.png)

This is an exemple of password policy :

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/32-20.png)




<h2>Lab questions</h2>

### 1. What does the acronym "FSMO" stand for? Briefly explain the associated concept.

FSMO stands for **Flexible Single Master Operations**

Active Directory typically uses a multi-master model where any Domain Controller (DC) can make changes.
However, for certain critical tasks where conflicts would be disastrous, a single DC is designated as the "Master" to handle that specific role. There are five FSMO roles (such as Schema Master or PDC Emulator) distributed across the forest and domain.

### 2. What is a GPO? What is it for?

GPO stands for **Group Policy Object**

It is a collection of settings that allow administrators to centrally manage and enforce configurations for users and computers in an AD.

GPOs are used to automate security settings (like password complexity), deploy software, or restrict user actions (like allowing RDP access for specific groups)

### 3. In User Groups, what is the difference between a Security Group and a Distribution Group? What are the possible scopes and their meanings?

- **Security Group:** Used to assign permissions to shared resources (files, printers, or RDP access) and can also be used as email distribution lists.
    
- **Distribution Group:** Used strictly for email distribution lists; they cannot be used to assign security permissions to resources.


<h2>Overview</h2>

In this lab, we focused on understanding the practical operation and impact of **FSMO (Flexible Single Master Operations)** roles within an Active Directory infrastructure. We set up our environment using Windows Server 2022/2025 virtualized on Proxmox.

Our main goals for this session were to:
- Deploy two domain controllers (`DC-LAB01` and `dcss0202`) on the `grp2_hyps1.lab` domain.
- Verify how the FSMO roles were initially distributed.
- **Simulate a failure** of the master DC to observe exactly what stops working.
- Document and perform a clean **failover** procedure for specific roles.



<h2>Initial Setup & FSMO Roles</h2>

We started by configuring our two Domain Controllers for the `grp2_hyps1.lab` domain:
<img alt="Capture d&#39;écran 2025-11-22 092552" src="https://github.com/user-attachments/assets/9ac63588-f954-4ae0-a5f3-a5e0696ef79b" />

* **Primary DC:** `DC-LAB01` (10.2.0.10)
* **Secondary DC:** `dcss0202` (10.2.0.11)

To establish a baseline before our failure simulations, we checked the current role holders using the command `netdom query fsmo`. As expected for a fresh installation, **DC-LAB01** held all five roles initially:
<img alt="image" src="https://github.com/user-attachments/assets/6cc5c84e-98ec-4502-adb1-72bcb558008b" />

* Schema Master
* Domain Naming Master
* PDC Emulator
* RID Master
* Infrastructure Master

Before proceeding, we also verified that Active Directory replication was healthy between the two controllers using `repadmin /replsummary`. Everything was fully operational.




<h2>Scenario 1: Schema Master</h2>

**Context**
The **Schema Master** is the gatekeeper of the Active Directory structure. Since there is only **one** Schema Master per forest, we wanted to verify that the schema becomes read-only when this specific controller is down.

**Our Test**
1. We simulated a failure by shutting down the primary DC (`DC-LAB01`) in Proxmox.
<img alt="image" src="https://github.com/user-attachments/assets/01aea68f-0858-422b-8da6-fc9e1e057c4d" />


2. We logged into the secondary DC (`dcss0202`) with the `Administrator@grp2_hyps1.lab` account.
3. We opened **ADSI Edit** and attempted to create a new attribute in the Schema partition.

**Observations**
The system immediately blocked the operation. We received an error message stating that "this controller is not the schema master," confirming that `dcss0202` could not authorize the change on its own.



**Analysis**
This experiment confirms that the Schema Master role is strictly enforced. Without it, the AD structure is "frozen"—no new classes or attributes can be added. However, this did not impact standard network operations for existing users.




<h2>Scenario 2: Domain Naming Master</h2>

**Scenario Description**
The **Domain Naming Master** is responsible for maintaining the uniqueness of domain names across the forest. Our goal was to determine if daily operations or forest structural changes would be affected by its absence.

**Procedure Performed**
We performed a comparative test on the secondary controller, `dcss0202`:
1. **Baseline:** While `DC-LAB01` was online, we launched the "Active Directory Domains and Trusts" console and started the wizard to create a new child domain. The wizard successfully contacted the master to verify name uniqueness.
2. **Simulation:** We then shut down `DC-LAB01` via Proxmox to simulate a total failure of the role holder.
<img alt="image" src="https://github.com/user-attachments/assets/0d2c452f-58e4-47ed-a4a4-6d0f2a7c9292" />

3. **Test:** We re-attempted the exact same domain creation procedure from `dcss0202`.
<img alt="image" src="https://github.com/user-attachments/assets/f629284c-a266-4c04-842d-40fcd3ffc2b8" />

**Observations**
The wizard failed almost immediately during the second attempt. It displayed an error message indicating that the Domain Naming Master could not be contacted.
<img alt="image" src="https://github.com/user-attachments/assets/8397d024-31f3-448b-be55-f4c3a3fcb4f4" />

However, we noted that operations within the existing `grp2_hyps1.lab` domain (like browsing users or computers) continued to function without issues.

**Analysis**
This test highlights that the Domain Naming Master is not critical for minute-by-minute operations. Its failure effectively **freezes the forest topology**—preventing the addition or removal of domains—but does not impact authentication or GPOs within existing domains. In a production environment, this allows time to plan a role seizure rather than rushing a fix.




<h2>Scenario 3: RID Master</h2>

### Scenario Description

The **RID Master** (Relative ID Master) is a domain-level FSMO role that plays a crucial logistical role: it distributes "blocks" of RIDs to all domain controllers. These RIDs are essential because every time a security object (like a user, group, or computer) is created, it needs a unique SID. This SID is made up of the Domain SID plus a unique RID.

The RID Master ensures that two different DCs never receive the same range of RIDs, preventing SID conflicts. If this role becomes unavailable for too long, the domain controllers will eventually run out of their local RID "stock" and will be unable to create new accounts.

In our lab setup, `DC-LAB01.grp2_hyps1.lab` initially held this role for the `grp2_hyps1.lab` domain, while `dcss0202` was the secondary controller.

### Procedure Performed

We followed a step-by-step process to verify the resilience of the RID mechanism:

1.  First, we connected to `DC-LAB01` and verified the role distribution using the command `netdom query fsmo`. This confirmed that **DC-LAB01** was indeed the **RID Master**.
   <img alt="image" src="https://github.com/user-attachments/assets/06393386-b200-4f1b-87e2-45aa5aeb1967" />

2.  While `DC-LAB01` was still **online**, we switched to `dcss0202` and created several test user accounts in the "Active Directory Users and Computers" console. This step allowed us to verify that `dcss0202` was correctly consuming RIDs from its local pool, which had been pre-allocated by the master.
  <img alt="image" src="https://github.com/user-attachments/assets/551287ad-3b93-4faf-80ff-1c6d64122b30" />

3.  We then proceeded to the failure simulation by **shutting down `DC-LAB01`** via the Proxmox interface. This left `dcss0202` as the only operational domain controller.
<img alt="image" src="https://github.com/user-attachments/assets/1fe72489-efec-4bf1-95f1-f7f2c7f1658f" />

4.  Finally, from the now isolated `dcss0202`, we attempted to create a new batch of users (about 10 accounts) to see if the absence of the master would block the creation process.

### Observations

We observed that immediately after shutting down `DC-LAB01`, creating new users on `dcss0202` **continued to work without any issues**. This is because the secondary DC still had a reserve of RIDs in its local pool that was allocated before the crash. Since `dcss0202` draws from this local block, it doesn't need to contact the RID Master for every single creation, ensuring the SIDs remain unique.

However, we understand that this autonomy is temporary. If we had continued creating objects on a massive scale (for example, using a script to create hundreds of users), the local RID pool would eventually empty. At that specific moment, `dcss0202` would try to contact the RID Master to request a **new block**. Since `DC-LAB01` is offline, this request would fail.

If that point were reached, any attempt to create a user or group would result in an error message indicating a RID allocation problem. In our small lab environment, we didn't reach the end of the pool, but this behavior illustrates exactly what would happen in production during a prolonged outage.


### Analysis

This experiment highlights that the RID Master acts as a **central wholesale distributor** for identifiers. It manages the global registry and allocates blocks (usually 500 RIDs at a time) to each DC. This design is clever because it avoids SID collisions while allowing each DC to function autonomously for a significant amount of time.

Therefore, the failure of the RID Master has **no immediate impact** on existing users or even on the creation of a moderate number of new objects. The problem only arises when the local pool is exhausted. In a production environment, it is highly recommended to place the RID Master on a reliable server (often alongside the PDC Emulator) and to monitor the consumption of RID pools to detect anomalies before a complete saturation occurs.




<h2>Scenario 4: PDC Emulator</h2>

### Scenario Description

The **PDC Emulator** is arguably the most critical FSMO role for the daily user experience. It acts as the central authority for several key functions: it manages recent password changes, handles account lockouts to prevent brute force attacks, supports legacy NT4 clients, and arguably most importantly, serves as the **master time source** for the entire domain.

In our infrastructure, `DC-LAB01.grp2_hyps1.lab` held this role initially, ensuring that password updates were immediate and time was synchronized across all machines.

### Procedure Performed

To understand the impact of losing the PDC, we conducted a "Before vs. After" test sequence:

1.  **Verification:** We first confirmed that `DC-LAB01` was holding the PDC Emulator role using the command `netdom query fsmo`.
   <img alt="image" src="https://github.com/user-attachments/assets/06393386-b200-4f1b-87e2-45aa5aeb1967" />

2.  **Baseline Test (Online):** While `DC-LAB01` was running, we changed the password of a test user from a client machine joined to the domain. We immediately verified the login with this new user on a different session. Everything worked instantly because the PDC updated the credentials right away.

3.  **Simulation:** We then **shut down `DC-LAB01`** via Proxmox, leaving `dcss0202` as the only available DC.
    <img alt="image" src="https://github.com/user-attachments/assets/c2e92041-fb06-4ec5-bb63-3dd984c60d1a" />

4.  **Degraded Mode Test (Offline):** With the master offline, we repeated the operations:
    * We changed the password for the same user again from the client.
    * We attempted to log in on different machines using both the old and the new password.
    * We observed the behavior regarding delays or inconsistencies during authentication.
    *(ps: screen des tentatives de changement de mot de passe et login a rajouter ici)*

5.  **Time Synchronization:** We also monitored the time evolution on the clients. Before the failure, they synced with `DC-LAB01`. After the failure, we watched to see if `dcss0202` could take over or if drift occurred.

### Observations

The difference in behavior was noticeable. When `DC-LAB01` (PDC Emulator) was available, password changes were applied almost instantly: after modification, the user could log in with their new password and the old one was rejected immediately. Account lockouts were also properly centralized.

After shutting down `DC-LAB01`:
* **Logins:** Users could still log in using their existing passwords (thanks to `dcss0202` and cached credentials).
* **Password Changes:** This became more sensitive. Without the PDC to instantly replicate the change, we observed that the system was less responsive, with potential delays or temporary inconsistencies between the old and new password.
* **Time:** Regarding time, while we didn't see a massive immediate drift in a short lab session, the clients lost their authoritative time source. In a longer outage, this would lead to clock drift.

### Analysis

This scenario highlights that the PDC Emulator is the "heartbeat" of the domain for users. Its failure doesn't crash the network immediately, but it significantly degrades the reliability of authentication and time synchronization.

The main risks of a prolonged PDC outage are:
1.  **Authentication issues:** Password changes and account lockouts stop being centralized, leading to confusion.
2.  **Time Drift:** If the PDC is down for too long, clocks will drift. Since Kerberos relies heavily on timestamps (usually within a 5-minute tolerance), this eventually causes all authentication to fail.

In a real architecture, it is best practice to host this role on a highly reliable DC (often paired with the RID Master), configure it to sync with a trusted external NTP source, and have a clear plan to transfer or seize the role to a second DC (`dcss0202` in our case) if `DC-LAB01` fails permanently.




<h2>Scenario 5: Infrastructure Master</h2>

### Scenario Description

The **Infrastructure Master** is a domain-level role designed to keep track of references to objects located in *other* domains. For example, if a user from Domain A is added to a group in Domain B, the Infrastructure Master ensures the reference (GUID, SID, DN) stays updated so that the group lists show names, not just raw SIDs.

In our specific laboratory environment, `grp2_hyps1.lab` is the **only domain** in the forest. `DC-LAB01` held this role initially. Since we don't have a multi-domain structure with cross-domain group memberships, we hypothesized that this role's failure would have a very different behavior compared to the others.

### Procedure Performed

We followed a standard testing procedure to verify this hypothesis:

1.  **Verification:** We started by checking the FSMO role distribution on `DC-LAB01` using `netdom query fsmo`, confirming it was indeed the Infrastructure Master.
<img alt="image" src="https://github.com/user-attachments/assets/06393386-b200-4f1b-87e2-45aa5aeb1967" />

2.  **Baseline Operations:** We set up some basic operations: adding test users to security groups and verifying permissions on `dcss0202` while the environment was healthy.
<img alt="image" src="https://github.com/user-attachments/assets/877ab2bc-01fb-468f-9617-cabef85bc651" />
<img alt="image" src="https://github.com/user-attachments/assets/b308e0c2-0e42-43ea-b3b6-cccfe90e2beb" />


3.  **Simulation:** We then **shut down `DC-LAB01`** via the Proxmox interface, effectively killing the Infrastructure Master role.
    <img alt="image" src="https://github.com/user-attachments/assets/01aea68f-0858-422b-8da6-fc9e1e057c4d" />

4.  **Testing in Isolation:** With only `dcss0202` online, we reproduced the same operations:
    * We added and removed users from various groups.
    * We checked the member lists and Access Control Lists (ACLs) to see if any "raw" SIDs or inconsistencies appeared.
    

### Observations

In our **single-domain** context, the failure of the Infrastructure Master had **absolutely no visible impact**.
Adding users to groups continued to work normally, and all names resolved correctly in the administration consoles. This confirmed our theory: since there were no "phantom objects" (references to other domains) to update, the Infrastructure Master effectively had no work to do.

### Analysis

This scenario is an excellent illustration of how network topology dictates the importance of FSMO roles.
* **In a multi-domain forest:** This role is critical. If it fails, administrators might see raw SIDs instead of user names in group memberships, which causes confusion.
* **In a single-domain forest (like ours):** The role is virtually transparent.

All common operations (authentication, group management) functioned perfectly because `dcss0202` could resolve all local objects natively. It demonstrates that not all FSMO failures are equally catastrophic; it depends entirely on the complexity of the AD Forest.





<h2>FSMO Role Failover</h2>

### Objective

After analyzing the chaos caused by simulating failures, our next logical step was to perform a **planned failover** (or transfer). Unlike the "seize" method used in disasters, a transfer is a clean, negotiated migration between two online controllers.

Our goal was to move specific roles from `DC-LAB01` to our secondary controller, `dcss0202`, to balance the load or simulate a server decommissioning. We decided to transfer the three domain-level roles:
- **PDC Emulator**
- **RID Master**
- **Infrastructure Master**

We deliberately left the two forest-level roles (**Schema Master** and **Domain Naming Master**) on `DC-LAB01`. This split is a consistent configuration for a small lab, ensuring that forest-wide changes remain managed by the primary DC while daily domain operations move to the new server.

### Transfer Procedure (GUI)

We opted to use the graphical interface for this operation. A key detail is that we initiated the transfer **from `dcss0202`** (the destination), effectively "pulling" the roles towards it.

1.  We logged into `dcss0202` with a Domain Admin account and opened the **Active Directory Users and Computers** console (`dsa.msc`).
2.  We right-clicked the domain root **`grp2_hyps1.lab`** and selected **Operations Masters...**.
3.  This opened a window with three tabs corresponding to the roles we wanted to move: **RID**, **PDC**, and **Infrastructure**.

For each role, we followed the same workflow:
* We checked the "Current Operations Master" (which was `DC-LAB01`).
* We verified the "Target" was indeed `dcss0202` (if it wasn't, we would have used the "Change..." button to select it).
* We clicked **Change** and confirmed the prompt.
* The system confirmed the successful transfer.

We repeated this for PDC.
<img alt="image" src="https://github.com/user-attachments/assets/4df43fb0-25ec-4d60-84bf-7087c5b4ab31" />
<img alt="image" src="https://github.com/user-attachments/assets/a1291fa9-12fd-4787-acd3-b51bb6e2ba80" />


### Verification After Failover

 "Trust, but verify." To ensure the migration was not just a GUI illusion, we went back to the command line on one of the controllers and ran:

`netdom query fsmo`

The output confirmed our new topology:
* **Schema Master:** DC-LAB01.grp2_hyps1.lab (Unchanged)
* **Domain Naming Master:** DC-LAB01.grp2_hyps1.lab (Unchanged)
* **PDC Emulator:** dcss0202.grp2_hyps1.lab (Moved)
* **RID Master:** DC-LAB01.grp2_hyps1.lab (Unchanged)
* **Infrastructure Master:** DC-LAB01.grp2_hyps1.lab (Unchanged)

<img alt="image" src="https://github.com/user-attachments/assets/ea75ff4f-7bec-4f67-96eb-f074d51a8d39" />

To be absolutely sure, we performed a few functional "sanity checks":
1.  We created a new user to ensure `dcss0202` was correctly distributing RIDs.
2.  We changed a password to verify `dcss0202` was acting as the new PDC Emulator.
3.  We ran `repadmin /replsummary` to ensure the two servers were still replicating changes correctly.

All tests passed, proving the transfer was seamless for the end-users.

### Notes and Best Practices

Through this lab, we noted several key takeaways for real-world administration:
* **Transfer vs. Seize:** A **transfer** is always the preferred method when the original DC is healthy. The **"seize"** command is a destructive last resort, only to be used if the original DC is dead and will *never* return to the network.
* **Role Placement:** It is good practice to group the **PDC Emulator** and **RID Master** on the same reliable DC, as they are the most chatty roles.
* **Documentation:** Every time a role is moved, it must be documented and verified immediately. Leaving a role on a forgotten server can lead to issues during upgrades or backups later on.




<h2>Issues Encountered & Solutions</h2>

### Issue 1 – Promoting the Second DC: Wrong Credentials

**The Challenge**
When we started the promotion wizard to turn `dcss0202` into a domain controller, the validation process kept failing. The wizard claimed it couldn't contact the domain or authorize the operation.
<img alt="Capture d&#39;écran 2025-11-22 104000" src="https://github.com/user-attachments/assets/477f0d37-cfec-471e-a3d0-1916956775b4" />

**The Fix**
We realized that by default, the wizard was trying to authenticate using the **local** administrator account (`DCSS0202\Administrator`), which obviously has no rights on the `grp2_hyps1.lab` domain.

<img width="900" height="643" alt="Capture d&#39;écran 2025-11-22 104554" src="https://github.com/user-attachments/assets/a0af1a7e-fb3c-4b5b-8697-8ccb8c22245d" />

We fixed this by explicitly providing the credentials in UPN format: `Administrator@grp2_hyps1.lab`. Once we used the domain account, the promotion proceeded immediately, and replication with `DC-LAB01` was established.



### Issue 2 – Accessing Active Directory Schema (ADSI Edit / MMC)

**The Challenge**
For Scenario 1, we needed to modify the Schema. However, we hit two roadblocks:
1.  In **ADSI Edit**, we couldn't find the option to add attributes.
2.  We couldn't find the "Active Directory Schema" console in the standard MMC list.

**The Fix**
We learned that these tools are hidden or context-specific by default.
* **For ADSI Edit:** We were connected to the "Default naming context". We had to right-click and explicitly connect to the **Schema** naming context to see the attributes.
* **For MMC:** The Schema snap-in is not registered by default. We had to open a command prompt and run `regsvr32 schmmgmt.dll`. Only after this command could we add the snap-in to our console and view the role.



### Issue 3 – Understanding the Real Impact of Certain Roles

**The Challenge**
During our tests for the **Infrastructure Master** and **Domain Naming Master**, shutting down the controller seemed to "break nothing." At first, we thought our simulation was flawed because everything (user management, logins) kept working perfectly.

**The Explanation**
We realized this lack of impact was actually **logical** given our topology.
* The **Infrastructure Master** is only critical when you have users from one domain in groups of another. Since we have a **single domain**, this role has no work to do.
* The **Domain Naming Master** is only needed when adding/removing domains. Since we weren't doing that, daily operations were unaffected.
We updated our documentation to clarify that "no visible error" was the *expected result* for a single-domain lab.



### Issue 4 – Visualization and Validation of FSMO Transfers

**The Challenge**
After using the GUI to transfer roles to `dcss0202`, we almost made the mistake of assuming *all* roles had moved. However, the "Operations Masters" tab in "Active Directory Users and Computers" only handles 3 out of 5 roles (RID, PDC, Infrastructure).

**The Fix**
To avoid confusion caused by the roles being split across different consoles, we adopted a strict verification rule: **always use the command line**.
By running `netdom query fsmo` after the transfer, we clearly saw that while the 3 domain roles had moved, the 2 forest roles (Schema, Domain Naming) remained on `DC-LAB01`. This command gave us the single source of truth.



### Lessons Learned

* **Credentials Matter:** Always pay attention to the account context (Local vs. Domain). Using `Administrator@domain` avoids ambiguity during promotions.
* **Context is Key:** In ADSI Edit, you are not always looking at the whole directory. Selecting the right "Naming Context" (Schema, Configuration, Domain) is crucial.
* **Topology Dictates Impact:** Don't expect catastrophic failures for every FSMO role. In a simple single-domain forest, some roles are essentially dormant.
* **Trust the Command Line:** GUIs can be misleading or fragmented (splitting roles across 3 different consoles). `netdom query fsmo` is the only reliable way to get a snapshot of the entire forest state in one go.





<h2>Questions & Final Analysis</h2>

### 1. What are the impacts of each FSMO role crashing?

Based on our simulations, we can categorize the impact of FSMO failures into three distinct levels of criticality:

**A. The "Silent" Failures (Forest Roles)**
* **Schema Master:** If this role crashes, daily operations (logins, file access) are completely unaffected. The impact is purely administrative: we cannot modify the AD structure (like adding attributes for a new software or upgrading the functional level) until it is restored.
* **Domain Naming Master:** Similarly, a crash here is invisible to users. The only restriction is that we cannot add or remove domains from the forest. The existing topology effectively becomes "read-only."

**B. The "Delayed" Failure (RID Master)**
* **RID Master:** As we observed in Scenario 3, this failure acts like a time bomb. Since every DC has a local "buffer" of RIDs, the network functions normally for a while. The crash only becomes a blocking issue when a DC exhausts its local pool and cannot ask the master for a new block, preventing the creation of any new security principals.

**C. The "High Visibility" Failures (PDC & Infrastructure)**
* **PDC Emulator:** This is undoubtedly the most critical role. A crash here degrades the user experience immediately: password changes may not replicate, account lockouts become inconsistent, and—most dangerously—the domain loses its authoritative time source. Long-term outages here can break Kerberos authentication entirely due to clock drift.
* **Infrastructure Master:** In our single-domain lab, this was invisible. However, our research confirms that in a multi-domain environment, a crash here would lead to "stale" group memberships, where users from other domains appear as raw SIDs instead of resolved names.

---

### 2. What strategies could you put in place to minimize these impacts in an organization?

To secure an Active Directory infrastructure against these failures, we recommend the following "defense in depth" strategy:

**1. Redundancy is Key**

Never run a domain on a single server. By deploying at least **two Domain Controllers**, we ensure that authentication and replication survive a single server failure. This also gives us a surviving partner to seize roles to if necessary.

**2. Smart Role Placement**
Don't put all your eggs in one basket. A common best practice is to split the roles based on their load:
* Place the **PDC Emulator** and **RID Master** on a high-performance DC (since they are the most solicited).
* Keep the **Schema** and **Domain Naming** roles on a separate, well-protected DC.

**3. "Transfer" First, "Seize" Last**
We learned that **Seizing** a role is a destructive action (the old DC must never come back online). Therefore, our procedure should always be to attempt a graceful **Transfer** first. Seizing is the "nuclear option" reserved for permanent hardware deaths.

**4. Proactive Monitoring**
We shouldn't wait for a user to complain that they can't log in. We need monitoring tools to track:
* **Time Drift** (to save the PDC).
* **RID Pool Levels** (to detect RID Master issues).
* **Replication Health** (using tools like `repadmin`).

**5. Documentation & Drills**
Finally, technology fails. The best defense is a written "Disaster Recovery Plan." Teams should regularly practice the steps we performed in this lab (transferring and seizing roles) in a test environment so they don't panic when it happens in production.




<h1>Tips, Troubleshooting & FAQ</h1>


<h2>How to migrate RID/PDC ?</h2>

If you add a new domain controller and you want to transfer the RID master or PDC role :

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/4-1.png)

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/4-2.png)

You can choose between RID and PDC on this window :

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/4-3.png)
![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/4-4.png)

The transfer can only be done if both servers are online. If the master is not working, you should use the `ntdsutil` command to **Seize** the role.

The PDC Emulator purppose is :

- **Time Source**: It serves as the authoritative reference server for time synchronization across the entire domain.
    
- **Password Management**: It processes password changes as a priority to prevent conflicts and ensure immediate logins work across different controllers.
    
- **Account Lockout**: It centralizes failed login attempts to consistently enforce account lockout policies (anti-brute force).

If the PDC is down, the following things can happen :

- **Time Drift**: In the long term, client clocks will drift away from the correct time. If the time offset exceeds 5 minutes, **Kerberos** authentication will fail completely.
    
- **Authentication Issues**: If a user updates their password on one Domain Controller (DC) and tries to log in using another, there may be a delay or a login refusal because the PDC is unavailable to validate the change immediately.
    
- **Lockout Inconsistency**: An account might be correctly locked out on one DC but remain accessible on another due to the lack of a central authority for failed attempts.


Nous allons approfondir les notions de rôles FSMO (Flexible Single Master Operation) qui sont des rôles spéciaux attribués à des contrôleurs de domaine (DC) spécifiques pour gérer certaines opérations critiques de l'annuaire Active Directory. Il existe 5 rôle que nous avons décris dans le TP précédent. Pour mieux comprendre tout ça nous allons effectuer des manips pour chaque rôles :

- Schema Master
- Domain Naming Master
- RID Master
- PDC Emulator
- Infrastructure Master

Pour réaliser nos tests, nous allons légèrement modifier notre infrastructure. Au départ, nous ne disposions que d’un seul contrôleur de domaine (DC) qui détenait l’ensemble des rôles. Dans le cadre de ce TP, nous allons promouvoir notre machine cliente en tant que second DC. Ensuite, pour chaque rôle que nous souhaitons tester, nous transférerons ce rôle vers le nouveau DC. Ainsi, le premier DC conservera tous les rôles, à l’exception de celui en cours de test, qui sera temporairement attribué au second DC. Pour commencer on va configurer le client pour qu'il soit notre 2eme DC :

- Changer son nom pour DC2

<details>
<summary>Images</summary>

<img width="915" height="691" alt="image" src="https://github.com/user-attachments/assets/59134d21-73df-4dd4-b6af-161ec9b2d3c0" />

Puis redémarrer le serveur.

</details>

- Configurer l'heure

<details>
<summary>Images</summary>

<img width="912" height="690" alt="image" src="https://github.com/user-attachments/assets/743e2482-f833-4f97-86be-0a00bba5ca1e" />

</details>


- Lui mettre une IP statique (au lieu de DHCP)

<details>
<summary>Images</summary>

<img width="916" height="688" alt="image" src="https://github.com/user-attachments/assets/2261bc0b-0e9c-45f5-8c84-b0a16b013f8d" />
<img width="909" height="685" alt="image" src="https://github.com/user-attachments/assets/3defaf05-6681-43b7-abb6-c5c1c1134827" />

</details>


- Lui ajouter le rôle d'AD

<details>
<summary>Images</summary>

<img width="915" height="689" alt="image" src="https://github.com/user-attachments/assets/5ff8ac7d-73e8-42db-b60b-d68a9f7f4894" />

</details>


- Le promouvoir en DC

<details>
<summary>Etapes</summary>

- Cliquer sur promote 

<img width="913" height="692" alt="image" src="https://github.com/user-attachments/assets/520eac66-7621-4cac-992e-7804eac2d75e" />

- On choisi "Add a DC to a existing domain" car nous avons déjà créé notre forêt avec comme domaine stu42.lab et nous voulons avoir 2 DC dans ce même domaine.

<img width="915" height="694" alt="image" src="https://github.com/user-attachments/assets/1204f204-6c36-4cdf-aec2-cef00e28eb05" />

- On a un message d'erreur 

<img width="679" height="504" alt="image" src="https://github.com/user-attachments/assets/93028cb8-1a36-45af-aaad-1f76c241f03e" />

- Il faut donc choisi explicitement le compte admin.

<img width="915" height="685" alt="image" src="https://github.com/user-attachments/assets/c83aa065-2505-4970-86c2-50f05cc26be6" />

- Le reste on laisse tout par défaut et on peut installer.

Note : si problème, consulter la doc du TP03.

<img width="914" height="687" alt="image" src="https://github.com/user-attachments/assets/f6edfdca-03ce-435b-a477-24e4613d90f6" />

</details>

- Maintenant on peut voir grâce à ``netdom query fsmo` que le DC1 détiens les 5 rôles.

<details>
<summary>Images</summary>

<img width="912" height="688" alt="image" src="https://github.com/user-attachments/assets/edc098e8-cd7b-4992-8e27-822555e347c2" />

</details>

Et voilà nous somme maintenant prêt pour tester les 5 rôles.


## Schema Master
### Transférer le rôle de Schema master du DC1 au DC2
- On se rends sur DC2
- Puis il faut installer le "snap-in" pour avoir accès à la bonne console grâce à la commande `regsvr32 schmmgmt.dll`.

<details>
<summary>Images</summary>

<img width="912" height="689" alt="image" src="https://github.com/user-attachments/assets/4a212f27-de5c-4411-b1dd-2527440bdda2" />

</details>


- Puis on fait `win + r` et on tape mmc.exe

<details>
<summary>Images</summary>

<img width="913" height="690" alt="image" src="https://github.com/user-attachments/assets/079f4c9d-e8b7-40b0-bef5-9356171eff8d" />

</details>

- Dans la console, on change le DC actif pour DC2

<details>
<summary>Images</summary>

<img width="675" height="465" alt="image" src="https://github.com/user-attachments/assets/f77fa06b-cb2b-41af-9ae3-7da42b70bfe0" />
<img width="669" height="464" alt="image" src="https://github.com/user-attachments/assets/aa5541e1-181d-42f0-a33e-b59c930ccc2b" />

</details>

- Puis on ajoute le snap-in de la console du fsmo schema

<details>
<summary>Images</summary>

<img width="911" height="691" alt="image" src="https://github.com/user-attachments/assets/6ce3589f-dc17-46be-b63c-979016fb3118" />
<img width="601" height="425" alt="image" src="https://github.com/user-attachments/assets/ba1c31c1-1e71-4ef3-8543-f9873d168c5f" />

</details>

- Maintenant que nous avons accès à la console on fait click droit dessus pour changer de DC le Schema Master vers le DC2.

<details>
<summary>Images</summary>

<img width="677" height="464" alt="image" src="https://github.com/user-attachments/assets/0898b1ce-09f0-439f-bcc1-cfa029bfad0c" />
<img width="677" height="465" alt="image" src="https://github.com/user-attachments/assets/03e594ab-af4a-44e2-892f-7ebcc9f886b1" />
<img width="914" height="687" alt="image" src="https://github.com/user-attachments/assets/ea4bd8b4-97c1-43a1-86f7-2f8bcc3e75b2" />

</details>

### Tests
Maintenant que DC1 ne gère plus le rôle Schema Master on peut faire nos test.

- Éteindre le contrôleur de domaine détenant le rôle de Schema Master (DC2).

<details>
<summary>Images</summary>

<img width="1919" height="809" alt="image" src="https://github.com/user-attachments/assets/0167cc3b-ed17-49f0-b56c-4f66f2ad1a38" />

</details>

- Tenter d'ajouter un nouvel attribut au schéma Active Directory en utilisant ADSI Edit sur DC1.

<details>
<summary>Images</summary>

<img width="913" height="688" alt="image" src="https://github.com/user-attachments/assets/60279af6-45a3-4405-8c5c-0abd98188816" />
<img width="772" height="512" alt="image" src="https://github.com/user-attachments/assets/41f31528-0811-4ce7-8db4-b8cc493896dc" />
<img width="769" height="510" alt="image" src="https://github.com/user-attachments/assets/d9157b89-1154-479d-a14d-821cbfe933d7" />

</details>

- Comme on peut le voir sur l'image, on ne peut pas faire de nouveau attribut

<details>
<summary>Images</summary>

<img width="915" height="691" alt="image" src="https://github.com/user-attachments/assets/3aee6f0a-ad81-4bb9-a9be-80a858922ea1" />

</details>

Ou alors :
<details>
<summary>Images</summary>

<img width="916" height="691" alt="image" src="https://github.com/user-attachments/assets/b319b6b9-34ab-486e-8e5c-b17ad0080929" />

</details> 

### Conclusion
Etant donnée qu'on a plus le rôle de Schema Master et que le DC2 qui l'a est éteinds, on ne peux que lire les schéma mais pas créer d'attribut.


## Domain Naming Master
### Changer le rôle vers le DC2

- Dans powershell executer ces commandes : `Import-Module ActiveDirectory`, `Move-ADDirectoryServerOperationMasterRole -Identity "DC1" -OperationMasterRole DomainNamingMaster`, `netdom query fsmo`

<details>
<summary>Images</summary>

<img width="916" height="688" alt="image" src="https://github.com/user-attachments/assets/85edde5b-d3a4-45d0-9644-659476a975bc" />

</details>

### Tester
- On coupe le DC2

<details>
<summary>Images</summary>

<img width="916" height="688" alt="image" src="https://github.com/user-attachments/assets/b0cfa645-8128-4529-9ef4-c3a82d34a159" />

</details>

- Essayez d'ajouter un nouveau domaine à la forêt en utilisant l'outil "Active Directory Domains and Trusts". On ne peut pas ajouter de nouveau domaine.

<details>
<summary>Images</summary>

<img width="776" height="536" alt="image" src="https://github.com/user-attachments/assets/c4245e1a-5de1-4919-ae12-7f66e78abeb1" />

</details>

- C'est le cas car nous ne somme pas Domain Naming Master sur DC1, les doits nécessaires ne peuvent donc pas être validés.


## RID Master
### Changer le rôle vers le DC2
- Dans powershell executer ces commandes : `Import-Module ActiveDirectory`, `Move-ADDirectoryServerOperationMasterRole -Identity "DC2" -OperationMasterRole RIDMaster`, `netdom query fsmo`

<details>
<summary>Images</summary>
<img width="873" height="548" alt="image" src="https://github.com/user-attachments/assets/953da987-4e24-4a37-a4cf-a1c44bcc28fd" />
</details>

### Tester

<details>
<summary>Images</summary>
<img width="916" height="691" alt="image" src="https://github.com/user-attachments/assets/d2e24450-d45b-4692-98ff-402487413e41" />
<img width="920" height="695" alt="image" src="https://github.com/user-attachments/assets/70174e0f-47eb-4596-9253-7e05ac1471da" />
<img width="910" height="688" alt="image" src="https://github.com/user-attachments/assets/4a34cfa2-bc29-49af-a088-6919d19ae8a9" />
<img width="677" height="480" alt="image" src="https://github.com/user-attachments/assets/53623323-5e2c-4719-bcdd-c8e79dcca758" />
</details>

- On a créer 10+ nouveau utilisateurs sans rencontrer d'erreur cependant comme chaque objet à un SID unique et que ce SID se compose entre autre d'un RID, si notre pool est épuisé nous ne pouvons plus créer de nouvel objet. 



## PDC Emulator
### Changer le rôle vers le DC2
- Dans powershell executer ces commandes : `Import-Module ActiveDirectory`, `Move-ADDirectoryServerOperationMasterRole -Identity "DC2" -OperationMasterRole PDCEmulator`, `netdom query fsmo`

<details>
<summary>Images</summary>
<img width="918" height="691" alt="image" src="https://github.com/user-attachments/assets/45b9d101-178b-4414-b3ee-ce995baa8fa2" />
</details>


### Tester

- On éteints DC2 puis on essaye de reset le password d'un user

<details>
<summary>Images</summary>
<img width="673" height="473" alt="image" src="https://github.com/user-attachments/assets/80fac926-6377-4539-bea7-6f6be988b92d" />
<img width="675" height="480" alt="image" src="https://github.com/user-attachments/assets/008d52f1-d897-479d-bcf0-7fd7f7685e2a" />
<img width="674" height="480" alt="image" src="https://github.com/user-attachments/assets/18755a29-da5c-4f31-a65e-d38ea8c8ecc2" />
</details>

- Puis on essaye de s'y connecter avec le nouveau password

<details>
<summary>Images</summary>
<img width="919" height="692" alt="image" src="https://github.com/user-attachments/assets/17a7e8a8-12ad-4f23-a713-9f53da813c6a" />
<img width="910" height="690" alt="image" src="https://github.com/user-attachments/assets/745e04b1-9f7b-41b4-b881-21f706f13b54" />
</details>

- ça ne fonctionne pas, on essaie avec l'ancien password

<details>
<summary>Images</summary>
<img width="916" height="688" alt="image" src="https://github.com/user-attachments/assets/0e847f23-1d36-421e-af47-933eab17fc8e" />
</details>

- Ca fonctionne. Pour conclure, tant que le DC qui a le rôle PDCEmulator n'est pas actif la cohérence immédiate des MDP dans le domaine est compromise. On ne peut donc pas correctement redéfinir un password sur les users.




## Infrastructure Master
### Changer le rôle vers le DC2
- Dans powershell executer ces commandes : `Import-Module ActiveDirectory`, `Move-ADDirectoryServerOperationMasterRole -Identity "DC2" -OperationMasterRole InfrastructureMaster`, `netdom query fsmo`

<details>
<summary>Images</summary>
<img width="863" height="225" alt="image" src="https://github.com/user-attachments/assets/32c6309e-d23a-4e05-9670-0d1bef2c2232" />
</details>

### Tests
- Pour faire les test il nous faudrait créer on nouveau domaine et donc une nouvelle machine Windows mais nous ne le feront pas car un peu trop complexe pour ce que c'est. Mais si nous le faisions voici ce qu'il se passerait : le déplacement de l'objet est bien effectué mais dans les références croisées le groupe peut encore afficher l'ancienne référence (ancien SID, ancien DN).

- Donc sans l'infrastructure master les références inter-domaines ne sont pas mise à jour correctement.











<details>
<summary>Images</summary>


</details>

# Partie 2 
## Objectif
Dans ce TP nous allons configurer un moyen pour les RH de rajouter/supprimer des users de l'active directory sans qu'il n'y ait complètement accès. Pour cela nous devrons d'abord configurer un dossier file sharing modifiable uniquement pour un membre du groupe RH puis et dans ce dossier se trouvera un fichier Excel (.csv) où RH pourra indiquer les users à créer ou à supprimer. Ensuite coté serveur, un scheduler s'occupera de lancer toutes les heures un script qui lit les données du fichier .csv et de créer/supprimer réellement les users dans l'AD.

## Nouveau groupe
- Tout d'abord on créer le nouveau groupe

<details>
<summary>Images</summary>

<img width="916" height="686" alt="image" src="https://github.com/user-attachments/assets/050f5dfc-5ef7-4e8d-9549-854bbe98b2c8" />

</details>

- Puis on y assigne un user (pour l'exemple on a assigné Timothy)

## File sharing
On va mettre en place un dossier partagé entre tout les users, seul HR pourra le modifier.

- On créer un dossier sur le disque sur serveur DC1 et on y mets nos fichiers Excel (qui seront remplis par le RH)

<details>
<summary>Images</summary>
<img width="915" height="685" alt="image" src="https://github.com/user-attachments/assets/5620acb9-170a-4e71-a08f-11b7819cb0db" />
<img width="695" height="514" alt="image" src="https://github.com/user-attachments/assets/77c520ae-e61a-4158-96cd-e11d891c12a3" />
</details>

- Ensuite on donne les permissions write pour HR et on retire les autres membres

<details>
<summary>Images</summary>
<img width="698" height="548" alt="image" src="https://github.com/user-attachments/assets/531fc90f-f159-4ddc-b490-9533d32c7175" />
<img width="734" height="548" alt="image" src="https://github.com/user-attachments/assets/73f97f90-4819-4fdd-b5fc-5e73b9d9484c" />
</details>

- On fait une nouvelle GPO

<details>
<summary>Images</summary>
<img width="910" height="692" alt="image" src="https://github.com/user-attachments/assets/d77326ee-454b-420e-9165-195734caacf3" />
</details>

- Et on y mets un mapped drive 

<details>
<summary>Images</summary>
<img width="705" height="508" alt="image" src="https://github.com/user-attachments/assets/7477854f-952e-49a3-a137-69118f91adbc" />
<img width="700" height="511" alt="image" src="https://github.com/user-attachments/assets/0fa6ea5d-4505-4179-bbe2-0e4638d717c6" />
<img width="707" height="515" alt="image" src="https://github.com/user-attachments/assets/9bfa69c8-154b-4c4a-bb6f-c65c7404da12" />
</details>


- On peut alors tester : on se connecte à l'utilisateur Timothy (groupe HR) depuis n'importe quelle machine qui est dans le domaine, on accède au dossier partagé et on tente d'y créer un fichier

<details>
<summary>Images</summary>
<img width="918" height="690" alt="image" src="https://github.com/user-attachments/assets/f0baa1c1-95da-469a-8af9-a8dfe3b59645" />
<img width="922" height="694" alt="image" src="https://github.com/user-attachments/assets/9383f1e7-b637-4e7b-9a04-5613b073c56f" />
</details>

- Ca fonctionne, on fait la même chose mais sur l'utilisatreur maxime (groupe etudiants)

<details>
<summary>Images</summary>
<img width="912" height="686" alt="image" src="https://github.com/user-attachments/assets/8860868d-e829-4808-a98c-b7909abbfb2d" />
<img width="919" height="692" alt="image" src="https://github.com/user-attachments/assets/39e20258-1e35-49a6-b265-7d86d65c98c7" />
</details>

- Ca ne fonctionne pas, on a donc bien on dossier modifiable que par le groupe RH.

Maintenant on va faire les scripts qui vont créer/supprimer les users

- fais un dossier Scripts et on y mets ces 2 scripts : `CreateUsers.ps1`
```
# Chemin du fichier CSV
$csvPath = "\\10.42.1.1\HRShare\creation.csv"

# Importer le CSV
$users = Import-Csv $csvPath

foreach ($user in $users) {
    $username = $user.Username
    $password = $user.Password

    # Vérifier si l'utilisateur existe déjà
    if (-not (Get-ADUser -Filter {SamAccountName -eq $username})) {
        # Créer le nouvel utilisateur
        New-ADUser `
            -SamAccountName $username `
            -Name $user.Name `
            -GivenName $user.FirstName `
            -Surname $user.LastName `
            -AccountPassword (ConvertTo-SecureString $password -AsPlainText -Force) `
            -Enabled $true

        Write-Host "Utilisateur $username créé avec succès."
    } else {
        Write-Host "Utilisateur $username existe déjà."
    }
}
```

- et `DeleteUsers.ps1`

```
# Chemin du fichier CSV
$csvPath = "\\10.42.1.1\HRShare\suppression.csv"

# Importer le CSV
$users = Import-Csv $csvPath

foreach ($user in $users) {
    $username = $user.Username

    # Vérifier si l'utilisateur existe
    $adUser = Get-ADUser -Filter {SamAccountName -eq $username}
    if ($adUser) {
        # Supprimer l'utilisateur
        Remove-ADUser -Identity $adUser -Confirm:$false
        Write-Host "Utilisateur $username supprimé avec succès."
    } else {
        Write-Host "Utilisateur $username non trouvé."
    }
}
```

<details>
<summary>Images</summary>
<img width="921" height="696" alt="image" src="https://github.com/user-attachments/assets/24f0b4de-8985-4e25-9e35-9df3c4cdcc63" />
edit
<img width="918" height="693" alt="image" src="https://github.com/user-attachments/assets/ab07526f-d84c-4f21-9513-a22395156c44" />
</details>

- Puis sur l'utilisateur HR on peut ajouter des données dans le fichier Excel 

<details>
<summary>Images</summary>
<img width="776" height="602" alt="image" src="https://github.com/user-attachments/assets/7850a110-2afd-4233-b2db-5b43320d66ce" />
<img width="918" height="689" alt="image" src="https://github.com/user-attachments/assets/d43b0397-51f3-4c16-9b02-559be0f6c22b" />
</details>

- Ensuite coté serveur on peut tester en exécutant les scripts puis voir si les users sont bien créés dans l'AD puis supprimés

<details>
<summary>Images</summary>

- Ajouter

<img width="254" height="56" alt="Screenshot_136" src="https://github.com/user-attachments/assets/3dc50fbe-1e16-4a1a-b2e6-b7489e873de7" />
<img width="864" height="610" alt="Screenshot_137" src="https://github.com/user-attachments/assets/f5694624-d634-40fc-aeb1-7ad039797d86" />

- Supprimer

<img width="293" height="59" alt="Screenshot_138" src="https://github.com/user-attachments/assets/405189fb-4acb-40c4-8a9e-409d387d63eb" />
<img width="869" height="646" alt="Screenshot_139" src="https://github.com/user-attachments/assets/07c2b7fe-038e-4371-8d9f-a6d596158e92" />

</details>

- Ensuite sur le server on va dans "tools" > "task sheduler" et on configure un sheduler qui va executer notre script toutes les heures, on doit en créer 2 : un par script

<details>
<summary>Images</summary>
<img width="868" height="612" alt="Screenshot_140" src="https://github.com/user-attachments/assets/22f24c9f-e83e-4775-be09-d511676757df" />
<img width="868" height="650" alt="Screenshot_141" src="https://github.com/user-attachments/assets/d99ab8e6-6e5c-4b74-b60e-23abc2d418a7" />
<img width="864" height="649" alt="Screenshot_142" src="https://github.com/user-attachments/assets/9b9ccc3f-cd81-4caf-ac70-cd9d75d27da6" />
<img width="867" height="651" alt="Screenshot_143" src="https://github.com/user-attachments/assets/5da229be-bb5d-467a-a5f5-eed096f989be" />

