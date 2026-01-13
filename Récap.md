## ZFS

### Principe

ZFS est à la fois un **gestionnaire de volumes** et un **système de fichiers**.
Il contrôle toute la chaîne du stockage afin de garantir l’intégrité des données.

### Concepts clés

- **Pool** : ensemble de disques
- **Vdev** : groupe de disques (mirror, raidz)
- **Dataset** : système de fichiers ZFS
- **Zvol** : volume bloc


### Avantages

- Checksums et auto-réparation
- Snapshots instantanés
- Réplication
- Compression


### Limites

- Consommation RAM
- Difficulté de réduction
- Conception initiale importante

**Phrase orale :**
> ZFS garantit l’intégrité des données en contrôlant le stockage du disque jusqu’au fichier.

***

## LVM

### Principe

LVM est une **couche d’abstraction** entre les disques physiques et les systèmes de fichiers.

### Structure

Disque → PV → VG → LV → FS

### Avantages

- Extension à chaud
- Flexibilité
- Standard Linux


### Limites

- Pas d’intégrité native
- Snapshots lourds

**Phrase orale :**
> LVM permet de séparer le stockage physique du stockage logique pour plus de flexibilité.

***

## Comparaison ZFS / LVM

### ZFS

- Volumes + système de fichiers
- Intégrité native
- Snapshots rapides
- Plus gourmand


### LVM

- Volumes uniquement
- Simple et léger
- Très répandu

***

## iSCSI

### Principe

iSCSI fournit du **stockage bloc à distance via IP**.

### Concepts

- **Target** : serveur
- **Initiator** : client
- **LUN** : disque logique


### Points importants

- Le disque est vu comme local
- Le système de fichiers est créé côté client
- Fonctionne au niveau bloc


### Cas d’usage

- Virtualisation
- Clusters
- SAN

**Phrase orale :**
> iSCSI permet de présenter un disque distant comme un disque local via le réseau.

***

## Active Directory

### Principe

Active Directory est un **service d’annuaire centralisé**.

### Éléments

- Domaine
- Contrôleur de domaine
- OU
- Utilisateurs et groupes


### Points clés

- Authentification Kerberos
- Dépend du DNS
- Réplication entre DC
- Synchronisation horaire

**Phrase orale :**
> Active Directory centralise l’identité et les droits dans un environnement Windows.

***

## GPO

### Principe

Les **GPO** appliquent des **règles centralisées** aux utilisateurs et ordinateurs.

### Ordre d’application

Local → Site → Domaine → OU

### Notions clés

- Héritage
- Blocage
- Priorité
- Loopback


### Cas d’usage

- Sécurité
- Restrictions
- Scripts
- Lecteurs réseau

**Phrase orale :**
> Les GPO permettent une administration centralisée basée sur la structure AD.

***