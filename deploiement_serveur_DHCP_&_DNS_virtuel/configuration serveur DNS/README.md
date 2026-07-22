# Configuration du serveur DNS avec BIND9

## Présentation du DNS

Le **DNS** (*Domain Name System*) est un service réseau chargé d'assurer la résolution des noms de domaine en adresses IP et inversement. Il constitue l'un des services fondamentaux d'une infrastructure informatique puisqu'il permet aux machines de communiquer à travers des noms facilement mémorisables.

Dans mon projet, le serveur DNS permet d'associer le nom de domaine interne `interne` à l'adresse IP du serveur Ubuntu, accessible sous le nom :

```text
serveur.interne
```

---

## Pourquoi utiliser un serveur DNS ?

La mise en place d'un serveur DNS présente plusieurs avantages :

- Faciliter l'identification des machines du réseau.
- Éviter l'utilisation systématique des adresses IP.
- Centraliser la gestion des noms de domaine.
- Permettre la résolution directe et inverse des adresses.
- Reproduire le fonctionnement d'une infrastructure professionnelle.

Le choix du nom de domaine `interne` est totalement arbitraire etant donné que nous sommes en virtuel. il il  est conseillé d'utiliser des noms assez caracteristiques et pro pour votre travail. donc ne faites pas comme moi.

---

## Adressage de la machine virtuelle

La machine Ubuntu hébergeant le service DNS possède les caractéristiques suivantes :

| Paramètre | Valeur |
|:---|:---|
| Système d'exploitation | Ubuntu Desktop |
| Rôle | Serveur DNS |
| Nom d'hôte | `serveur` |
| Domaine | `interne` |
| Nom complet  | `serveur.interne` |
| Adresse IP | `192.168.0.1` |
| Réseau | `192.168.0.0/24` |
| Mode réseau | reseau privé hôte |

---

## 📦 Installation de BIND9

### Présentation de BIND9

**BIND9** (*Berkeley Internet Name Domain*) est l'implémentation DNS la plus utilisée sous Linux. Il permet :

- d'héberger des zones DNS ;
- de gérer les résolutions directes et inverses ;
- d'administrer les noms de domaine ;
- de répondre aux requêtes DNS des clients.
 Avant de lancer l'installation il faudrait d'abord mettre votre machine a jour pour eviter certains problèmes.

### Mise à jour du système

```bash
sudo apt update
sudo apt upgrade -y
```

### Installation de BIND9

```bash
sudo apt install bind9  -y
```

### Vérification de l'installation

```bash
systemctl status bind9
```

---

## Étapes de configuration

La configuration du serveur DNS passe par plusieurs  étapes a respecter et il faudra egalement rester concentrer pour eviter d'eventuelles betises mm mineures.

### 1. Déclaration des zones DNS

Le fichier suivant permet de déclarer les différentes zones administrées par le serveur :

```text
/etc/bind/named.conf.local
```

Son rôle est de :

- déclarer les zones directe et inverse ;
- indiquer l'emplacement des fichiers de zone ;
- définir le type de serveur DNS.

---

### 2. Création de la zone directe

La zone directe permet d'associer un nom de domaine à une adresse IP.

Fichier utilisé :

```text
/etc/bind/db.direct
```
ce fichier n'est pas créé par defaut. il faudra d'abord le créé sauf si vous voulez directecement le fichier db.local qui est utilisé par defaut pour la zone directe; commande:
```bash
cp db.local db.direct
```


---

### 3. Création de la zone inverse

La zone inverse permet d'associer une adresse IP à un nom de domaine.

Fichier utilisé :

```text
/etc/bind/db.inverse
```
c'est egalement nous qui le creons. par defaut c'est le fichier db.127 qui est utilisé pour la zone inverse. pas besoin de vous donner la commande pour creer le fichier db.inverse vous l'avez certainement.

Cette zone contient principalement :

- les enregistrements `PTR` ;
- les informations d'autorité ;
- les serveurs de noms.

---

## Présentation des principaux fichiers de BIND9

| Fichier | Rôle |
|:---|:---|
| `/etc/bind/named.conf` | Fichier principal de configuration |
| `/etc/bind/named.conf.options` | Options globales du serveur DNS |
| `/etc/bind/named.conf.local` | Déclaration des zones locales |
| `/etc/bind/db.direct` | Zone de résolution directe |
| `/etc/bind/db.inverse` | Zone de résolution inverse |

---

## Configuration effectuée

### Configuration du fichier `named.conf.local`

```conf
zone "interne" {
    type master;
    file "/etc/bind/db.direct";
};

zone "0.168.192.in-addr.arpa" {
    type master;
    file "/etc/bind/db.inverse";
};
```

---

### Configuration de la zone directe

```dns
$TTL    604800

@       IN      SOA     serveur.interne. root.interne. (
                        2
                        604800
                        86400
                        2419200
                        604800 )

@               IN      NS      serveur.interne.

serveur         IN      A       192.168.0.1
```

---

### Configuration de la zone inverse

```dns
$TTL    604800

@       IN      SOA     serveur.interne. root.interne. (
                        2
                        604800
                        86400
                        2419200
                        604800 )

@               IN      NS      serveur.interne.

1               IN      PTR     serveur.interne.
```

---

## Vérifications effectuées

Après la configuration, plusieurs tests ont été réalisés afin de vérifier le bon fonctionnement du serveur DNS. vous pouvez comparer vos differents resultats avec les differentes captures du dossier.

### Vérification de la syntaxe générale
pour detecter les eventuelles erreurs dans les differents fichiers

```bash
sudo named-checkconf
```

---

### Vérification de la zone directe

```bash
sudo named-checkzone interne /etc/bind/db.direct
```

---

### Vérification de la zone inverse

```bash
sudo named-checkzone 0.168.192.in-addr.arpa /etc/bind/db.inverse
```

---

### Redémarrage du service

```bash
sudo systemctl restart bind9
```

---

### Vérification de l'état du service

```bash
sudo systemctl status bind9
```

---

### Tests de résolution

Depuis Ubuntu :

```bash
ping serveur.interne
```

```bash
nslookup serveur.interne
```

Depuis la machine Windows :

```cmd
ping serveur.interne
```

```cmd
nslookup serveur.interne
```

---

## Résultat

Les différents tests effectués montrent que :

- la configuration des zones DNS est valide ;
- le service BIND9 démarre correctement ;
- la résolution directe fonctionne ;
- la résolution inverse fonctionne ;
- le client Windows peut communiquer avec le serveur à l'aide du nom de domaine `serveur.interne`.