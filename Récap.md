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