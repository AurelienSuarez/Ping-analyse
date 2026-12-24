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

### Recommandation (24/12/2026)

1. **Beelink SER8, Ryzen 7 8845HS, 32 Go, 1 To** : le plus silencieux des trois dans les tests
   (environ 32 dBA mesurés par PC Perspective), idéal dans le meuble TV. Un seul port 2,5 Gb/s,
   suffisant pour un serveur unique branché à la box. À prendre s'il est trouvé autour de 1 000 $ ou moins.
2. **Sinon, GMKtec K8 Plus** : souvent moins cher, 2 ports 2,5 Gb/s et OCuLink, plus évolutif pour un
   futur cluster ; plus bruyant en mode performance (le laisser en mode équilibré).
3. Minisforum UM880 Plus : moins recommandé pour le meuble TV (au-delà de 40 dBA en charge dans un test).

Avant de commander : vérifier sur la fiche du vendeur la présence de **2 emplacements M.2 2280**
et la configuration exacte (32 Go, 1 To).

Sources : [runahomelab.com](https://runahomelab.com/posts/best-mini-pcs-for-proxmox/),
[starryhope.com](https://www.starryhope.com/minipcs/beelink-vs-gmktec/),
[TechRadar](https://www.techradar.com/computing/beelink-ser8-mini-pc-review),
[Notebookcheck](https://www.notebookcheck.net/Beelink-SER8-PC-review-Mac-Mini-inspired-design-with-an-AMD-Ryzen-7-8845HS.857066.0.html).

### Priorités d'achat
| Priorité | Article | Quand |
|---|---|---|
| 1 | Mini-PC Ryzen 7, 32 Go, 1 To | Tout de suite |
| 1 | Câble Ethernet vers la box | Tout de suite |
| 2 | Deuxième SSD NVMe 1 To (miroir) | Si le budget le permet, sinon plus tard |
| 2 | Disque USB externe pour les sauvegardes | Peut être un disque déjà possédé |
| 3 | Petit onduleur | Plus tard |
| 3 | Dongle Zigbee/Thread (ex. SMLIGHT SLZB-06, HA Connect ZBT-2) | Au moment d'ajouter des objets Zigbee |
| 4 | Relais contact sec Zigbee + têtes thermostatiques Zigbee (3) | Phase chauffage |

### Liste de courses détaillée

> Prix indicatifs (ordres de grandeur, décembre 2026) : à vérifier au moment de l'achat,
> la RAM et les SSD ont beaucoup augmenté.

#### Lot 1 : le serveur (financement de 1 000 $)
- [ ] **Mini-PC Ryzen 7 8845HS, 32 Go, SSD 1 To, 2 emplacements M.2** : Minisforum UM880 Plus, GMKtec K8 Plus ou Beelink SER8. Environ 800 à 950 $
- [ ] **Deuxième SSD NVMe 1 To** (PCIe 4.0, M.2 2280, même capacité que le premier) pour le miroir. Environ 80 à 150 $
- [ ] **Câble Ethernet Cat 6, 1 à 2 m** (mini-PC → box). Environ 5 à 10 €
- [ ] **Clé USB de 8 Go ou plus** pour installer Proxmox (à récupérer si tu en as une)

#### Lot 2 : protection des données
- [ ] **Onduleur 600 à 800 VA avec port USB** (ex. APC Back-UPS, Eaton 3S) : arrêt propre du serveur pendant une coupure. Environ 80 à 120 €
- [ ] **Disque dur ou SSD USB externe 1 à 2 To** pour les sauvegardes locales (à récupérer si tu en as un). Environ 60 à 90 €
- [ ] **Stockage hors site** : abonnement de quelques euros par mois (ex. Backblaze B2, Hetzner Storage Box), ou un disque chez un proche

#### Lot 3 : domotique
- [ ] **Dongle Zigbee/Thread USB** : Home Assistant Connect ZBT-2 (ou SMLIGHT SLZB-06 en Ethernet). Environ 40 à 50 €
- [ ] **Module Linky LiXee ZLinky** (consommation en temps réel). Environ 50 €
- [ ] **3 têtes thermostatiques Zigbee** (ex. Sonoff TRVZB), vérifier le type de vanne des radiateurs. Environ 30 à 40 € pièce
- [ ] **Relais contact sec compatible Zigbee** pour l'entrée thermostat de la chaudière (ex. Shelly 1 Gen4 en mode Zigbee), à poser chaudière hors tension ou par le chauffagiste. Environ 20 à 25 €

#### Lot 4 : bonus (plus tard)
- [ ] Capteurs d'ouverture de fenêtre Zigbee (alerte pluie, coupure du chauffage fenêtre ouverte). Environ 15 € pièce
- [ ] Capteurs de température et d'humidité Zigbee (un par pièce). Environ 10 à 15 € pièce
- [ ] Bouton Zigbee près de la porte (« je pars » : tout s'éteint). Environ 15 €

#### Gratuit
Proxmox, Home Assistant, Docker, Tailscale, Vaultwarden, Immich, AdGuard Home, Ollama, Nextcloud.

#### Récapitulatif
| Lot | Total indicatif |
|---|---|
| 1. Serveur | Environ 900 à 1 100 $ |
| 2. Protection des données | Environ 80 à 210 € + quelques €/mois |
| 3. Domotique | Environ 200 à 250 € |
| 4. Bonus | Selon les envies |

Le lot 1 tient à peu près dans le financement de 1 000 $ ; si le mini-PC est cher, le 2e SSD peut
attendre (sauvegarde sur disque USB en attendant). Les lots 2 et 3 restent dans le budget global de 2 000 €.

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
