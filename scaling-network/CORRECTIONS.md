# Analyse des problèmes et procédures de correction

Ce document présente les écarts relevés lors de la revue des configurations de `scaling-network.pkt`. Les running-configs analysées se trouvent dans [`configs/`](configs/).

Chaque point est structuré de la même façon : constat, impact, correction et vérification.

**Ordre d'application.** Les corrections doivent être appliquées dans l'ordre de leur numéro. En particulier, le point 3 (exemption NAT) doit précéder le point 5 (OSPF vers les FAI), faute de quoi la liaison HQ – Branch serait interrompue tant que le tunnel n'est pas opérationnel.

**Sauvegarde.** Après chaque correction, enregistrer la configuration avec `copy running-config startup-config` (IOS) ou `write memory` (ASA).

## Récapitulatif

| N° | Problème | Priorité |
|---|---|---|
| [1](#1-administration-ssh-inopérante) | Administration SSH inopérante | Haute |
| [2](#2-chevauchement-entre-le-wlan-hq-et-la-dmz) | Chevauchement entre le WLAN HQ et la DMZ | Haute |
| [3](#3-absence-dexemption-nat-pour-le-trafic-vpn) | Absence d'exemption NAT pour le trafic VPN | Haute |
| [4](#4-conflit-dadresse-ip-entre-dhcp_1-et-dhcp_2) | Conflit d'adresse IP entre DHCP_1 et DHCP_2 | Haute |
| [5](#5-adjacence-ospf-avec-les-routeurs-des-fai) | Adjacence OSPF avec les routeurs des FAI | Moyenne |
| [6](#6-zone-cloud-non-configurée) | Zone Cloud non configurée | Moyenne |
| [7](#7-configurations-non-sauvegardées) | Configurations non sauvegardées | Moyenne |
| [8](#8-pvst-au-lieu-de-rapid-pvst) | PVST+ au lieu de Rapid PVST+ | Basse |
| [9](#9-noms-dhôte-des-pare-feux) | Noms d'hôte des pare-feux | Basse |
| [10](#10-évolution--plages-dadresses-hors-de-lespace-privé) | Évolution : plages d'adresses hors de l'espace privé | Basse |
| [11](#11-évolution--chiffrement-et-gestion-des-mots-de-passe) | Évolution : chiffrement et gestion des mots de passe | Basse |
| [12](#12-documentation-et-bannière) | Documentation et bannière | Basse |

---

## 1. Administration SSH inopérante

**Constat**
- Tous les équipements IOS utilisent la même ACL sur leurs lignes VTY :
  ```
  access-list 2 permit 0.0.0.0 255.255.255.0
  ```
  Avec le masque générique `255.255.255.0`, cette ACL n'autorise que les adresses dont le dernier octet vaut `.0`. Le réseau de management `192.168.1.0/24` n'est donc pas autorisé.
- Les switchs d'accès ne disposent d'aucune interface de management dans le VLAN 99, ni de passerelle par défaut.
- La succursale ne dispose d'aucun VLAN de management.

**Impact.** Aucun équipement n'est administrable à distance. Cela contredit la politique « ACL de Management » décrite dans le dossier technique.

**Correction**

Sur l'ensemble des switchs (accès et multicouches) :
```
configure terminal
no access-list 2
access-list 2 permit 192.168.1.0 0.0.0.255
access-list 2 deny any
end
```

Sur chaque switch d'accès HQ (exemple pour `H&S_SW`) :
```
configure terminal
interface Vlan99
 ip address 192.168.1.11 255.255.255.0
 no shutdown
exit
ip default-gateway 192.168.1.1
end
```

Adressage proposé : H&S `.11`, BUS `.12`, ENG `.13`, A&D `.14`, IT `.15`.

Pour la succursale, il faut créer un VLAN de management dédié (par exemple `192.168.2.0/24`) sur B_MLSW1 et B_MLSW2, avec HSRP. Ce réseau doit ensuite être ajouté à OSPF, à la `VPN-ACL`, à l'exemption NAT (point 3) et à l'ACL 2.

**Vérification.** Depuis un poste du VLAN 99 : `ssh -l cisco 192.168.1.11`.

---

## 2. Chevauchement entre le WLAN HQ et la DMZ

**Constat.** Le VLAN 100 (sans-fil HQ) utilise `10.10.0.0/16`, soit les adresses de `10.10.0.0` à `10.10.255.255`. La DMZ `10.10.10.0/27` est incluse dans cette plage.

**Impact**
- Un client sans fil qui veut joindre un serveur de la DMZ (par exemple le DNS `10.10.10.7`) considère la destination comme locale. Il émet une requête ARP au lieu de passer par sa passerelle, et la communication échoue.
- Le pool DHCP du WLAN peut attribuer des adresses déjà utilisées en DMZ.

**Correction.** Déplacer le WLAN HQ vers `10.11.0.0/16`.

Sur `HQ_MLSW1` (adresse `10.11.0.3` sur `HQ_MLSW2`) :
```
configure terminal
interface Vlan100
 ip address 10.11.0.2 255.255.0.0
 standby 100 ip 10.11.0.1
exit
router ospf 10
 no network 10.10.0.0 0.0.255.255 area 0
 network 10.11.0.0 0.0.255.255 area 0
end
```

Sur `HQ_FWL` :
```
object network INSIDE7-OUTSIDE
 subnet 10.11.0.0 255.255.0.0
object network INSIDE7a-OUTSIDE
 subnet 10.11.0.0 255.255.0.0
```

Dans la `VPN-ACL` des deux ASA, remplacer chaque entrée qui contient `10.10.0.0 255.255.0.0` par la même entrée avec `10.11.0.0 255.255.0.0`.

Il reste trois réglages à faire en mode graphique :
- **HQ_WLC** : adresse de management `10.11.0.15/16`, passerelle `10.11.0.1` ;
- **DHCP_1 et DHCP_2** : pour le pool WLAN, passerelle `10.11.0.1` et plage d'adresses en `10.11.0.x`.

**Vérification.** Depuis un client sans fil HQ : `ping 10.10.10.7`, puis résolution d'un nom via le DNS.

---

## 3. Absence d'exemption NAT pour le trafic VPN

**Constat.** Les deux ASA appliquent un PAT (`nat ... dynamic interface`) à l'ensemble des réseaux internes, y compris au trafic destiné à l'autre site. Aucune règle n'exclut le trafic VPN de la translation.

**Impact.** Un paquet émis de HQ vers Branch est translaté avec l'adresse source `105.100.50.2`. Il ne correspond donc plus à la `VPN-ACL`, qui attend des adresses sources en `172.x`, et risque d'être acheminé en clair hors du tunnel. Le point 5 rend ce chemin possible.

**Correction.** Ajouter une règle d'exemption NAT (*twice NAT*), prioritaire sur l'*object NAT*.

Sur `HQ_FWL` :
```
object-group network HQ-LAN
 network-object 172.10.0.0 255.255.0.0
 network-object 172.20.0.0 255.255.0.0
 network-object 172.30.0.0 255.255.0.0
 network-object 172.40.0.0 255.255.0.0
 network-object 172.50.0.0 255.255.0.0
 network-object 192.168.1.0 255.255.255.0
 network-object 10.11.0.0 255.255.0.0
object-group network BRANCH-LAN
 network-object 172.60.0.0 255.255.0.0
 network-object 172.70.0.0 255.255.0.0
 network-object 172.80.0.0 255.255.0.0
 network-object 172.90.0.0 255.255.0.0
 network-object 10.21.0.0 255.255.0.0
nat (INSIDE1,OUTSIDE) source static HQ-LAN HQ-LAN destination static BRANCH-LAN BRANCH-LAN
nat (INSIDE2,OUTSIDE) source static HQ-LAN HQ-LAN destination static BRANCH-LAN BRANCH-LAN
```

Sur `BRANCH_FWL`, créer les mêmes object-groups, puis :
```
nat (INSIDE1,OUTSIDE) source static BRANCH-LAN BRANCH-LAN destination static HQ-LAN HQ-LAN
nat (INSIDE2,OUTSIDE) source static BRANCH-LAN BRANCH-LAN destination static HQ-LAN HQ-LAN
```

**Vérification.** Après un ping entre un poste HQ et un poste Branch, lancer sur l'ASA :
```
show crypto isakmp sa
show crypto ipsec sa
```
Les compteurs `#pkts encaps` et `#pkts decaps` doivent augmenter.

**Remarque.** Le support NAT de l'ASA est limité dans Packet Tracer. Si la syntaxe *twice NAT* est refusée, il faut la documenter comme une limite du simulateur, car il s'agit de la configuration attendue sur un équipement réel.

---

## 4. Conflit d'adresse IP entre DHCP_1 et DHCP_2

**Constat.** `DHCP_1` et `DHCP_2` sont tous deux configurés en `10.10.10.5`. Les switchs multicouches relaient pourtant les requêtes vers `10.10.10.5` et `10.10.10.6`, conformément au dossier technique.

**Impact.** Il y a un conflit d'adresse dans la DMZ, et la redondance DHCP est inexistante puisque `10.10.10.6` ne répond jamais.

**Correction.** Dans `DHCP_2`, menu *Desktop > IP Configuration* :
- adresse `10.10.10.6`, masque `255.255.255.224` ;
- passerelle `10.10.10.1`, DNS `10.10.10.7`.

**Bonne pratique.** Deux serveurs qui ont des pools identiques peuvent attribuer la même adresse à deux clients différents. Il faut donc répartir chaque pool en deux plages disjointes, par exemple :
- `DHCP_1` : `172.10.0.10` à `172.10.127.255` ;
- `DHCP_2` : `172.10.128.10` à `172.10.255.254`.

**Vérification.** `ping 10.10.10.6` depuis la DMZ. Ensuite, éteindre `DHCP_1` et vérifier qu'un poste obtient encore une adresse (`ipconfig /renew`).

---

## 5. Adjacence OSPF avec les routeurs des FAI

**Constat.** Les ASA déclarent leur réseau OUTSIDE dans OSPF (`network 105.100.50.0` et `network 205.200.100.0`). Ils forment donc une adjacence avec `HQ_ISP` et `BRANCH_ISP`.

**Impact**
- L'ensemble des routes internes (172.x, 192.168.1.0, etc.) est annoncé vers Internet.
- Les deux sites peuvent communiquer sans passer par le VPN.

En production, une entreprise n'échange pas son protocole de routage interne avec son fournisseur d'accès : elle utilise une route par défaut statique (ou BGP).

**Correction** (à faire après le point 3).

Sur `HQ_FWL` :
```
router ospf 10
 no network 105.100.50.0 255.255.255.252 area 0
 default-information originate
```

Sur `BRANCH_FWL` :
```
router ospf 10
 no network 205.200.100.0 255.255.255.252 area 0
 default-information originate
```

Sur `HQ_ISP` et `BRANCH_ISP`. Le lien vers l'ASA reste annoncé aux autres FAI, mais sans adjacence avec le pare-feu :
```
router ospf 10
 passive-interface GigabitEthernet0/0
```

**Alternative.** Si `default-information originate` n'est pas pris en charge par l'ASA de Packet Tracer, configurer une route par défaut statique sur les switchs multicouches :
- `HQ_MLSW1` : `ip route 0.0.0.0 0.0.0.0 10.20.20.34`
- `HQ_MLSW2` : `ip route 0.0.0.0 0.0.0.0 10.20.20.38`
- à Branch : même principe, vers `10.0.0.42` et `10.0.0.46`.

**Vérification.** `show ip route` sur `HQ_ISP` ne doit plus afficher aucun réseau interne. Le ping inter-sites doit toujours fonctionner, via le tunnel.

---

## 6. Zone Cloud non configurée

**Constat**
- L'interface `GigabitEthernet0/0` du routeur `INTERNET`, reliée à `GOOGLE_VSW`, n'a pas d'adresse IP.
- `GOOGLE_SERVER` et `GOOGLE_VM` n'ont pas d'adresse IP.
- Le routeur annonce pourtant `8.0.0.0/8` dans OSPF.

**Impact.** La zone simulant l'Internet public n'est pas fonctionnelle, et aucun test de sortie vers Internet n'est possible.

**Correction**

Sur `INTERNET` :
```
configure terminal
interface GigabitEthernet0/0
 ip address 8.0.0.1 255.0.0.0
 no shutdown
end
```

En mode graphique :
- `GOOGLE_SERVER` : `8.8.8.8 / 255.0.0.0`, passerelle `8.0.0.1` ;
- `GOOGLE_VM` : `8.0.0.10 / 255.0.0.0`, passerelle `8.0.0.1` ;
- serveur `DNS` : enregistrement A `google.com` vers `8.8.8.8`.

**Vérification.** Depuis un poste HQ : `ping 8.8.8.8`, puis accès à `http://google.com` depuis le navigateur.

---

## 7. Configurations non sauvegardées

**Constat.** Sur 14 équipements, la running-config diffère de la startup-config :
- HQ : `HQ_MLSW1`, `HQ_MLSW2`, `H&S_SW`, `BUS_SW`, `ENG_SW`, `A&D_SW` ;
- Branch : `B_MLSW1`, `B_MLSW2`, et les quatre switchs d'accès ;
- WAN : `INTERNET`, `BRANCH_ISP`.

Les switchs d'accès Branch, en particulier, ne contiennent qu'une configuration minimale en startup-config.

**Impact.** Un redémarrage de l'équipement entraîne la perte de sa configuration.

**Correction.** Sur chaque équipement :
```
copy running-config startup-config
```

**Vérification.** `show startup-config` doit refléter la configuration active.

---

## 8. PVST+ au lieu de Rapid PVST+

**Constat.** Le dossier technique annonce Rapid PVST+, mais tous les switchs fonctionnent en `spanning-tree mode pvst`.

**Impact.** Après la perte d'un lien, la convergence prend 30 à 50 secondes, contre 1 à 2 secondes avec Rapid PVST+.

**Correction.** Sur l'ensemble des switchs :
```
configure terminal
spanning-tree mode rapid-pvst
end
```

Recommandation complémentaire : désigner explicitement le root bridge, de façon cohérente avec HSRP.
- `HQ_MLSW1` : `spanning-tree vlan 10,20,30,40,50,99,100 root primary`
- `HQ_MLSW2` : `spanning-tree vlan 10,20,30,40,50,99,100 root secondary`
- Même principe à Branch pour les VLAN 60, 70, 80, 90 et 200.

**Vérification.** `show spanning-tree` doit indiquer `Spanning tree enabled protocol rstp`.

---

## 9. Noms d'hôte des pare-feux

**Constat.** Les deux ASA conservent le nom d'hôte par défaut `ciscoasa`.

**Correction**
- Sur `HQ_FWL` : `hostname HQ_FWL`
- Sur `BRANCH_FWL` : `hostname BRANCH_FWL`

---

## 10. Évolution : plages d'adresses hors de l'espace privé

**Constat.** Seule la plage `172.16.0.0/12` (de `172.16.0.0` à `172.31.255.255`) est réservée à l'usage privé (RFC 1918). Les réseaux `172.10`, `172.40`, `172.50`, `172.60`, `172.70`, `172.80` et `172.90` sont des adresses publiques attribuées à d'autres organisations. Seuls `172.20` et `172.30` sont privés.

**Impact.** Dans un réseau réel, les hôtes internes ne pourraient plus joindre les services publics qui utilisent ces adresses. Il n'y a aucun effet dans Packet Tracer.

**Piste d'évolution.** Refondre le plan d'adressage dans `10.0.0.0/8`, par exemple selon le schéma `10.<VLAN>.0.0/16`, et regrouper la DMZ et les liaisons point à point dans une plage dédiée (par exemple `10.250.0.0/16`).

---

## 11. Évolution : chiffrement et gestion des mots de passe

**Constat**
- Phase 1 du VPN en 3DES avec Diffie-Hellman groupe 2 : deux algorithmes considérés comme obsolètes.
- Clé pré-partagée triviale.
- Mot de passe identique sur tous les équipements.
- Mots de passe de ligne stockés en type 7, un format réversible.

**Impact.** Acceptable en laboratoire, mais non conforme à un environnement de production.

**Piste d'évolution** (selon les algorithmes pris en charge par Packet Tracer) :
```
crypto ikev1 policy 10
 encr aes-256
 hash sha
 group 5
crypto ipsec ikev1 transform-set TSET esp-aes-256 esp-sha-hmac
tunnel-group 205.200.100.2 ipsec-attributes
 ikev1 pre-shared-key <clé longue et aléatoire>
```

Il faut aussi utiliser des mots de passe distincts par équipement et privilégier `secret` (hachage) plutôt que `password`.

---

## 12. Documentation et bannière

**Bannière.** Le texte actuel (`Warning!Authorized acces denided`) contient des erreurs. Proposition :
```
banner motd #Acces reserve au personnel autorise. Toute connexion est journalisee.#
```

**Dossier technique (`docs/PROJET_SCANET.pdf`)**
- Ajouter le VLAN 100 (sans-fil HQ) au tableau d'adressage.
- Aligner la mention de Rapid PVST+ sur la configuration réelle, ou appliquer le point 8.
- Corriger l'adresse de DHCP_2.
- Remplacer le tutoiement de la section « Trou noir » par une formulation neutre.
- Le dossier mentionne l'usage du VLSM, alors que tous les VLAN utilisateurs sont en `/16`. Il faut soit adapter les masques à la taille réelle de chaque département, soit retirer cette mention.
