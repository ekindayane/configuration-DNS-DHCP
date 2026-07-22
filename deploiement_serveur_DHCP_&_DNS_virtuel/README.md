
# 🌐 Déploiement et configuration d'un serveur DNS et DHCP virtuel

## 📖 Présentation du projet

Ce projet consiste à déployer et configurer des services DNS (*Domain Name System*) et DHCP (*Dynamic Host Configuration Protocol*) dans un environnement virtualisé.

L'infrastructure repose sur deux machines virtuelles créées avec **VirtualBox** :

- 🐧 Une machine Ubuntu Desktop assurant les rôles de serveur DNS et DHCP ;
- 🖥️ Une machine Windows 10 jouant le rôle de client.

---

## 🎯 Objectifs

- ✅ Déployer un serveur DNS sous Ubuntu ;
- ✅ Configurer une zone de résolution directe et une zone de résolution inverse ;
- ✅ Mettre en place un serveur DHCP ;
- ✅ Réserver une adresse IP spécifique pour une machine ou equipement du reseau ;
- ✅ Manipuler les outils d'administration réseau sous Linux.
- ✅ Vérifier le fonctionnement des services.

---

## 🛠️ Technologies utilisées

| Technologie | Rôle |
|:---|:----|
| 💻 VirtualBox | Création des machines virtuelles |
| 🐧 Ubuntu Desktop | Serveur DNS et DHCP |
| 🖥️ Windows 10 | Client |
| 🌍 BIND9 | Service DNS |
| 📡 ISC DHCP Server | Service DHCP |

---

## 🏗️ Architecture réseau
pour la mise en place de mon projet j'ai créé duex machines virtuelles (une ubuntu officiant comme serveur et une autre windows jouant le role de client) tous deux en reseau isolé du trafic de ma machine physique et de internet.

| Paramètre | Valeur |
|:---|:----|
| 🌐 Réseau | `192.168.0.0/24` |
|  Serveur Ubuntu | `192.168.0.1` |
|  Plage DHCP | `192.168.0.22 - 192.168.0.100` |
|  Adresse réservée | `192.168.0.120` |
|  Domaine | `interne` |
|  Nom du serveur | `serveur.interne` |

---

## 🔒 Isolation réseau des machines virtuelles

Les machines virtuelles ont été configurées en mode **Host-Only (reseau privé hote)**.

Ce choix permet :

-  D'isoler l'infrastructure du réseau physique ;
-  De permettre uniquement les échanges entre les machines virtuelles ;
-  De réaliser les tests dans un environnement sécurisé.
-  de limiter les risques de perturbation du réseau principal.

---

## 📚 Déroulement du travail


1.  Création des machines virtuelles.
2.  Configuration du réseau des vm en  Host-Only.
3.  Attribution d'une adresse IP statique au serveur Ubuntu (192.168.0.1).
4.  Installation de BIND9.
5.  Création et configuration des zones directes et inverses.
6.  Installation de isc-dhcp-server.
7.  Configuration du DHCP.
8.  realisations des differents tests.

---

## 🎉 Résultats obtenus

-  Résolution DNS fonctionnelle ;
-  Attribution dynamique des adresses IP ;
-  Réservation DHCP opérationnelle ;
-  Communication réussie entre les machines.

---

## 🚀 Perspectives

- ➕ Ajouter plusieurs clients ;
- 🌐 Déployer un serveur web ;
- 🛡️ Renforcer la sécurité avec un pare-feu ;
- 🔄 Migrer vers Ubuntu Server.
-    Segmenter le réseau.



