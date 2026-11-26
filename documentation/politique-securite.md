# Politique de sécurité réseau

## 1. Objectifs

L'infrastructure réseau est sécurisée à l'aide de VLAN, de listes de contrôle d'accès (ACL) et du protocole SSH.

Les principaux objectifs sont :
- Séparer les départements de l'entreprise.
- Contrôler les communications entre les VLAN.
- Protéger les accès administratifs aux équipements Cisco.
- Maintenir l'accès aux services réseau internes.

## 2. Segmentation du réseau

| VLAN | Département | Réseau IPv4 |
|---|---|---|
| 10 | Administration | 192.168.10.0/29 |
| 20 | Comptabilité | 192.168.20.0/28 |
| 30 | Atelier | 192.168.30.0/27 |
| 40 | Serveur | 192.168.40.0/30 |
| 99 | Management | 192.168.99.0/29 |

Le VLAN 99 est réservé à l'administration des switches Cisco.

## 3. Contrôle des communications par ACL

### 3.1 Blocage Atelier → Comptabilité

**ACL : `BLOCAGE_ATELIER_COMPTA`**

Appliquée sur `GigabitEthernet0/0.30` en entrée (`in`).

```cisco
ip access-list extended BLOCAGE_ATELIER_COMPTA
 deny ip 192.168.30.0 0.0.0.31 192.168.20.0 0.0.0.15
 permit ip any any
```

Cette ACL empêche les équipements du VLAN 30 d'envoyer du trafic vers le VLAN 20, tout en autorisant les autres communications qui ne correspondent pas à la règle de blocage.

### 3.2 Blocage Comptabilité → Administration

**ACL : `BLOCAGE_COMPTA_ADMIN`**

Appliquée sur `GigabitEthernet0/0.20` en entrée (`in`).

```cisco
ip access-list extended BLOCAGE_COMPTA_ADMIN
 permit icmp 192.168.20.0 0.0.0.15 192.168.10.0 0.0.0.7 echo-reply
 deny ip 192.168.20.0 0.0.0.15 192.168.10.0 0.0.0.7
 permit ip any any
```

Cette configuration bloque les communications initiées depuis la Comptabilité vers l'Administration, avec une exception permettant les réponses ICMP Echo Reply.

Cette exception autorise notamment les réponses aux pings envoyés depuis l'Administration. Elle ne constitue pas un filtrage à états et n'autorise pas automatiquement les réponses TCP ou UDP.

## 4. Sécurisation de l'administration réseau

### 4.1 Protocole SSH

L'administration à distance de R1, S1, S2 et S3 est réalisée avec SSH.

Configuration mise en place :
- SSH version 2.
- Clés RSA de 2048 bits.
- Authentification avec un compte administrateur local.
- Accès Telnet désactivé sur les lignes VTY configurées.

### 4.2 VLAN de management

Les interfaces de management utilisent les adresses suivantes :

| Équipement | Adresse IPv4 |
|---|---|
| R1 | 192.168.99.1 |
| S1 | 192.168.99.2 |
| S2 | 192.168.99.3 |
| S3 | 192.168.99.4 |

Les connexions SSH vers le VLAN 99 sont contrôlées par une ACL sur R1.

### 4.3 Restriction des accès SSH

**ACL : `SECURITE_MANAGEMENT`**

Appliquée sur `GigabitEthernet0/0.99` en sortie (`out`).

```cisco
ip access-list extended SECURITE_MANAGEMENT
 permit tcp 192.168.10.0 0.0.0.7 192.168.99.0 0.0.0.7 eq 22
 deny tcp any 192.168.99.0 0.0.0.7 eq 22
 permit ip any any
```

Cette ACL autorise les connexions SSH provenant du VLAN Administration vers le VLAN Management et bloque les autres connexions SSH traversant cette sous-interface.

Des ACL standard `SSH_ADMIN` ont également été configurées sur les lignes VTY des équipements pour limiter les sources autorisées.

## 5. Tests de sécurité

Les tests ont été réalisés avec Cisco Packet Tracer.

| Test | Résultat attendu | Résultat obtenu |
|---|---|---|
| Atelier → Comptabilité | Bloqué | ✅ |
| Comptabilité → Administration | Bloqué | ✅ |
| Administration → Comptabilité (ICMP) | Autorisé | ✅ |
| Administration → Serveur | Autorisé | ✅ |
| Comptabilité → Serveur | Autorisé | ✅ |
| Atelier → Serveur | Autorisé | ✅ |
| PC0 → SSH S1, S2, S3 | Autorisé | ✅ |
| PC2 → SSH S1, S2, S3 | Bloqué | ✅ |
| PC4 → SSH S1 | Bloqué | ✅ |

Les tests montrent que les règles de filtrage fonctionnent dans les scénarios vérifiés.

## 6. Analyse du trafic

Le mode Simulation de Cisco Packet Tracer a permis d'observer le rejet d'un paquet ICMP envoyé depuis l'Atelier vers la Comptabilité.

Le paquet atteint R1, puis est bloqué par l'ACL appliquée en entrée sur la sous-interface du VLAN 30.

Cette analyse permet de visualiser concrètement le fonctionnement des ACL et de vérifier leur efficacité.

## 7. Limites et améliorations possibles

Cette infrastructure constitue une simulation pédagogique. Plusieurs améliorations pourraient être envisagées :

- Renforcement du contrôle d'accès aux ports des switches avec Port Security.
- Protection des échanges DHCP avec DHCP Snooping.
- Centralisation des journaux avec Syslog.
- Mise en place d'un filtrage à états pour gérer plus finement les communications.
- Durcissement des accès administratifs et gestion sécurisée des identifiants.

Les ACL configurées sont sans état : elles filtrent les paquets selon des critères prédéfinis et ne suivent pas automatiquement les connexions établies.