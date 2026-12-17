# Recette technique

Les résultats ICMP ci-dessous ont été fournis par l’auteur du projet. Les autres contrôles restent des résultats attendus, non attestés par les captures.

| Contrôle | Commande | Attendu |
|---|---|---|
| Interfaces | `show ip interface brief` | Interfaces utilisées up/up |
| VLAN | `show vlan brief` | VLAN présents |
| Trunks | `show interfaces trunk` | Trunks opérationnels |
| VTP | `show vtp status` | Domaines cohérents |
| LACP | `show etherchannel summary` | Agrégats actifs |
| EIGRP | `show ip eigrp neighbors` | Voisinages établis |
| Routage | `show ip route` | Routes distantes présentes |
| DHCP | `show ip dhcp binding` | Baux attribués |
| PAT | `show ip nat translations` | Traductions après trafic |
| FAI | `ping 209.161.47.2` | Réussite depuis un PC |
| TFTP depuis Roubaix | `ping 192.168.100.1` | Refus attendu |
| TFTP depuis Villeneuve | `ping 192.168.100.1` | Réussite attendue |
| SSH | `show ip ssh` | SSH v2 sur Lomme |

Sauvegarder avec `write memory`, puis enregistrer le fichier Packet Tracer.

## Résultats ICMP observés — 17 décembre 2026

Les quatre captures du journal PDU de Cisco Packet Tracer fournies par l’auteur montrent **14 couples source/destination distincts réussis sur 14 observés (100 %)**. Le couple PC9 → PC20 apparaît sur deux captures et n’est compté qu’une fois.

| Source | Destination | Sites | Protocole | Statut observé |
|---|---|---|---|---|
| PC8 | PC12 | Roubaix A → Roubaix A | ICMP | Successful |
| PC9 | PC15 | Roubaix A → Roubaix B | ICMP | Successful |
| PC10 | PC19 | Roubaix A → Roubaix B | ICMP | Successful |
| PC9 | PC20 | Roubaix → Dunkerque | ICMP | Successful |
| PC11 | PC28 | Roubaix → Dunkerque | ICMP | Successful |
| PC8 | PC21 | Roubaix → Dunkerque | ICMP | Successful |
| PC8 | PC0 | Roubaix → Villeneuve-d’Ascq | ICMP | Successful |
| PC9 | PC2 | Roubaix → Villeneuve-d’Ascq | ICMP | Successful |
| PC14 | PC4 | Roubaix → Marc-en-Baroeul | ICMP | Successful |
| PC17 | PC6 | Roubaix → Marc-en-Baroeul | ICMP | Successful |
| PC20 | PC6 | Dunkerque → Marc-en-Baroeul | ICMP | Successful |
| PC21 | PC4 | Dunkerque → Marc-en-Baroeul | ICMP | Successful |
| PC23 | PC3 | Dunkerque → Villeneuve-d’Ascq | ICMP | Successful |
| PC27 | PC1 | Dunkerque → Villeneuve-d’Ascq | ICMP | Successful |

Ces résultats confirment la connectivité entre les postes testés, notamment entre VLAN et sites distants. Ils ne constituent pas une validation exhaustive de tous les postes, de l’ACL TFTP, de NAT/PAT, de DHCP, de SSH ou du basculement WAN. La colonne Time(sec) de Packet Tracer n’est pas interprétée comme une mesure de latence réelle.
