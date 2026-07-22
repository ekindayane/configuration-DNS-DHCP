
# Configuration et vérification de la machine cliente Windows

## Présentation de l'hôte

Dans  l'infrastructure mise en place, une machine virtuelle sous **Windows 10** joue le rôle d'hôte client. Elle est utilisée pour vérifier le bon fonctionnement des services DNS et DHCP déployés sur le serveur Ubuntu.

L'hôte représente une machine d'un réseau local capable d'obtenir automatiquement sa configuration réseau et d'interagir avec les services mis à sa disposition.

---

## Pourquoi avoir choisi Windows 10 ?

  Afin de reproduire un environnement assez proche des infrastructures professionnelles j'ai opté pourle SE windows .mon  choix de Windows 10 comme machine cliente  se justifie par plusieurs raisons comme:

- il s'agit du système d'exploitation le plus répandu dans les entreprises ;
- il permet de simuler un poste utilisateur réel ;
- il intègre des outils de diagnostic réseau tels que `ping`, `nslookup` et `ipconfig` ;
- il facilite la vérification des services DNS et DHCP ;
- il permet de valider l'interopérabilité entre Linux et Windows.



---

### Paramétrage de la machine virtuelle

La machine virtuelle a egalement été créée sous **VirtualBox** et configurée pour communiquer avec le serveur Ubuntu via un réseau privé.


## Configuration réseau sous Windows

Les paramètres réseau ont été configurés depuis le panneau de configuration.

### Étapes réalisées

1. Ouvrir le **Panneau de configuration**.
2. Accéder à :

```text
Réseau et Internet -->  Centre Réseau et partage -->  Modifier les paramètres de la carte
```

3. Faire un clic droit sur la carte réseau utilisée puis sélectionner :

```text
Propriétés
```

4. Sélectionner :

```text
Protocole Internet version 4 (TCP/IPv4)
```

5. Cliquer sur :

```text
Propriétés
```

6. Activer les options suivantes :

- Obtenir une adresse IP automatiquement ;
- Obtenir les adresses des serveurs DNS automatiquement.

---

## Vérification du service DHCP

Après la configuration, plusieurs commandes sont exécutées afin de vérifier l'attribution automatique des paramètres réseau.

### Afficher la configuration réseau

```cmd
ipconfig /all
```

Cette commande permet de vérifier :

- l'adresse IP attribuée ;
- le masque de sous-réseau ;
- le serveur DHCP ;
- le serveur DNS ;
- la durée du bail DHCP.

---

### Libérer l'adresse IP actuelle

```cmd
ipconfig /release
```

---

### Demander une nouvelle adresse IP

```cmd
ipconfig /renew
```

---

## Vérification du service DNS

Une fois l'adresse IP obtenue, plusieurs tests ont été réalisés pour vérifier le fonctionnement du serveur DNS.

### Vérification de la résolution DNS

```cmd
nslookup serveur.interne
```

Le résultat attendu est l'affichage de l'adresse IP :

```text
192.168.0.1
```

---

### Test de connectivité avec le serveur

```cmd
ping serveur.interne
```

---

### Test direct avec l'adresse IP

```cmd
ping 192.168.0.1
```

---

## Résultats obtenus

Les vérifications effectuées montrent que :

- la machine Windows reçoit automatiquement sa configuration réseau ;
- la réservation DHCP fonctionne correctement ;
- le serveur DNS répond aux requêtes ;
- le nom de domaine `serveur.interne` est correctement résolu ;
- la communication entre les machines virtuelles est opérationnelle.

L'hôte Windows valide ainsi le bon fonctionnement global de l'infrastructure DNS et DHCP mise en place.

---

## Captures d'écran

Ce dossier contient également les différentes captures illustrant :

- la configuration réseau de Windows ;
- les propriétés IPv4 ;
- l'attribution automatique de l'adresse IP ;
- les résultats des commandes `ipconfig`, `ping` et `nslookup`.