# Maquette Paris/Lyon corrigée — documentation technique

Copie de travail : `projetdp-corrige.pkt`, réalisée à partir de `projetdp.pkt` sans modifier l'original (empreinte SHA-256 de l'original inchangée : `20cfe586cb0fccfbb9b1a658626d482b3fa1fab5c918cf5982f35111f08d262d`).
Topologie physique, équipements et câblage conservés à l'identique : 65 équipements, 62 liaisons, aucun routeur ajouté.

> État des tests : les configurations ont été intégrées dans la copie et vérifiées par ré-extraction du fichier. **Aucun test de connectivité n'a été exécuté dans Packet Tracer par l'assistant**, qui ne dispose pas du logiciel. Les pings du plan de tests restent à exécuter par Guillaume dans Packet Tracer avant de les présenter comme réalisés dans le DP.

## Modèle retenu (conforme au DP)

- VLAN 10 OPEN-SPACE : postes et copieurs des open-spaces Paris et Lyon.
- VLAN 20 ADMINISTRATION : Accueil, Compta, Direction, Service Informatique et leurs copieurs.
- VLAN 30 SERVEURS : uniquement les 3 serveurs.
- VLAN 42 MANAGEMENT : interfaces d'administration des 7 switches.
- VLAN 999 : VLAN natif des trunks et parking des ports inutilisés, aucun équipement utilisateur.

Chaque copieur est dans le VLAN de ses utilisateurs : l'impression reste possible sans routage inter-VLAN. En revanche, les serveurs du VLAN 30 ne sont joignables par aucun poste utilisateur : c'est la limite assumée de cette maquette sans routage, à écrire dans le DP.

## Limite du plan d'adressage

Le masque /8 (255.0.0.0) du TP initial est conservé, ainsi que les adresses IP, sauf corrections d'anomalies ci-dessous. Avec un /8, tous les postes 10.x.x.x se considèrent dans le même réseau IP : la séparation repose uniquement sur les VLAN de niveau 2. Un ping inter-VLAN échoue parce que la requête ARP ne traverse pas les VLAN, pas grâce à un filtrage. Dans une mise en œuvre réelle, on utiliserait un sous-réseau par VLAN, des passerelles et un routage inter-VLAN filtré.

## Corrections d'adressage effectuées

- Serveur Compta : adresse APIPA 169.254.136.208 remplacée par 10.1.2.254 /8, conforme à son nom.
- Postes Lyon salle 3 : adresses 10.20.11.1, .2 et .3 /8 configurées (ils n'avaient que le nom).
- Doublon 10.10.5.5 : le PC non câblé est renuméroté 10.10.5.13, nom et IP. Il reste non raccordé, en réserve.
- Lyon Accueil : IP alignées sur les noms, 10.2.1.1 et 10.2.1.2.
- Aucun doublon d'adresse IP ne subsiste après correction (vérifié par extraction).

## Tableau des affectations de ports

### SW-ADM-Paris (SWITCH-1- ADM) — management 10.42.0.11
| Port | Mode | VLAN | Équipement |
|---|---|---|---|
| Fa0/1-2 | access | 20 | Accueil 10.1.1.1, 10.1.1.2 |
| Fa0/3 | access | 20 | Copieur Accueil 10.1.123.1 |
| Fa0/4-6 | access | 20 | Compta 10.1.2.1 à .3 |
| Fa0/7 | access | 20 | Copieur Compta 10.1.123.2 |
| Fa0/8-9 | access | 20 | Direction 10.1.3.1, 10.1.3.2 |
| Fa0/10 | access | 20 | Copieur Direction 10.1.123.3 |
| Fa0/11 | trunk | 20,30,42 natif 999 | vers SW-CR-Paris Fa0/1 |
| Fa0/12-13 | access | 30 | Serveurs 10.1.1.254, 10.1.2.254 |
| Fa0/14-16 | access | 20 | Service Informatique 10.1.42.3, .1, .2 |
| Fa0/17-24, Gi0/1-2 | access 999, shutdown | — | inutilisés |

### SW-OPS1-Paris (Switch3-OPSPACE) — management 10.42.0.13
| Port | Mode | VLAN | Équipement |
|---|---|---|---|
| Fa0/1-4, Fa0/7-10 | access | 10 | Open-space salle 4, 8 PC 10.10.4.x |
| Fa0/5 | access | 10 | Copieur 10.10.123.4 |
| Fa0/6 | trunk | 10,42 natif 999 | vers SW-CR-Paris Fa0/2 |
| autres ports | access 999, shutdown | — | inutilisés |

### SW-OPS2-Paris (Switch2-OPSPACE) — management 10.42.0.12
| Port | Mode | VLAN | Équipement |
|---|---|---|---|
| Fa0/1-10, Fa0/12-13 | access | 10 | Open-space salle 5, 12 PC 10.10.5.x |
| Fa0/11 | trunk | 10,42 natif 999 | vers SW-CR-Paris Fa0/3 |
| autres ports | access 999, shutdown | — | inutilisés |

### SW-CR-Paris (Switch1-CRParis) — management 10.42.0.1
| Port | Mode | VLAN autorisés | Destination |
|---|---|---|---|
| Fa0/1 | trunk natif 999 | 20,30,42 | SW-ADM-Paris Fa0/11 |
| Fa0/2 | trunk natif 999 | 10,42 | SW-OPS1-Paris Fa0/6 |
| Fa0/3 | trunk natif 999 | 10,42 | SW-OPS2-Paris Fa0/11 |
| Fa0/4 | trunk natif 999 | 10,20,30,42 | SW-CR-Lyon Fa0/1, inter-sites |
| autres ports | access 999, shutdown | — | inutilisés |

### SW-CR-Lyon (Switch1-CRLyon) — management 10.42.0.2
| Port | Mode | VLAN | Équipement / destination |
|---|---|---|---|
| Fa0/1 | trunk natif 999 | 10,20,30,42 | SW-CR-Paris Fa0/4, inter-sites |
| Fa0/2 | trunk natif 999 | 10,20,42 | SW-OPS-ACC-Lyon Fa0/11 |
| Fa0/3 | access | 30 | Serveur Lyon 10.2.1.254 |
| Fa0/4 | trunk natif 999 | 10,42 | SW-OPS2-Lyon Fa0/4 |
| autres ports | access 999, shutdown | — | inutilisés |

### SW-OPS-ACC-Lyon (Switch5-OPSPACE-ACC) — management 10.42.0.15
| Port | Mode | VLAN | Équipement |
|---|---|---|---|
| Fa0/1-2 | access | 20 | Accueil Lyon 10.2.1.2, 10.2.1.1 |
| Fa0/3 | access | 20 | Copieur Accueil 10.2.123.1 |
| Fa0/4 | access | 10 | Copieur open-space 10.20.123.2 |
| Fa0/5-10, Fa0/12-17 | access | 10 | Open-space salle 2, 12 PC 10.20.2.x |
| Fa0/11 | trunk | 10,20,42 natif 999 | vers SW-CR-Lyon Fa0/2 |
| autres ports | access 999, shutdown | — | inutilisés |

### SW-OPS2-Lyon (Switch4-OPSPACE) — management 10.42.0.14
| Port | Mode | VLAN | Équipement |
|---|---|---|---|
| Fa0/1-3 | access | 10 | Open-space salle 3, 10.20.11.2, .3, .1 |
| Fa0/4 | trunk | 10,42 natif 999 | vers SW-CR-Lyon Fa0/4 |
| autres ports | access 999, shutdown | — | inutilisés |

## Sécurisation minimale appliquée

Hostname distinct par switch, `enable secret`, mots de passe console et VTY, `service password-encryption`, bannière d'accès, `no ip domain-lookup`, descriptions d'interfaces, `spanning-tree portfast` sur les ports d'accès, ports inutilisés en shutdown dans le VLAN 999, interface Vlan1 désactivée.

Mots de passe de la maquette, à changer si elle est réutilisée ailleurs : enable `<mot-de-passe>`, console `<mot-de-passe>`, VTY `<mot-de-passe>`. L'accès VTY est en Telnet car la génération de clés SSH ne peut pas être intégrée hors ligne de façon fiable ; dans le DP, présenter SSH comme l'évolution à faire, ou générer les clés dans Packet Tracer (`crypto key generate rsa`) puis passer en `transport input ssh` avant capture.

## Plan de tests à exécuter dans Packet Tracer

Vérifications de configuration, sur chaque switch ou au minimum un cœur et un accès :
- `show vlan brief` : VLAN 10, 20, 30, 42, 999 selon le switch, ports affectés.
- `show interfaces trunk` : trunks, VLAN natif 999, VLAN autorisés restreints.
- `show interfaces status` : ports inutilisés en disabled.
- `show running-config` : hostname, sécurisation.

Connectivité attendue :
1. Intra-VLAN même switch : 10.10.4.1 ping 10.10.4.2 — doit réussir.
2. Impression open-space : 10.10.4.1 ping 10.10.123.4 — doit réussir.
3. Impression administration : 10.1.2.1 ping 10.1.123.2 — doit réussir.
4. Intra-VLAN inter-sites : 10.10.4.1 ping 10.20.2.1 — doit réussir, le VLAN 10 traverse le trunk inter-sites.
5. Administration inter-sites : 10.1.1.1 ping 10.2.1.1 — doit réussir.
6. Management : depuis SW-CR-Paris, ping 10.42.0.2, 10.42.0.11, 10.42.0.15 — doit réussir.
7. Postes corrigés : 10.20.11.1 ping 10.20.11.2 — doit réussir.

Isolation attendue :
8. Open-space vers administration : 10.10.4.1 ping 10.1.1.1 — doit échouer.
9. Administration vers serveur : 10.1.1.1 ping 10.1.1.254 — doit échouer, limite assumée sans routage.
10. Open-space vers management : 10.10.4.1 ping 10.42.0.1 — doit échouer.
11. Serveur vers serveur même VLAN 30 : 10.1.1.254 ping 10.2.1.254 — doit réussir, preuve que le VLAN 30 traverse les trunks.

Noter pour chaque test : source, destination, résultat obtenu, capture. Ne recopier dans le DP que les résultats réellement observés.

## Captures à intégrer au DP

1. Schéma annoté Paris/Lyon — rubrique 1, déjà en figure 1.
2. `show vlan brief` sur SW-ADM-Paris et SW-CR-Paris — rubrique 1.
3. `show interfaces trunk` sur SW-CR-Paris — rubrique 1.
4. Ping intra-VLAN réussi et ping copieur réussi — rubrique 1.
5. Ping inter-VLAN échoué — rubrique 1, avec la phrase de prudence déjà rédigée.
6. Ping management entre cœurs — rubrique 1.
7. Extrait `show running-config` sécurisation et ports désactivés — rubrique 1 ou 5.
8. Tableau VLAN/ports ci-dessus — rubrique 2 ou 5.

## Recommandations pour compléter le texte existant, sans changer sa structure

- Remplacer les plages de ports et ports de trunk du texte par le tableau ci-dessus : les trunks sont sur des ports FastEthernet, pas GigabitEthernet.
- Corriger l'inventaire : Direction Paris en PC fixes, Lyon salle 3 à 3 postes, serveurs Paris raccordés au switch administratif, nom Switch1-CRLyon.
- Écrire le choix copieurs : chaque copieur dans le VLAN de ses utilisateurs, VLAN 30 réservé aux serveurs, accès aux serveurs impossible sans routage inter-VLAN, limite assumée du TP.
- Remplacer le VLAN natif 42 du texte par le VLAN 999 dédié, et expliquer pourquoi en une phrase.
- Ajouter deux ou trois phrases sur l'audit et la correction des anomalies d'adressage, et sur la sécurisation minimale.
- Conserver ta remarque /8 en informations complémentaires, elle est juste ; y ajouter que la séparation repose sur les VLAN de niveau 2.
- Ne présenter les tests comme effectués qu'après exécution réelle dans la copie corrigée.
