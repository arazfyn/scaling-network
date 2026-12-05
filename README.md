# Scaling Network

**Infrastructure réseau hiérarchique multi-sites, redondante et sécurisée, réalisée sous Cisco Packet Tracer.**

Ce projet présente la conception et le déploiement d'un réseau d'entreprise qui relie un campus principal (HQ) à une succursale (Branch) par un tunnel VPN IPsec site à site. L'architecture suit le modèle hiérarchique Cisco et vise trois objectifs : la haute disponibilité, la segmentation des flux et l'évolutivité.

| | |
|---|---|
| **Contexte** | Projet de synthèse « Conception d'architecture », Bachelier en informatique et systèmes |
| **Établissement** | EAFC – Institut supérieur d'Uccle |
| **Année académique** | 2025-2026 |
| **Outil** | Cisco Packet Tracer 8.2.2 |
| **Statut** | Fonctionnel ; corrections identifiées, en cours d'application (voir [Limites connues](#limites-connues-et-corrections)) |

---

## Sommaire

1. [Schéma simplifié](#schéma-simplifié)
2. [Protocoles par équipement](#protocoles-par-équipement)
3. [Topologie détaillée](#topologie-détaillée)
4. [Architecture](#architecture)
5. [Plan d'adressage](#plan-dadressage)
6. [Sécurité](#sécurité)
7. [Haute disponibilité](#haute-disponibilité)
8. [Structure du dépôt](#structure-du-dépôt)
9. [Mise en route et vérification](#mise-en-route-et-vérification)
10. [Limites connues et corrections](#limites-connues-et-corrections)
11. [Auteur](#auteur)

---

## Schéma simplifié

```mermaid
flowchart TB
    subgraph HQ["Campus principal (HQ)"]
        HQACC["<b>Switchs d'accès x5</b><br/>Catalyst 2960<br/>VLAN, trunk 802.1Q<br/>PVST+, PortFast<br/>BPDU Guard, SSH v2"]
        HQCORE["<b>HQ_MLSW1 / HQ_MLSW2</b><br/>Catalyst 3650<br/>Routage inter-VLAN<br/>HSRP, OSPF<br/>EtherChannel LACP<br/>DHCP relay"]
        WLC["<b>HQ_WLC</b><br/>WLC 2504<br/>CAPWAP"]
        HQFWL["<b>HQ_FWL</b><br/>ASA 5506-X<br/>ACL, PAT, OSPF<br/>VPN IPsec IKEv1"]
        DMZ["<b>DMZ</b><br/>10.10.10.0/27<br/>DHCP x2, DNS<br/>HTTP, SMTP, FTP"]
        HQACC -->|"Trunks 802.1Q"| HQCORE
        WLC ---|"VLAN 100"| HQCORE
        HQCORE -->|"Liens routés /30"| HQFWL
        HQFWL --- DMZ
    end

    subgraph WAN["Internet (simulé)"]
        HQISP["<b>HQ_ISP</b><br/>Routeur 2911<br/>OSPF"]
        INET["<b>INTERNET</b><br/>Routeur 2911<br/>OSPF"]
        BISP["<b>BRANCH_ISP</b><br/>Routeur 2911<br/>OSPF"]
        CLOUD["<b>Zone Cloud</b><br/>Serveur + VM"]
        HQISP ---|"Série"| INET
        INET ---|"Série"| BISP
        INET --- CLOUD
    end

    subgraph BR["Succursale (Branch)"]
        BFWL["<b>BRANCH_FWL</b><br/>ASA 5506-X<br/>ACL, PAT, OSPF<br/>VPN IPsec IKEv1"]
        BCORE["<b>B_MLSW1 / B_MLSW2</b><br/>Catalyst 3650<br/>Routage inter-VLAN<br/>HSRP, OSPF<br/>EtherChannel LACP<br/>DHCP relay"]
        BACC["<b>Switchs d'accès x4</b><br/>Catalyst 2960<br/>VLAN, trunk 802.1Q<br/>PVST+, PortFast<br/>BPDU Guard, SSH v2"]
        BFWL -->|"Liens routés /30"| BCORE
        BCORE -->|"Trunks 802.1Q"| BACC
    end

    HQFWL --- HQISP
    BISP --- BFWL
    HQFWL <-.->|"Tunnel IPsec site à site"| BFWL
```

---

## Protocoles par équipement

| Équipement | Modèle | Rôle | Protocoles et fonctions |
|---|---|---|---|
| Switchs d'accès HQ (H&S, BUS, ENG, A&D, IT) | Catalyst 2960-24TT | Couche accès | VLAN, trunk 802.1Q (VLAN natif 666), DTP désactivé, PVST+, PortFast, BPDU Guard, VLAN 999 « trou noir », SSH v2 |
| Switchs d'accès Branch (H&S, BUS, ENG, A&D) | Catalyst 2960-24TT | Couche accès | Identiques aux switchs d'accès HQ |
| HQ_MLSW1 / HQ_MLSW2 | Catalyst 3650-24PS | Distribution / cœur | Routage inter-VLAN (SVI), HSRP (actif / standby), OSPF area 0, EtherChannel LACP (3 liens), DHCP relay, PVST+, SSH v2 |
| B_MLSW1 / B_MLSW2 | Catalyst 3650-24PS | Distribution / cœur | Routage inter-VLAN (SVI), HSRP (actif / standby), OSPF area 0, EtherChannel LACP (2 liens), DHCP relay, PVST+, SSH v2 |
| HQ_FWL | ASA 5506-X | Périmètre HQ | Zones INSIDE (100) / DMZ (70) / OUTSIDE (0), ACL étendues, PAT, OSPF, VPN IPsec IKEv1 (3DES, SHA, DH 2) |
| BRANCH_FWL | ASA 5506-X | Périmètre Branch | Zones INSIDE (100) / OUTSIDE (0), ACL étendues, PAT, OSPF, VPN IPsec IKEv1 |
| HQ_ISP, INTERNET, BRANCH_ISP | Routeur 2911 | Simulation WAN | OSPF, liaisons série |
| HQ_WLC | WLC 2504 | Contrôleur sans fil | CAPWAP, gestion des points d'accès légers (LAP) |
| DHCP_1, DHCP_2 | Server-PT | Services DMZ | DHCP (pools par VLAN, via relais) |
| DNS, WEB, EMAIL, FTP | Server-PT | Services DMZ | DNS, HTTP, SMTP, FTP |

---

## Topologie détaillée

**Campus principal (HQ)**

![Topologie HQ](topology/main.png)

**Succursale (Branch)**

![Topologie Branch](topology/branch.png)

**Interconnexion Internet et tunnel VPN**

![Internet et VPN](topology/internet-vpn.png)

---

## Architecture

Le réseau repose sur le modèle hiérarchique Cisco. Les couches distribution et cœur sont regroupées (*collapsed core*) sur une paire de switchs multicouches par site.

| Couche | Rôle |
|---|---|
| **Accès** | Connexion des terminaux : ports de données Fa0/3-20, ports WLAN Fa0/21-24, ports inutilisés dans le VLAN 999. |
| **Distribution / cœur** | Routage inter-VLAN, passerelle redondante (HSRP), agrégation de liens (EtherChannel), routage dynamique (OSPF). |
| **Périmètre** | Filtrage, translation d'adresses, isolation de la DMZ, terminaison du tunnel VPN. |

Chaque switch d'accès est relié aux deux switchs multicouches. Ce double uplink supprime tout point unique de défaillance au niveau de la distribution.

---

## Plan d'adressage

### Réseaux utilisateurs

| Site | VLAN | Usage | Réseau | Passerelle virtuelle (HSRP) |
|---|---|---|---|---|
| HQ | 10 | Santé et Sciences | 172.10.0.0/16 | 172.10.0.1 |
| HQ | 20 | Business | 172.20.0.0/16 | 172.20.0.1 |
| HQ | 30 | Engineering | 172.30.0.0/16 | 172.30.0.1 |
| HQ | 40 | Art & Design | 172.40.0.0/16 | 172.40.0.1 |
| HQ | 50 | Informatique | 172.50.0.0/16 | 172.50.0.1 |
| HQ | 99 | Management | 192.168.1.0/24 | 192.168.1.1 |
| HQ | 100 | Sans-fil | 10.10.0.0/16 | 10.10.0.1 |
| Branch | 60 | Santé et Sciences | 172.60.0.0/16 | 172.60.0.1 |
| Branch | 70 | Business | 172.70.0.0/16 | 172.70.0.1 |
| Branch | 80 | Engineering | 172.80.0.0/16 | 172.80.0.1 |
| Branch | 90 | Art & Design | 172.90.0.0/16 | 172.90.0.1 |
| Branch | 200 | Sans-fil | 10.21.0.0/16 | 10.21.0.1 |
| Les deux | 666 | VLAN natif des trunks | – | – |
| Les deux | 999 | Ports inutilisés (trou noir) | – | Aucune SVI |

### DMZ (10.10.10.0/27)

| Équipement | Adresse IP |
|---|---|
| HQ_FWL (interface DMZ) | 10.10.10.1 |
| DHCP_1 | 10.10.10.5 |
| DHCP_2 | 10.10.10.5 (conflit, voir correction n° 4) |
| DNS | 10.10.10.7 |
| WEB | 10.10.10.8 |
| EMAIL | 10.10.10.9 |
| FTP | 10.10.10.10 |

### Liaisons point à point

| Liaison | Réseau |
|---|---|
| HQ_MLSW1 – HQ_FWL | 10.20.20.32/30 |
| HQ_MLSW2 – HQ_FWL | 10.20.20.36/30 |
| HQ_FWL – HQ_ISP | 105.100.50.0/30 |
| HQ_ISP – INTERNET | 20.20.20.0/30 |
| INTERNET – BRANCH_ISP | 30.30.30.0/30 |
| BRANCH_ISP – BRANCH_FWL | 205.200.100.0/30 |
| BRANCH_FWL – B_MLSW1 / B_MLSW2 | 10.0.0.40/30, 10.0.0.44/30 |

---

## Sécurité

**Couche 2**
- Un VLAN par département, pour limiter les domaines de diffusion et la propagation latérale.
- Trunks avec un VLAN natif dédié et inutilisé (666) et DTP désactivé, contre le VLAN hopping.
- VLAN 999 « trou noir » pour les ports inutilisés : ports désactivés, sans SVI ni pool DHCP.
- PortFast et BPDU Guard sur les ports d'accès, pour bloquer l'insertion de switchs non autorisés.

**Administration**
- Accès distant en SSH v2 uniquement, avec authentification locale.
- ACL standard sur les lignes VTY, `exec-timeout` et bannière d'avertissement.

**Périmètre**
- Pare-feux ASA à niveaux de sécurité hiérarchisés : INSIDE (100), DMZ (70), OUTSIDE (0).
- ACL étendue `RES-ACCESS`, appliquée en entrée des interfaces OUTSIDE et DMZ. Elle autorise uniquement ICMP, DHCP, DNS, HTTP, SMTP, FTP et CAPWAP, et refuse tout le reste par défaut.
- PAT des réseaux internes vers Internet.
- Services partagés isolés en DMZ.

**Interconnexion des sites**
- Tunnel VPN IPsec site à site entre les deux ASA (IKEv1, ESP 3DES / SHA-HMAC, Diffie-Hellman groupe 2, clé pré-partagée).
- Trafic à chiffrer défini par l'ACL `VPN-ACL`.

---

## Haute disponibilité

| Mécanisme | Mise en œuvre |
|---|---|
| Passerelle redondante | HSRP sur chaque VLAN : switch principal en priorité 110 (actif), secondaire en 90 (standby), avec preempt. |
| Agrégation de liens | EtherChannel LACP entre les deux switchs multicouches : 3 liens à HQ, 2 à Branch. |
| Chemins redondants | Double uplink de chaque switch d'accès ; boucles gérées par Spanning Tree. |
| Routage dynamique | OSPF area 0, pour une reconvergence automatique en cas de perte de lien. |
| Services | Deux serveurs DHCP déclarés en relais sur chaque SVI. |

---

## Structure du dépôt

```
scaling-network/
├── scaling-network.pkt     Projet Cisco Packet Tracer (8.2.2)
├── configs/                Running-config de chaque équipement (18 fichiers)
├── topology/               Captures de la topologie
├── docs/
│   └── PROJET_SCANET.pdf   Dossier technique
├── CORRECTIONS.md          Analyse des problèmes et procédures de correction
└── README.md
```

---

## Mise en route et vérification

**Ouverture**
1. Ouvrir `scaling-network.pkt` avec Cisco Packet Tracer 8.2.2 ou une version ultérieure.
2. Utiliser *Fast Forward Time* pour accélérer la convergence du Spanning Tree.

**Commandes de vérification**

| Domaine | Commandes |
|---|---|
| Accès | `show interfaces status`, `show vlan brief`, `show spanning-tree` |
| Distribution | `show standby brief`, `show etherchannel summary` |
| Routage | `show ip route`, `show ip ospf neighbor` |
| Pare-feu et VPN | `show crypto isakmp sa`, `show crypto ipsec sa`, `show nat` |

**Scénarios de test**

| Scénario | Résultat attendu |
|---|---|
| Ping d'un PC Santé et Sciences (HQ) vers un PC Santé et Sciences (Branch) | Réponse reçue ; compteurs `encaps/decaps` du tunnel incrémentés |
| Coupure d'un lien de l'EtherChannel | Trafic maintenu sur les liens restants |
| Arrêt du switch HSRP actif | Reprise de la passerelle par le switch standby |

---

## Limites connues et corrections

Une revue des configurations a identifié les écarts suivants. Pour chacun, [CORRECTIONS.md](CORRECTIONS.md) détaille l'analyse, l'impact, la procédure de correction et la méthode de vérification.

| N° | Problème | Impact | Priorité | Statut |
|---|---|---|---|---|
| 1 | ACL des lignes VTY incorrecte ; switchs d'accès sans adresse de management | Administration SSH à distance impossible | Haute | À corriger |
| 2 | Le WLAN HQ (10.10.0.0/16) chevauche la DMZ (10.10.10.0/27) | Les clients sans fil HQ ne joignent pas les serveurs de la DMZ | Haute | À corriger |
| 3 | Absence d'exemption NAT pour le trafic VPN | Le trafic inter-sites risque de ne pas emprunter le tunnel | Haute | À corriger |
| 4 | DHCP_1 et DHCP_2 configurés avec la même adresse IP | Conflit d'adresse ; aucune redondance DHCP effective | Haute | À corriger |
| 5 | Adjacence OSPF entre les ASA et les routeurs FAI | Réseaux internes annoncés vers Internet | Moyenne | À corriger |
| 6 | Zone Cloud non adressée | Aucun test de sortie Internet possible | Moyenne | À corriger |
| 7 | Running-config non sauvegardée sur 14 équipements | Perte de configuration au redémarrage | Moyenne | À corriger |
| 8 | PVST+ configuré au lieu de Rapid PVST+ | Convergence de 30 à 50 secondes | Basse | À corriger |
| 9 | Pare-feux conservant le nom d'hôte par défaut | Identification ambiguë | Basse | À corriger |
| 10 | Plages 172.10 et 172.40 à 172.90 hors de l'espace privé RFC 1918 | Conflit potentiel avec des adresses publiques | Basse | Évolution |
| 11 | Algorithmes VPN obsolètes et mots de passe de laboratoire | Non conforme à un environnement de production | Basse | Évolution |
| 12 | Incohérences mineures entre la documentation et la configuration | Qualité documentaire | Basse | À corriger |

---

## Auteur

**Araz Shirkoobi**, étudiant en Bachelier en informatique et systèmes à l'EAFC – Institut supérieur d'Uccle.

[github.com/arazfyn](https://github.com/arazfyn)
