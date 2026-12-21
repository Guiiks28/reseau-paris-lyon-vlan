# Réseau Paris-Lyon — Segmentation VLAN sous Cisco Packet Tracer

Atelier réalisé dans le cadre de ma formation Administrateur d'Infrastructures Sécurisées (AIS), école O'clock, du 28/09/2026 au 09/10/2026, en autonomie.

## Contexte

Maquette Packet Tracer d'une PME fictive répartie sur deux sites, Paris et Lyon : 65 équipements, 7 switches Cisco 2960-24TT, un cœur par site, lien inter-sites de niveau 2. L'architecture retenue est une segmentation VLAN uniquement, sans routeur ni routage inter-VLAN.

## Modèle VLAN

| VLAN | Nom | Usage |
|---|---|---|
| 10 | OPEN-SPACE | Postes des open-spaces et leurs copieurs |
| 20 | ADMINISTRATION | Accueil, comptabilité, direction, service informatique et leurs copieurs |
| 30 | SERVEURS | Serveurs uniquement |
| 42 | MANAGEMENT | Interfaces de management des switches (10.42.0.1 à 10.42.0.15) |
| 999 | NATIVE-INUTILISE | VLAN natif des trunks et parking des ports inutilisés |

Chaque copieur est placé dans le VLAN de ses utilisateurs afin de conserver l'impression malgré l'absence de routage inter-VLAN. Les trunks 802.1Q sont restreints aux VLAN nécessaires sur chaque liaison, avec le VLAN 999 en natif. Les ports inutilisés sont désactivés et parqués dans le VLAN 999. Sécurisation de base : hostname distinct par switch, mots de passe enable, console et VTY, chiffrement des mots de passe, bannière, descriptions d'interfaces.

Note : sur la capture de topologie, les switches portent encore leurs noms d'origine (Switch1-CRParis, etc.) ; ils ont été renommés SW-CR-Paris, SW-ADM-Paris, etc. lors de la configuration, comme le montrent les captures CLI.

## Topologie

![Topologie Paris-Lyon](captures/01-topologie-paris-lyon.png)

## Vérifications réalisées

VLAN créés sur le cœur Paris :

![show vlan brief](captures/02-vlan-coeur-paris.png)

Trunks du cœur Paris, natif 999 et VLAN autorisés restreints :

![show interfaces trunk](captures/03-trunks-coeur-paris.png)

Tests de connectivité et d'isolation depuis un poste open-space Paris (10.10.4.1) : ping vers un poste open-space Lyon (10.20.2.1) réussi, ping vers le copieur du même VLAN (10.10.123.4) réussi, ping vers l'administration (10.1.1.1, 10.2.1.1) en échec, ping vers le management (10.42.0.1) en échec. L'isolation entre VLAN est donc effective, faute de routage inter-VLAN.

![Tests de connectivité et d'isolation](captures/04-tests-connectivite-isolation.png)

Management des switches dans le VLAN 42 depuis le cœur Paris :

![Ping management](captures/05-management-switches.png)

Extrait de configuration sécurisée du cœur Paris :

![show running-config](captures/06-securisation-switches.png)

## Contenu du dépôt

- `captures/` : captures de la topologie, des vérifications et des tests.
- `configurations/` : configurations des 7 switches, mots de passe masqués.
- `documentation-technique.md` : tableau d'affectation des ports switch par switch, plan de tests et limites.

## Limites assumées

- Masque /8 conservé pour rester fidèle à l'exercice initial : la séparation repose uniquement sur les VLAN de niveau 2.
- Serveurs du VLAN 30 injoignables depuis les postes utilisateurs sans routage inter-VLAN.
- Lien inter-sites de niveau 2 : en production, une interconnexion de sites passerait par un routeur de bordure et un WAN ou VPN.
- Accès VTY en Telnet dans la maquette ; SSH est l'évolution à apporter.
