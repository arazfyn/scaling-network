# Configurations des équipements

Running-config de chaque équipement, extraites de `scaling-network.pkt`.

| Site | Équipements |
|---|---|
| HQ | HQ_FWL, HQ_MLSW1, HQ_MLSW2, H_S_SW, BUS_SW, ENG_SW, A_D_SW, IT_SW |
| Branch | BRANCH_FWL, B_MLSW1, B_MLSW2, B_H_S_SW, B_BUS_SW, B_ENG_SW, B_A_D_SW |
| WAN | HQ_ISP, INTERNET, BRANCH_ISP |

Les caractères `&` des noms d'équipements ont été remplacés par `_` dans les noms de fichiers (par exemple `H&S_SW` devient `H_S_SW.txt`).
