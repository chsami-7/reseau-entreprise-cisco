# Conception et sécurisation d'un réseau d'entreprise — Cisco Packet Tracer

##  Présentation du projet

Projet personnel réalisé dans le cadre de mon apprentissage de l'administration et de la sécurisation des infrastructures réseau.

L'objectif est de concevoir une infrastructure réseau pour une PME composée de trois départements : Administration, Comptabilité et Atelier.

Le réseau doit assurer la communication entre les différents services tout en appliquant des politiques de sécurité pour contrôler les accès aux ressources internes.

##  Architecture réseau
<!-- 
![Topologie réseau](captures/topologie.png) -->

L'infrastructure comprend :
- 1 routeur Cisco 2911.
- 3 switches Cisco 2960.
- 6 postes clients.
- 1 serveur interne.

Le routage inter-VLAN est assuré par une architecture **Router-on-a-Stick**, utilisant des sous-interfaces 802.1Q.

##  Segmentation réseau

| VLAN | Département | Réseau IPv4 | Passerelle |
|---|---|---|---|
| 10 | Administration | 192.168.10.0/29 | 192.168.10.1 |
| 20 | Comptabilité | 192.168.20.0/28 | 192.168.20.1 |
| 30 | Atelier | 192.168.30.0/27 | 192.168.30.1 |
| 40 | Serveur | 192.168.40.0/30 | 192.168.40.1 |
| 99 | Management | 192.168.99.0/29 | 192.168.99.1 |

##  Services réseau configurés

**DHCP :** attribution automatique des paramètres IPv4 aux postes clients des trois départements.

**DNS :** résolution du nom `intranet.entreprise.test` vers l'adresse `192.168.40.2`.

**HTTP :** hébergement d'un intranet accessible depuis le réseau interne.

##  Sécurisation de l'infrastructure

### Contrôle des communications par ACL

Configuration de listes de contrôle d'accès Cisco permettant notamment de :

- Bloquer les communications de l'Atelier vers la Comptabilité.
- Empêcher la Comptabilité d'initier des communications vers l'Administration.
- Autoriser les réponses ICMP nécessaires aux tests de connectivité depuis l'Administration.

### Administration sécurisée avec SSH

- Configuration de SSH version 2 sur le routeur et les switches.
- Génération de clés RSA de 2048 bits.
- Authentification par comptes locaux.
- Désactivation de Telnet sur les lignes VTY configurées.
- Mise en place d'un VLAN de management dédié.
- Filtrage des connexions SSH vers le VLAN 99 pour réserver l'administration distante aux postes du VLAN Administration.

##  Validation et tests

Les tests réalisés dans Cisco Packet Tracer comprennent :

| Test | Résultat |
|---|---|
| Communication des départements avec le serveur | ✅ Réussi |
| Blocage Atelier → Comptabilité | ✅ Validé |
| Blocage Comptabilité → Administration | ✅ Validé |
| Ping Administration → Comptabilité | ✅ Réussi |
| Résolution DNS interne | ✅ Réussi |
| Accès HTTP à l'intranet | ✅ Réussi |
| Connexions SSH depuis l'Administration | ✅ Réussi |
| Blocage SSH depuis les autres départements | ✅ Validé sur les scénarios testés |

##  Analyse du trafic

Utilisation du mode Simulation de Cisco Packet Tracer pour examiner :

- Les trames Ethernet et l'encapsulation 802.1Q.
- Les communications ICMP.
- Le comportement des ACL lors du rejet de paquets.
- Les échanges DNS.
- Le fonctionnement du protocole DHCP (DORA).

##  Technologies utilisées

**Cisco Packet Tracer · Cisco IOS · VLAN · IPv4 · 802.1Q · Routage inter-VLAN · DHCP · DNS · HTTP · ACL · SSH**

##  Compétences mises en pratique

- Conception d'une topologie réseau d'entreprise.
- Élaboration d'un plan d'adressage IPv4.
- Configuration des switches et routeurs Cisco.
- Segmentation et routage inter-VLAN.
- Déploiement de services réseau.
- Mise en place de règles de filtrage.
- Sécurisation de l'administration des équipements.
- Tests de connectivité et diagnostic réseau.