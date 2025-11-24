Active Directory – FSMO Roles: Lab Analysis & Expected Results
Introduction

This wiki documents the expected observations, explanations, and procedures related to FSMO (Flexible Single Master Operations) roles in an Active Directory environment.
It is based on a lab where each FSMO role is intentionally made unavailable to observe its impact.

The five FSMO roles are:

Schema Master

Domain Naming Master

RID Master

PDC Emulator

Infrastructure Master

A final failover exercise involves transferring roles to a second Domain Controller.

1. Lab Observations and Expected Behavior
## 1.1 Schema Master
Scenario

The Domain Controller holding the Schema Master role is powered off.
Attempt to add a new attribute to the AD schema using ADSI Edit.

What you should observe

Schema modifications fail.

ADSI Edit may show:

"The schema is not loaded"

"The server is unwilling to process the request"

You cannot commit any changes.

Why this happens

The Schema Master is the only DC allowed to write to the Active Directory schema.
If it is unavailable, all schema changes are impossible.

Expected conclusions

Schema updates require the Schema Master.

No impact on normal AD operations unless a schema update is needed.

1.2 Domain Naming Master
Scenario

The Domain Controller with the Domain Naming Master role is powered off.
Attempt to add a new domain to the forest.

What you should observe

Domain creation fails.

Active Directory Domains and Trusts might show:

“The operation failed”

“The naming master is unavailable”

Why this happens

Only the Domain Naming Master can:

Add domains

Remove domains

Manage cross-domain namespaces

Expected conclusions

No forest-wide domain operations can proceed without the Domain Naming Master.

Existing domains continue working normally.

1.3 RID Master
Scenario

The DC holding the RID Master role is turned off.
Attempt to create 10 new users in ADUC.

What you should observe

Some users may be created successfully.

After a moment, user creation fails.

Errors may indicate:

"Windows cannot create the object because the Directory Service was unable to allocate a relative identifier"

Why this happens

The RID Master allocates RID pools used for creating security principals (users, groups, computers).

Once a DC runs out of RIDs, it must contact the RID Master.
If the RID Master is offline → no new objects can be created.

Expected conclusions

Short outage: no problem (as long as RID pool is not exhausted).

Long outage: new users/groups cannot be created.

1.4 PDC Emulator
Scenario

Turn off the DC holding the PDC Emulator role.
Try to change a user’s password and observe replication.

What you should observe

Password changes may fail or be delayed.

Clients using NTLM or older systems cannot authenticate reliably.

Time synchronization warnings may appear.

Why this happens

The PDC Emulator handles:

Password changes (first point of contact)

Account lockouts

Time synchronization (authoritative time source)

Group Policy editing (GPMC relies on PDC)

Expected conclusions

Authentication becomes unstable.

Password updates do not propagate properly.

Kerberos and GP may show inconsistencies.

1.5 Infrastructure Master
Scenario

The DC holding the Infrastructure Master role is turned off.
Move an object between two domains and check references via ADSI Edit.

What you should observe

Cross-domain references are not updated.

Some objects may appear with outdated Distinguished Names.

Global Catalog servers might mask the issue if present.

Why this happens

The Infrastructure Master updates cross-domain object references.
If offline, other domains do not get correct metadata about moved objects.

Expected conclusions

In multi-domain forests, the IM role is essential unless:

All DCs are also Global Catalog servers.

2. FSMO Failover Procedures

Below is a standardized procedure to transfer FSMO roles to another Domain Controller.

2.1 Transfer FSMO Roles Using GUI
Schema Master

Open Active Directory Schema snap-in.

Right-click Active Directory Schema → Operations Master.

Click Change.

Domain Naming Master

Open Active Directory Domains and Trusts.

Right-click the root node → Operations Master.

Click Change.

RID, PDC Emulator, Infrastructure Master

Open Active Directory Users and Computers (ADUC).

Right-click the domain → Operations Masters.

Change each tab:

RID

PDC

Infrastructure

2.2 Transfer FSMO Roles Using PowerShell