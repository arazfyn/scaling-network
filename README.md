# 🌐 Scaling Network : infrastructure réseau hiérarchique multi-sites

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco%20Packet%20Tracer-8.2.2-1BA0D7?logo=cisco&logoColor=white)
![Statut](https://img.shields.io/badge/statut-corrections%20en%20cours-orange)
![Projet](https://img.shields.io/badge/projet-Bachelier%20Informatique%20%26%20Syst%C3%A8mes-blue)

Conception et déploiement d'une infrastructure réseau **évolutive et hautement disponible** qui relie un campus principal (**HQ**) à une succursale (**Branch**) par un **tunnel VPN IPsec site à site**.

> Projet de synthèse « Conception d'architecture » : Bachelier en informatique et systèmes, EAFC – Institut supérieur d'Uccle (2025-2026).

![Topologie du campus principal](topology/main.png)

---

## 📋 Sommaire

- [Architecture](#-architecture)
- [Technologies mises en œuvre](#-technologies-mises-en-œuvre)
- [Plan d'adressage](#-plan-dadressage)
- [Sécurité](#-sécurité)
- [Redondance](#-redondance)
- [Contenu du dépôt](#-contenu-du-dépôt)
- [Ouvrir et tester le projet](#-ouvrir-et-tester-le-projet)
- [Problèmes identifiés et corrections](#-problèmes-identifiés-et-corrections)

---

## 🏗 Architecture

Le réseau suit le **modèle hiérarchique Cisco à trois couches** :

| Couche | Équipements | Rôle |
|---|---|---|
| **Accès** | Catalyst 2960 (1 par département) | Ports d'accès VLAN 10 à 90 (Fa0/3-20), WLAN (Fa0/21-24), ports inutilisés dans le VLAN 999 |
| **Distribution / Core** | 2 × Catalyst 3650 par site (collapsed core) | Routage inter-VLAN, HSRP, EtherChannel LACP, OSPF |
| **Périmètre** | ASA 5506-X par site | Zones INSIDE / DMZ / OUTSIDE, NAT, ACL, VPN IPsec |
| **WAN** | 3 routeurs 2911 (HQ_ISP, INTERNET, BRANCH_ISP) | Simulation d'Internet |

Chaque switch d'accès est relié aux **deux** switchs multicouches, ce qui supprime tout point unique de défaillance au niveau de la distribution.

<details>
<summary>🏢 Topologie de la succursale (Branch)</summary>

![Topologie Branch](topology/branch.png)
</details>

<details>
<summary>🔒 Internet et tunnel VPN</summary>

![Internet et VPN](topology/internet-vpn.png)
</details>

---

## 🛠 Technologies mises en œuvre

| Domaine | Technologies |
|---|---|
| Commutation | VLAN, trunks 802.1Q (VLAN natif 666), DTP désactivé (`nonegotiate`), PortFast, BPDU Guard |
| Redondance | HSRP (priorité 110 / 90 + preempt), EtherChannel LACP (3 liens à HQ, 2 à Branch), PVST+ |
| Routage | OSPF (area 0), routage inter-VLAN par SVI, DHCP relay (`ip helper-address`) |
| Sécurité | Pare-feu ASA (security levels 100 / 70 / 0), ACL étendues, PAT, VLAN « trou noir » 999, SSH v2 |
| VPN | IPsec site à site IKEv1 (3DES, SHA, DH groupe 2, clé pré-partagée) |
| Services | DHCP, DNS, Web, E-mail, FTP en DMZ, contrôleur Wi-Fi WLC 2504 + points d'accès légers (CAPWAP) |

---

## 🗺 Plan d'adressage

### VLAN utilisateurs

| Site | VLAN | Nom | Réseau | Passerelle (HSRP) |
|---|---|---|---|---|
| HQ | 10 | Santé et Sciences | 172.10.0.0/16 | 172.10.0.1 |
| HQ | 20 | Business | 172.20.0.0/16 | 172.20.0.1 |
| HQ | 30 | Engineering | 172.30.0.0/16 | 172.30.0.1 |
| HQ | 40 | Art & Design | 172.40.0.0/16 | 172.40.0.1 |
| HQ | 50 | Informatique | 172.50.0.0/16 | 172.50.0.1 |
| HQ | 99 | Management | 192.168.1.0/24 | 192.168.1.1 |
| HQ | 100 | WLAN | 10.10.0.0/16 | 10.10.0.1 |
| Branch | 60 | Santé et Sciences | 172.60.0.0/16 | 172.60.0.1 |
| Branch | 70 | Business | 172.70.0.0/16 | 172.70.0.1 |
| Branch | 80 | Engineering | 172.80.0.0/16 | 172.80.0.1 |
| Branch | 90 | Art & Design | 172.90.0.0/16 | 172.90.0.1 |
| Branch | 200 | WLAN | 10.21.0.0/16 | 10.21.0.1 |
| Les deux | 666 | VLAN natif des trunks | – | – |
| Les deux | 999 | Trou noir (ports inutilisés) | – | aucune SVI |

### DMZ (10.10.10.0/27)

| Équipement | Adresse |
|---|---|
| ASA HQ (interface DMZ) | 10.10.10.1 |
| DHCP_1 | 10.10.10.5 |
| DHCP_2 | 10.10.10.5 ⚠️ voir [problème 4](CORRECTIONS.md#4--conflit-dadresse-ip-entre-dhcp_1-et-dhcp_2) |
| DNS | 10.10.10.7 |
| WEB | 10.10.10.8 |
| EMAIL | 10.10.10.9 |
| FTP | 10.10.10.10 |

### Liaisons point à point

| Liaison | Réseau |
|---|---|
| HQ_MLSW1 ↔ HQ_FWL | 10.20.20.32/30 |
| HQ_MLSW2 ↔ HQ_FWL | 10.20.20.36/30 |
| HQ_FWL ↔ HQ_ISP | 105.100.50.0/30 |
| HQ_ISP ↔ INTERNET | 20.20.20.0/30 |
| INTERNET ↔ BRANCH_ISP | 30.30.30.0/30 |
| BRANCH_ISP ↔ BRANCH_FWL | 205.200.100.0/30 |
| BRANCH_FWL ↔ B_MLSW1 / B_MLSW2 | 10.0.0.40/30, 10.0.0.44/30 |

---

## 🔐 Sécurité

- **Segmentation** : un VLAN par département pour limiter les domaines de diffusion et la propagation d'attaques.
- **Trunks durcis** : VLAN natif 666 inutilisé (protection contre le VLAN hopping), DTP désactivé.
- **VLAN 999 « trou noir »** : tous les ports inutilisés y sont placés et désactivés. Il n'a ni SVI ni pool DHCP, donc un port réactivé par erreur ne donne accès à rien.
- **BPDU Guard + PortFast** sur les ports d'accès pour empêcher le branchement d'un switch non autorisé.
- **Accès d'administration** en SSH v2 uniquement, avec comptes locaux, `exec-timeout` et bannière MOTD.
- **Pare-feu ASA** :
  - zones INSIDE (100), DMZ (70) et OUTSIDE (0) ;
  - ACL `RES-ACCESS` qui n'autorise que ICMP, DHCP, DNS, HTTP, SMTP, FTP et CAPWAP, et refuse tout le reste par défaut ;
  - PAT des réseaux internes vers Internet.
- **VPN IPsec** : la `VPN-ACL` définit le trafic HQ ↔ Branch à chiffrer.

## ♻️ Redondance

- **HSRP** sur chaque VLAN : MLSW1 est actif (priorité 110), MLSW2 en standby (90), avec preempt.
- **EtherChannel LACP** entre les deux switchs multicouches : 3 liens à HQ, 2 à Branch.
- **Double uplink** de chaque switch d'accès vers les deux switchs multicouches, géré par le Spanning Tree.
- **Deux serveurs DHCP** déclarés en `ip helper-address` sur chaque SVI.

---

## 📁 Contenu du dépôt

```
scaling-network/
├── scaling-network.pkt    # Projet Packet Tracer (version 8.2.2)
├── configs/               # Running-config de chaque équipement (18 fichiers)
├── topology/              # Captures de la topologie
├── docs/PROJET_SCANET.pdf # Dossier technique du projet
├── CORRECTIONS.md         # Détail des problèmes et commandes de correction
└── README.md
```

## ▶️ Ouvrir et tester le projet

1. Ouvrir `scaling-network.pkt` avec **Cisco Packet Tracer 8.2.2 ou plus récent**.
2. Cliquer sur **Fast Forward Time** pour faire converger le Spanning Tree (les liens passent de l'orange au vert).
3. Commandes de vérification :

| Couche | Commandes |
|---|---|
| Accès | `show interfaces status`, `show vlan brief`, `show spanning-tree` |
| Distribution | `show standby brief`, `show etherchannel summary` |
| Routage | `show ip route`, `show ip ospf neighbor` |
| Pare-feu / VPN | `show crypto isakmp sa`, `show crypto ipsec sa`, `show nat` |

**Scénarios de test :**
- ping d'un PC Santé et Sciences (HQ) vers un PC Santé et Sciences (Branch) à travers le VPN ;
- coupure d'un lien de l'EtherChannel : le trafic continue sur les liens restants ;
- arrêt du switch HSRP actif : le standby reprend la passerelle.

---

## 🐞 Problèmes identifiés et corrections

Une relecture des configurations a fait ressortir les points ci-dessous. Le détail et les commandes de correction sont dans **[CORRECTIONS.md](CORRECTIONS.md)**.

| # | Problème | Impact | Gravité | Statut |
|---|---|---|---|---|
| 1 | ACL 2 des lignes VTY mal écrite, et switchs d'accès sans adresse dans le VLAN 99 | Administration SSH à distance impossible | 🔴 Élevée | ⬜ À corriger |
| 2 | Sous-réseau WLAN HQ (10.10.0.0/16) qui chevauche la DMZ (10.10.10.0/27) | Les clients Wi-Fi HQ ne peuvent pas joindre les serveurs DMZ | 🔴 Élevée | ⬜ À corriger |
| 3 | Pas d'exemption NAT pour le trafic VPN | Le trafic HQ ↔ Branch est translaté et risque de ne pas passer par le tunnel | 🔴 Élevée | ⬜ À corriger |
| 4 | DHCP_1 et DHCP_2 ont la même IP (10.10.10.5) | Conflit d'adresse, pas de redondance DHCP réelle | 🔴 Élevée | ⬜ À corriger |
| 5 | OSPF établi entre les ASA et les routeurs FAI | Les réseaux internes sont annoncés sur « Internet » | 🟠 Moyenne | ⬜ À corriger |
| 6 | Zone Cloud (GOOGLE) non configurée | Le serveur et la VM n'ont pas d'IP, et 8.0.0.0/8 est annoncé sans exister | 🟠 Moyenne | ⬜ À corriger |
| 7 | Running-config non sauvegardée sur plusieurs équipements | Configuration perdue au redémarrage de l'équipement | 🟠 Moyenne | ⬜ À corriger |
| 8 | PVST+ configuré au lieu de Rapid PVST+ annoncé dans le dossier | Convergence plus lente (30 à 50 s) | 🟡 Faible | ⬜ À corriger |
| 9 | Pare-feux encore nommés `ciscoasa` | Identification et logs ambigus | 🟡 Faible | ⬜ À corriger |
| 10 | Plages 172.10, 172.40 à 172.90 hors du privé RFC 1918 | Conflit possible avec de vraies adresses publiques | 🟡 Faible | 💡 Évolution |
| 11 | Chiffrement VPN obsolète (3DES, DH groupe 2) et mot de passe `cisco` partout | Acceptable en labo, pas en production | 🟡 Faible | 💡 Évolution |
| 12 | Incohérences mineures dans la documentation et la bannière | Présentation | 🟡 Faible | ⬜ À corriger |

---

## 👤 Auteur

**Araz Shirkoobi**, étudiant en Bachelier Informatique et Systèmes à l'EAFC Uccle.
