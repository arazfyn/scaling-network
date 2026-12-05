# 🐞 Problèmes identifiés et corrections

Ces problèmes sont ressortis d'une relecture des configurations de `scaling-network.pkt` : les running-configs sont dans [`configs/`](configs/). Pour chacun, tu trouveras le constat, l'impact et les commandes de correction.

> **Ordre conseillé :** applique les corrections dans l'ordre des numéros. En particulier, le point 3 (exemption NAT) doit être fait **avant** le point 5 (OSPF vers les FAI). Sinon, la liaison HQ ↔ Branch sera coupée tant que le tunnel ne fonctionne pas.
>
> **Après chaque correction :** `copy running-config startup-config` (IOS) ou `write memory` (ASA).

---

## 1 – Administration SSH inopérante

**Constat**

- Tous les équipements IOS ont cette ACL sur leurs lignes VTY :
  ```
  access-list 2 permit 0.0.0.0 255.255.255.0
  ```
  Le masque générique `255.255.255.0` n'autorise que les adresses dont le dernier octet vaut `.0`, et non le réseau de management `192.168.1.0/24`.
- Les switchs d'accès n'ont **aucune adresse IP dans le VLAN 99** et aucune passerelle par défaut. Ils ne sont donc joignables qu'en console.
- La succursale n'a **pas de VLAN de management**.

**Impact** : aucune administration à distance n'est possible, ce qui contredit la partie « ACL de Management » du dossier.

**Correction** : sur tous les switchs (accès et multicouches) :

```
configure terminal
no access-list 2
access-list 2 permit 192.168.1.0 0.0.0.255
access-list 2 deny any
end
```

Ensuite, sur chaque switch d'accès HQ, ajoute une adresse de management (exemple pour `H&S_SW`) :

```
configure terminal
interface Vlan99
 ip address 192.168.1.11 255.255.255.0
 no shutdown
exit
ip default-gateway 192.168.1.1
end
```

Adresses proposées : H&S `.11`, BUS `.12`, ENG `.13`, A&D `.14`, IT `.15`.

**Test** : depuis un PC du VLAN 99, `ssh -l cisco 192.168.1.11`.

> 💡 **Branch** : crée un VLAN de management dédié (par exemple 192.168.2.0/24) sur B_MLSW1 et B_MLSW2, avec HSRP comme pour les autres VLAN. Ajoute-le à OSPF, à la `VPN-ACL` et à l'exemption NAT (point 3), puis autorise-le dans l'ACL 2.

---

## 2 – Le WLAN HQ chevauche la DMZ

**Constat** : le VLAN 100 (WLAN HQ) utilise `10.10.0.0/16`, ce qui couvre `10.10.0.0` à `10.10.255.255`. La DMZ `10.10.10.0/27` se trouve **à l'intérieur** de cette plage.

**Impact** :
- un client Wi-Fi qui veut joindre le DNS `10.10.10.7` croit que le serveur est dans son propre réseau. Il envoie une requête ARP au lieu de passer par sa passerelle, et n'obtient jamais de réponse ;
- le pool DHCP du WLAN peut distribuer des adresses `10.10.10.x` déjà utilisées en DMZ.

**Correction** : déplacer le WLAN HQ vers `10.11.0.0/16`.

`HQ_MLSW1` (sur `HQ_MLSW2`, mettre `10.11.0.3`) :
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

`HQ_FWL` :
```
object network INSIDE7-OUTSIDE
 subnet 10.11.0.0 255.255.0.0
object network INSIDE7a-OUTSIDE
 subnet 10.11.0.0 255.255.0.0
```

Dans la `VPN-ACL` des **deux** ASA, remplace chaque ligne qui contient `10.10.0.0 255.255.0.0` par la même ligne avec `10.11.0.0 255.255.0.0`.

Il reste trois réglages à faire en mode graphique :
- **WLC** : IP de management `10.11.0.15/16`, passerelle `10.11.0.1` ;
- **DHCP_1 et DHCP_2** : passerelle du pool WLAN `10.11.0.1` et adresse de début `10.11.0.x`.

---

## 3 – Pas d'exemption NAT pour le trafic VPN

**Constat** : les deux ASA appliquent un PAT (`nat ... dynamic interface`) à **tous** les réseaux internes, y compris au trafic destiné à l'autre site. Aucune règle n'exclut le trafic VPN de la NAT.

**Impact** : un paquet HQ → Branch sort avec l'adresse source `105.100.50.2`. Il ne correspond donc plus à la `VPN-ACL`, qui attend une source en `172.x`, et risque de partir **en clair hors du tunnel**. Le point 5 le rend même routable par les FAI.

**Correction** : ajouter une exemption NAT (twice NAT, prioritaire sur l'object NAT).

`HQ_FWL` :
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

`BRANCH_FWL` : mêmes object-groups, puis :
```
nat (INSIDE1,OUTSIDE) source static BRANCH-LAN BRANCH-LAN destination static HQ-LAN HQ-LAN
nat (INSIDE2,OUTSIDE) source static BRANCH-LAN BRANCH-LAN destination static HQ-LAN HQ-LAN
```

**Test** : fais un ping d'un PC HQ vers un PC Branch, puis tape sur l'ASA :
```
show crypto isakmp sa
show crypto ipsec sa
```
Les compteurs `#pkts encaps` et `#pkts decaps` doivent augmenter.

> ⚠️ Le support NAT de l'ASA dans Packet Tracer est limité. Si la commande `nat ... source static ... destination static` est refusée, note-le comme une limite du simulateur, car c'est la configuration correcte sur un vrai ASA.

---

## 4 – Conflit d'adresse IP entre DHCP_1 et DHCP_2

**Constat** : `DHCP_1` et `DHCP_2` sont tous les deux configurés en `10.10.10.5`. Les switchs multicouches relaient pourtant vers `10.10.10.5` **et** `10.10.10.6`, comme l'indique le dossier.

**Impact** : il y a un conflit d'adresse dans la DMZ et la redondance DHCP n'existe pas, puisque `10.10.10.6` ne répond jamais.

**Correction** : dans `DHCP_2`, onglet *Desktop > IP Configuration* :
- IP `10.10.10.6`, masque `255.255.255.224`, passerelle `10.10.10.1`, DNS `10.10.10.7`.

> 💡 **Bonne pratique** : si les deux serveurs ont exactement les mêmes pools, ils peuvent attribuer la même adresse à deux clients différents. Sépare chaque pool en deux plages distinctes, par exemple :
> - `DHCP_1` distribue `172.10.0.10` à `172.10.127.255` ;
> - `DHCP_2` distribue `172.10.128.10` à `172.10.255.254`.

---

## 5 – OSPF établi avec les routeurs des FAI

**Constat** : les ASA annoncent leur réseau OUTSIDE dans OSPF (`network 105.100.50.0` et `network 205.200.100.0`). Ils forment donc une adjacence OSPF avec `HQ_ISP` et `BRANCH_ISP`.

**Impact** :
- toutes les routes internes (172.x, 192.168.1.0, etc.) sont annoncées sur « Internet » ;
- HQ et Branch peuvent se joindre **sans passer par le VPN**.

Dans la réalité, une entreprise n'échange jamais son IGP avec son FAI : elle utilise une route par défaut statique (ou BGP).

**Correction** (à faire **après** le point 3) :

`HQ_FWL` :
```
router ospf 10
 no network 105.100.50.0 255.255.255.252 area 0
 default-information originate
```

`BRANCH_FWL` :
```
router ospf 10
 no network 205.200.100.0 255.255.255.252 area 0
 default-information originate
```

`HQ_ISP` et `BRANCH_ISP`. Ils continuent d'annoncer le lien vers l'ASA aux autres FAI, mais ne forment plus d'adjacence avec lui :
```
router ospf 10
 passive-interface GigabitEthernet0/0
```

> Si `default-information originate` n'est pas accepté par l'ASA de Packet Tracer, mets plutôt une route par défaut statique sur les switchs multicouches :
> - `HQ_MLSW1` : `ip route 0.0.0.0 0.0.0.0 10.20.20.34`
> - `HQ_MLSW2` : `ip route 0.0.0.0 0.0.0.0 10.20.20.38`
> - même principe à Branch, vers `10.0.0.42` et `10.0.0.46`.

**Test** : `show ip route` sur `HQ_ISP` ne doit plus afficher aucun réseau 172.x.

---

## 6 – Zone Cloud (GOOGLE) non configurée

**Constat** :
- l'interface `GigabitEthernet0/0` du routeur `INTERNET`, reliée à `GOOGLE_VSW`, n'a pas d'adresse IP ;
- `GOOGLE_SERVER` et `GOOGLE_VM` n'ont pas d'IP ;
- `INTERNET` annonce pourtant `8.0.0.0/8` dans OSPF.

**Impact** : la zone « Internet public » ne sert à rien et aucun test de sortie vers Internet n'est possible.

**Correction** :

`INTERNET` :
```
configure terminal
interface GigabitEthernet0/0
 ip address 8.0.0.1 255.0.0.0
 no shutdown
end
```

Puis, en mode graphique :
- `GOOGLE_SERVER` : `8.8.8.8 / 255.0.0.0`, passerelle `8.0.0.1` ;
- `GOOGLE_VM` : `8.0.0.10 / 255.0.0.0`, passerelle `8.0.0.1` ;
- **DNS** (DMZ) : ajouter un enregistrement A `google.com → 8.8.8.8`.

**Test** : depuis un PC HQ, `ping 8.8.8.8`, puis ouvrir `http://google.com` dans le navigateur.

---

## 7 – Configurations non sauvegardées

**Constat** : sur 14 équipements, la running-config est différente de la startup-config :
- HQ : `HQ_MLSW1`, `HQ_MLSW2`, `H&S_SW`, `BUS_SW`, `ENG_SW`, `A&D_SW` ;
- Branch : `B_MLSW1`, `B_MLSW2`, et les 4 switchs d'accès Branch ;
- WAN : `INTERNET`, `BRANCH_ISP`.

Les switchs d'accès Branch n'ont même que la configuration de base dans leur startup-config.

**Impact** : un `reload` ou une coupure de courant de l'équipement efface la configuration.

**Correction** : sur chaque équipement :
```
copy running-config startup-config
```

---

## 8 – PVST+ au lieu de Rapid PVST+

**Constat** : le dossier annonce Rapid PVST+, mais tous les switchs sont en `spanning-tree mode pvst`.

**Impact** : après une panne de lien, le réseau met 30 à 50 secondes à converger au lieu d'1 à 2 secondes.

**Correction** : sur tous les switchs (accès et multicouches) :
```
configure terminal
spanning-tree mode rapid-pvst
end
```

**Test** : `show spanning-tree` doit afficher `Spanning tree enabled protocol rstp`.

> 💡 **Bonus** : rends les switchs multicouches root bridge de façon explicite, alignés sur HSRP.
> - `HQ_MLSW1` : `spanning-tree vlan 10,20,30,40,50,99,100 root primary`
> - `HQ_MLSW2` : même commande avec `root secondary`

---

## 9 – Pare-feux nommés `ciscoasa`

**Correction** :
- `HQ_FWL` : `hostname HQ_FWL`
- `BRANCH_FWL` : `hostname BRANCH_FWL`

---

## 10 – 💡 Évolution : plages d'adresses hors du privé

**Constat** : seule la plage `172.16.0.0` à `172.31.255.255` est privée (RFC 1918). Les réseaux `172.10`, `172.40`, `172.50`, `172.60`, `172.70`, `172.80` et `172.90` sont des **adresses publiques** qui appartiennent à d'autres organisations. Seuls `172.20` et `172.30` sont privés.

**Impact** : dans un vrai réseau, les utilisateurs ne pourraient plus joindre les vrais serveurs Internet qui utilisent ces adresses. Dans Packet Tracer, ça n'a pas d'effet.

**Piste** : refaire le plan dans `10.0.0.0/8`, par exemple `10.<VLAN>.0.0/16` (VLAN 10 → `10.10.0.0/16`, VLAN 20 → `10.20.0.0/16`, …), puis déplacer la DMZ et les liaisons point à point dans une plage dédiée (par exemple `10.250.x.x`). C'est un gros chantier : il est documenté ici comme évolution.

---

## 11 – 💡 Évolution : chiffrement et mots de passe

**Constat** :
- VPN en 3DES avec Diffie-Hellman groupe 2, deux algorithmes considérés comme obsolètes ;
- clé pré-partagée `cisco` ;
- même mot de passe sur tous les équipements, et mots de passe de ligne en type 7, réversible en un clic.

**Impact** : acceptable dans un labo, à ne jamais reproduire en production.

**Piste** (selon ce que Packet Tracer accepte) :
```
crypto ikev1 policy 10
 encr aes-256
 hash sha
 group 5
crypto ipsec ikev1 transform-set TSET esp-aes-256 esp-sha-hmac
tunnel-group 205.200.100.2 ipsec-attributes
 ikev1 pre-shared-key <clé longue et aléatoire>
```

---

## 12 – Documentation et bannière

- La bannière `Warning!Authorized acces denided` contient des fautes. Proposition :
  ```
  banner motd #Acces reserve au personnel autorise. Toute connexion est journalisee.#
  ```
- **Dossier PDF** :
  - ajouter le VLAN 100 (WLAN HQ) au tableau d'adressage ;
  - corriger « Rapid PVST+ » (ou appliquer le point 8) ;
  - corriger l'adresse de DHCP_2 ;
  - remplacer le tutoiement de la partie « Trou noir » (« tes MLSW », « ton serveur DHCP ») par une formulation neutre ;
- Le dossier parle de **VLSM**, mais tous les VLAN utilisateurs sont en `/16`. Soit tu adaptes les masques à la taille réelle de chaque département, soit tu retires cette mention.
