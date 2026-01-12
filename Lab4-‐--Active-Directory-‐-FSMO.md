# LAB4 : FMSO

FSMO roles are specialized "master" functions in Active Directory assigned to specific domain controllers (DCs) to handle critical operations that must remain unique to avoid replication conflicts. In your lab, each role holder DC is shut down to demonstrate real-world failure impacts. There are five roles: two at the forest level (Schema Master, Domain Naming Master) and three per domain (RID Master, PDC Emulator, Infrastructure Master).

## FSMO Overview

- **Forest-wide roles (2 unique)**: Schema Master, Domain Naming Master - control AD structure changes across entire forest.
- **Domain-wide roles (3 per domain)**: RID Master, PDC Emulator, Infrastructure Master - handle domain-specific operations.
- **Lab setup**: First forest DC holds all roles initially; transfer to second DC across two domains to test failover.
- **Single-master design**: Prevents replication conflicts on sensitive operations like schema modifications.


## Schema Master

- **Scope**: Forest-unique; sole authority for AD schema modifications (add attributes/classes via ADSI Edit).
- **Purpose**: Schema extensions for applications (Exchange, etc.) replicate from here to all DCs.
- **Lab failure**: Schema changes fail while authentication continues normally.
- **Impact**: No structural evolution possible until restored/transferred.


## Domain Naming Master

- **Scope**: Forest-unique; manages domain/application partition namespace via Domains and Trusts tool.
- **Purpose**: Ensures domain name uniqueness; handles add/remove domains/trees in forest.
- **Lab failure**: New domain creation fails; existing operations unaffected.
- **Impact**: Forest expansion blocked but current domains operate normally.


## RID Master

- **Scope**: One per domain; allocates Relative ID (RID) pools to domain DCs.
- **Purpose**: DCs build SIDs as (domain SID + RID) for new security objects (users/computers).
- **Lab failure**: User creation works until local pools exhaust, then SID errors block new objects.
- **Impact**: Gradual halt of new security principal creation.


## PDC Emulator

- **Scope**: One per domain; most critical role with multiple responsibilities.
- **Functions**:
    - Time source for domain (Kerberos clock sync).
    - Password change reference (immediate priority replication).
    - NT4 PDC compatibility, GPO processing, auth fallback.
- **Lab failure**: Password changes delay/fail; time drifts → Kerberos errors; unreliable lockouts.
- **Impact**: Highest business disruption risk.


## Infrastructure Master

- **Scope**: One per domain; maintains cross-domain object references.
- **Purpose**: Updates "phantoms" (SID→DN translations) when objects move/rename between domains.
- **Lab failure**: Stale references visible via ADSI Edit after object moves.
- **Impact**: Group memberships outdated in multi-domain environments.


## Failure Summary \& Mitigation

- **Criticality ranking**: PDC Emulator > RID Master > Infrastructure > Domain Naming > Schema (rarely used).
- **Lab observations**: Document exact errors/steps for each role shutdown per your deliverables.
- **Best practices**:
    - 2+ DCs per domain with role distribution.
    - Regular backups of role holders.
    - Practice transfers (GUI/PowerShell) and emergency "seizes".
