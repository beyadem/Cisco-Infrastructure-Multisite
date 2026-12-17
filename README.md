# Infrastructure réseau Cisco multisite | ECF AIS

![Cisco](https://img.shields.io/badge/Cisco-Packet%20Tracer%209.0.1-049FD9) ![Routage](https://img.shields.io/badge/Routage-EIGRP%20%7C%20Statique-2463a6) ![Sécurité](https://img.shields.io/badge/S%C3%A9curit%C3%A9-ACL%20%7C%20SSH-198754)

**Adem Beyyoudh — Portfolio Administrateur d'infrastructures sécurisées (AIS)**

Projet de laboratoire simulant l'interconnexion de cinq sites, avec segmentation des réseaux locaux, routage dynamique et statique, attribution centralisée des adresses et contrôle des accès. Une liaison vers un FAI simulé permet d'étudier la traduction d'adresses PAT.

## Télécharger le laboratoire

[**Télécharger la topologie Cisco Packet Tracer (.pkt)**](Topologie_ECF%20ADEM_BEYYOUDH%20%281%29.pkt) — ouvrir le fichier sur GitHub puis cliquer sur Download raw file.

## Architecture

| 6 routeurs | 13 switches (dont 2 L3) | 29 postes | 2 serveurs |
| :---: | :---: | :---: | :---: |
| WAN et routage | Segmentation et agrégation | Clients DHCP | TFTP et FAI |

```mermaid
flowchart LR
    V[Villeneuve-d'Ascq] --- M[Marc-en-Baroeul]
    M --- L[Lomme — DHCP / PAT / ACL / SSH]
    L --- F[FAI simulé]
    F --- I[Serveur FAI]
    L --- T[Serveur TFTP]
    L --- R[Roubaix]
    L --- D[Dunkerque]
    R --- D
    R --- B[MLS-B — VLAN 70 / 80 / 90]
    B --- A[MLS-A — VLAN 40 / 50 / 60]
    D --- S[3 switches — VLAN 10 / 20 / 30]
```

Schéma logique simplifié, établi à partir des interfaces et des réseaux configurés.

## Compétences techniques

| Domaine | Technologies et réalisation |
|---|---|
| Commutation | VLAN, trunks 802.1Q, VTP, EtherChannel LACP |
| Routage | EIGRP AS 100, routage statique, redistribution, SVI, router-on-a-stick |
| Services | DHCP centralisé et relais DHCP, TFTP |
| Accès WAN | Route par défaut, NAT overload (PAT), FAI simulé |
| Sécurité | ACL étendue de filtrage ICMP, SSH v2 sur Lomme |
| Administration | Cisco IOS, gestion des interfaces, sauvegarde des configurations, diagnostic réseau |

## Validation de la connectivité

![ICMP](https://img.shields.io/badge/Tests%20ICMP-14%2F14%20r%C3%A9ussis-198754)

Les captures du journal PDU fournies par l'auteur attestent de **14 tests ICMP distincts réussis sur 14 observés**, notamment entre VLAN et sites distants (Roubaix, Dunkerque, Villeneuve-d'Ascq et Marc-en-Baroeul).

| Source | Destination | Statut |
|---|---|---|
| PC8 | PC12 | Réussi |
| PC9 | PC15 | Réussi |
| PC9 | PC20 | Réussi |
| PC8 | PC0 | Réussi |
| PC14 | PC4 | Réussi |
| PC20 | PC6 | Réussi |
| PC27 | PC1 | Réussi |

[Consulter les 14 résultats détaillés et le plan de recette](docs/validation.md).

Ce taux concerne uniquement les couples testés, et non l'ensemble des fonctionnalités du laboratoire.

## Organisation du dépôt

- [Topologie Cisco Packet Tracer (.pkt)](Topologie_ECF%20ADEM_BEYYOUDH%20%281%29.pkt) : fichier original du laboratoire.
- Configurations IOS : intégrées au fichier Packet Tracer.
- [`docs/adressage.md`](docs/adressage.md) : plan d'adressage et inventaire.
- [`docs/validation.md`](docs/validation.md) : procédure de recette et résultats ICMP observés.

## Ouvrir le laboratoire

1. Installer Cisco Packet Tracer 9.0.1 (ou version compatible).
2. Télécharger le fichier `.pkt` depuis le lien ci-dessus, puis l’ouvrir dans le simulateur.
3. Attendre la convergence du réseau, puis suivre la procédure de validation.

## Politique de filtrage

L'ACL `DENY-ICMP-ROUBAIX` sur Lomme interdit notamment le trafic ICMP provenant des VLAN 40 à 90 de Roubaix vers le serveur TFTP `192.168.100.1`. Un ping bloqué dans ce cas correspond au comportement attendu, et non à une panne.

## État et limites

Les fonctionnalités décrites ont été identifiées dans les configurations du fichier fourni. Les 14 tests ICMP documentés sont attestés par les captures de l’auteur ; les autres contrôles restent à vérifier. HSRP et Port-Security ne sont pas présents dans les configurations IOS actives inspectées et ne sont donc pas revendiqués comme réalisés.

Les quatre switches d'accès de Villeneuve et Marc-en-Baroeul ont des hostnames actifs différents de leurs hostnames sauvegardés : exécuter `write memory` sur ces équipements avant de sauvegarder une nouvelle version du `.pkt`.

> Laboratoire isolé : le fichier Packet Tracer original contient des paramètres d'authentification de TP. Ne jamais utiliser de secrets réels ou réutilisés dans ce laboratoire public. Les adresses publiques utilisées font partie de la simulation et ne constituent pas des cibles réelles.

---
**Auteur : Adem Beyyoudh** · Projet pédagogique ECF réseau Cisco / AIS.