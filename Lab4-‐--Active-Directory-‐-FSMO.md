# LAB4 : FMSO

FSMO roles are specialized "master" functions in Active Directory assigned to specific domain controllers (DCs) to handle critical operations that must remain unique to avoid replication conflicts. In your lab, each role holder DC is shut down to demonstrate real-world failure impacts. There are five roles: two at the forest level (Schema Master, Domain Naming Master) and three per domain (RID Master, PDC Emulator, Infrastructure Master).

## FSMO Basics: Forest vs. Domain

Standard DCs replicate most data multi-master style, but FSMO ensures single-master control for sensitive tasks like schema changes. By default, the first forest DC holds all roles; your lab requires transferring them to a second DC across two domains. Proper role placement improves redundancy and performance.

## Schema Master

Forest-wide role: Sole DC authorized to update the AD schema (e.g., adding attributes/classes via ADSI Edit for apps like Exchange). Schema changes replicate from here to all DCs. Lab failure: Schema modifications fail while authentication continues unaffected.

## Domain Naming Master

Forest-wide role: Manages forest namespace by adding/removing domains or application partitions via Active Directory Domains and Trusts. Ensures domain name uniqueness across the forest. Lab failure: New domain creation fails; existing domains operate normally.

## RID Master

Per-domain role: Allocates Relative ID (RID) pools to DCs for generating unique Security Identifiers (SIDs = domain SID + RID). DCs request new pools when local ones near depletion. Lab failure: User/computer creation succeeds until pools exhaust, then SID errors block new objects.

## PDC Emulator

Per-domain, most critical role: Acts as time source (Kerberos sync), password change reference (immediate replication priority), NT4 PDC emulator, and handles lockout/auth fallback. Consulted by other DCs for password disputes. Lab failure: Password changes delay or fail propagation; time drifts cause Kerberos issues; lockouts unreliable.

## Infrastructure Master

Per-domain role: Updates cross-domain object references (phantoms) using SID/GUID/DN when users/groups move or rename between domains. Prevents stale group memberships in multi-domain setups. Lab failure: References to moved objects outdated (visible via ADSI Edit); less impact if all DCs are Global Catalogs.

## Failure Impacts and Mitigation

Schema/Domain Naming: Blocks structural evolution but spares daily ops. RID: Gradual new-object creation halt. PDC: Immediate auth/time/password risks. Infrastructure: Cross-domain reference inconsistencies. Strategies: Deploy 2+ DCs/domain, distribute roles, backup holders, practice transfers/seizes via GUI/PowerShell.
