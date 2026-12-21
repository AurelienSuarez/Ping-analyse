# Serveur maison : plan d'action

Décision du 21/12/2026 : **mini-PC AMD Ryzen 7 (8845HS ou équivalent), 32 Go**, sous Proxmox,
à côté de la box. Le PC gaming reste la machine IA à la demande.
Budget : 1 000 $.

## 1. Liste d'achats

### Critères pour le mini-PC
- Processeur **Ryzen 7 8845HS** (ou plus récent équivalent), **32 Go de RAM**
- **2 emplacements SSD M.2** (pour le miroir), à vérifier sur la fiche technique
- Ethernet **2,5 Gb/s** (idéalement 2 ports)
- Bonne réputation de silence

### Modèles candidats
| Modèle | Remarques |
|---|---|
| Minisforum UM880 Plus | Le moins cher relevé en 32 Go / 1 To (899 $ début décembre 2026). Existe nu (sans RAM ni SSD) |
| GMKtec K8 Plus | 2 ports 2,5 Gb/s, port OCuLink |
| Beelink SER8 | Réputé silencieux, mais le plus cher des trois en ce moment |

⚠️ **Prix en hausse** : la RAM et les SSD ont fortement augmenté depuis fin 2025. La médiane d'une
configuration 32 Go / 1 To était d'environ 935 $ début décembre 2026
([computingforgeeks.com](https://computingforgeeks.com/mini-pc-prices/)). Les offres à environ 600 €
trouvées en France datent de 2025
([minimachines.net](https://www.minimachines.net/actu/minisforum-um880-plus-132931),
[plangourou.com](https://plangourou.com/mini-pc-gmktec-k8-plus-amd-ryzen-7-8845hs-32-go-ram-ddr5-ssd-1-to-radeon-780m-oculink-windows-11-pro-a-59996-e-bonplan-860/)).
**Le mini-PC seul risque de prendre presque tout le budget.**

### Priorités d'achat
| Priorité | Article | Quand |
|---|---|---|
| 1 | Mini-PC Ryzen 7, 32 Go, 1 To | Tout de suite |
| 1 | Câble Ethernet vers la box | Tout de suite |
| 2 | Deuxième SSD NVMe 1 To (miroir) | Si le budget le permet, sinon plus tard |
| 2 | Disque USB externe pour les sauvegardes | Peut être un disque déjà possédé |
| 3 | Petit onduleur | Plus tard |
| 3 | Dongle Zigbee/Thread (ex. SMLIGHT SLZB-06, HA Connect ZBT-2) | Au moment d'ajouter des objets Zigbee |
| 4 | Adaptateur eBUS + têtes thermostatiques Zigbee (3) | Phase chauffage |

## 2. Étapes d'installation

| Phase | Contenu | Résultat |
|---|---|---|
| **0. Préparation** (avant achat) | Structure du dépôt, fichiers Docker Compose, compte Tailscale | Tout est prêt le jour J |
| **1. Socle** | Installation de Proxmox, réseau, IP fixe, sauvegardes, Tailscale | Serveur joignable depuis l'iPhone |
| **2. Domotique** | VM Home Assistant OS : Hue, Apple TV, robot Xiaomi, lave-linge Samsung, HomeKit Bridge | Tout pilotable depuis l'iPhone et Siri |
| **3. Services essentiels** | VM Debian + Docker : Vaultwarden, AdGuard Home, Caddy, Uptime Kuma, ntfy | Mots de passe et bloqueur de pubs |
| **4. Photos et fichiers** | Immich, Nextcloud ou Seafile | Sauvegarde automatique de l'iPhone |
| **5. IA** | Ollama sur le PC gaming, Wake-on-LAN, liaison avec Home Assistant et Immich | Assistant vocal et chatbot privés |
| **6. Chauffage** | eBUS + têtes thermostatiques + automatisations | Chauffage intelligent |
| **7. Bonus** | Site SQY Ping hébergé, Jellyfin, Paperless… | Selon les envies |

## 3. À vérifier avant l'achat
- Les conditions du financement (matériel éligible, justificatifs, propriété du matériel).
- Le prix réel du moment chez Amazon, Minisforum, GMKtec et Beelink.
- La présence de 2 emplacements M.2 sur le modèle choisi.
