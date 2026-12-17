# Recette technique

Résultats attendus, non exécutés par le rédacteur.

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
