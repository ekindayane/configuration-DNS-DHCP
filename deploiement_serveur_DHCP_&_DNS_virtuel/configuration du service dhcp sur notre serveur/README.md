
# Configuration du serveur DHCP avec ISC DHCP Server

## Présentation du DHCP

Le **DHCP** (*Dynamic Host Configuration Protocol*) est un protocole réseau permettant d'attribuer automatiquement des paramètres réseau aux machines d'un réseau local.

Grâce à ce service, les clients n'ont plus besoin d'être configurés manuellement. Le serveur DHCP se charge de distribuer :

- l'adresse IP ;
- le masque de sous-réseau ;
- la passerelle par défaut ;
- le serveur DNS ;
- le nom de domaine.

Dans notre projet, le serveur DHCP est installé sur la machine Ubuntu qui héberge également le service DNS.

---

## Pourquoi utiliser un serveur DHCP ?

L'utilisation d'un serveur DHCP présente plusieurs avantages :

- automatiser l'attribution des adresses IP ;
- éviter les erreurs de configuration manuelle ;
- simplifier l'administration du réseau ;
- réduire les conflits d'adresses IP ;
- centraliser la gestion des paramètres réseau.

---

## Adressage de la machine virtuelle

Le serveur DHCP possède les caractéristiques suivantes :

| Paramètre | Valeur |
| :--- | :--- |
| Système d'exploitation | Ubuntu Desktop |
| Rôle | Serveur DHCP |
| Adresse IP du serveur | `192.168.0.1` |
| Réseau | `192.168.0.0/24` |
| Mode réseau | reseau privé hôte |

---

## Installation du serveur DHCP

### Présentation de isc-dhcp-server

**ISC DHCP Server** est un logiciel développé par l'Internet Systems Consortium permettant de mettre en place un serveur DHCP sous Linux.

Il offre plusieurs fonctionnalités :

- attribution dynamique des adresses IP ;
- réservation d'adresses ;
- distribution des paramètres réseau ;
- gestion des baux DHCP ;
- administration centralisée des clients.

---

### Mise à jour du système

```bash
sudo apt update
sudo apt upgrade -y
```

---

### Installation du paquet

```bash
sudo apt install isc-dhcp-server -y
```

---

### Vérification de l'installation

```bash
systemctl status isc-dhcp-server
```

---

## Étapes de configuration

La configuration du serveur DHCP s'est faite selon les étapes suivantes :

1. Installation du service DHCP.
2. Identification de l'interface réseau utilisée.
3. Déclaration de l'interface d'écoute.
4. Configuration de la plage d'adresses IP.
5. Définition des paramètres réseau distribués aux clients.
6. Mise en place d'une réservation pour la machine Windows.
7. Redémarrage du service.
8. Vérification du bon fonctionnement.

---

## Présentation des principaux fichiers

| Fichier | Rôle |
| :--- | :--- |
| `/etc/dhcp/dhcpd.conf` | Fichier principal de configuration du DHCP |
| `/etc/default/isc-dhcp-server` | Définition des interfaces réseau utilisées |

---

## Configuration effectuée

### Déclaration de l'interface réseau

Fichier :

```text
/etc/default/isc-dhcp-server
```

Configuration :

```bash
INTERFACESv4="enp0s3"
```

> **Remarque :** le nom de l'interface peut varier selon la configuration de la machine virtuelle.

---

### Configuration du serveur DHCP

Fichier :

```text
/etc/dhcp/dhcpd.conf
```

Configuration :

```conf
option domain-name "interne";

option domain-name-servers 192.168.0.1;

default-lease-time 600;

max-lease-time 7200;

authoritative;

subnet 192.168.0.0 netmask 255.255.255.0 {

    range 192.168.0.22 192.168.0.100;

    option subnet-mask 255.255.255.0;

    option routers 192.168.0.1;

    option broadcast-address 192.168.0.255;
}
```

---

## Réservation d'adresse IP

Une réservation a été mise en place afin que la machine Windows obtienne toujours la même adresse IP.

Exemple :

```conf
host windows {

    hardware ethernet 08:00:27:CD:80:37;

    fixed-address 192.168.0.120;
}
```

> Remplacez `08:00:27:CD:80:37` par l'adresse MAC réelle de votre machine Windows.

---

## Vérifications effectuées

### Vérification de la syntaxe

```bash
sudo dhcpd -t
```

---

### Redémarrage du service

```bash
sudo systemctl restart isc-dhcp-server
```

---

### Vérification de l'état du service

```bash
sudo systemctl status isc-dhcp-server
```

---



## Tests réalisés sur Windows

### Libération de l'adresse IP

```cmd
ipconfig /release
```

---

### Renouvellement de l'adresse IP

```cmd
ipconfig /renew
```

---

### Vérification de la configuration réseau

```cmd
ipconfig /all
```

## Résultats obtenus

À l'issue des tests :

- le serveur DHCP démarre correctement ;
- les clients reçoivent automatiquement leurs paramètres réseau ;
- la plage d'adresses est respectée ;
- la machine Windows obtient systématiquement l'adresse réservée `192.168.0.120` ;
- le serveur DNS et le serveur DHCP fonctionnent conjointement.





