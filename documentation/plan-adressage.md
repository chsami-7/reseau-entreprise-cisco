# Plan d'adressage IPv4

## 1. Organisation des VLAN

L'infrastructure est segmentée en cinq VLAN afin de séparer les départements et l'administration des équipements réseau.

| VLAN | Nom | Réseau | Masque | Passerelle |
|---|---|---|---|---|
| 10 | ADMINISTRATION | 192.168.10.0/29 | 255.255.255.248 | 192.168.10.1 |
| 20 | COMPTABILITE | 192.168.20.0/28 | 255.255.255.240 | 192.168.20.1 |
| 30 | ATELIER | 192.168.30.0/27 | 255.255.255.224 | 192.168.30.1 |
| 40 | SERVEUR | 192.168.40.0/30 | 255.255.255.252 | 192.168.40.1 |
| 99 | MANAGEMENT | 192.168.99.0/29 | 255.255.255.248 | 192.168.99.1 |

## 2. Adresses IP des équipements

| Équipement | Adresse IPv4 | Mode d'attribution |
|---|---|---|
| R1 — VLAN 10 | 192.168.10.1 | Statique |
| R1 — VLAN 20 | 192.168.20.1 | Statique |
| R1 — VLAN 30 | 192.168.30.1 | Statique |
| R1 — VLAN 40 | 192.168.40.1 | Statique |
| R1 — VLAN 99 | 192.168.99.1 | Statique |
| S1 | 192.168.99.2 | Statique |
| S2 | 192.168.99.3 | Statique |
| S3 | 192.168.99.4 | Statique |
| Server0 | 192.168.40.2 | Statique |
| PC0 à PC5 | Selon leur VLAN | DHCP |

## 3. Configuration DHCP

Le routeur Cisco R1 assure le rôle de serveur DHCP pour les VLAN 10, 20 et 30.

Chaque pool DHCP fournit :
- Une adresse IPv4 appartenant au sous-réseau du département.
- Le masque de sous-réseau.
- La passerelle par défaut.
- L'adresse du serveur DNS : `192.168.40.2`.

Les adresses des passerelles sont exclues de l'attribution DHCP.

## 4. Routage inter-VLAN

Le routage inter-VLAN est réalisé sur R1 à l'aide de sous-interfaces utilisant l'encapsulation IEEE 802.1Q.

| Sous-interface R1 | VLAN associé |
|---|---|
| GigabitEthernet0/0.10 | 10 |
| GigabitEthernet0/0.20 | 20 |
| GigabitEthernet0/0.30 | 30 |
| GigabitEthernet0/0.40 | 40 |
| GigabitEthernet0/0.99 | 99 |

Les liaisons entre R1 et S1, ainsi qu'entre S1, S2 et S3, sont configurées en mode trunk.