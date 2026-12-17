# Plan d’adressage IPv4

| Site | Réseau | Passerelle |
|---|---|---|
| Villeneuve | 192.168.200.0/24 | 192.168.200.254 |
| Villeneuve | 192.168.201.0/24 | 192.168.201.254 |
| Marc-en-Baroeul | 192.168.150.0/24 | 192.168.150.254 |
| Marc-en-Baroeul | 192.168.151.0/24 | 192.168.151.254 |
| Roubaix A | 192.168.40.0/24 | 192.168.40.254 |
| Roubaix A | 192.168.50.0/24 | 192.168.50.254 |
| Roubaix A | 192.168.60.0/24 | 192.168.60.254 |
| Roubaix B | 192.168.70.0/24 | 192.168.70.254 |
| Roubaix B | 192.168.80.0/24 | 192.168.80.254 |
| Roubaix B | 192.168.90.0/24 | 192.168.90.254 |
| Dunkerque | 192.168.10.0/24 | 192.168.10.254 |
| Dunkerque | 192.168.20.0/24 | 192.168.20.254 |
| Dunkerque | 192.168.30.0/24 | 192.168.30.254 |

## WAN et services

| Liaison | Réseau |
|---|---|
| Villeneuve – Marc | 10.59.4.0/30 |
| Marc – Lomme | 10.59.1.0/30 |
| Roubaix – Lomme | 10.59.0.0/30 |
| Lomme – Dunkerque | 10.59.2.0/30 |
| Roubaix – Dunkerque | 10.59.3.0/30 |
| Lomme – FAI | 10.59.59.0/30 |
| MLS-A – MLS-B | 10.59.5.0/30 |
| MLS-B – Roubaix | 192.168.0.0/24 |
| TFTP | 192.168.100.0/24 |
| FAI simulé | 209.161.47.0/24 |

Serveur TFTP : 192.168.100.1 ; serveur FAI : 209.161.47.2.
