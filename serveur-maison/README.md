# Projet serveur maison

Point de départ du projet : catalogue d'idées de services auto-hébergés, avec ce
qu'ils remplacent, puis un questionnaire pour cadrer le projet (matériel,
réseau, usages).

---

# Partie 1 : idées de services, et ce qu'ils remplacent

## ☁️ Fichiers et productivité
| Service | Remplace |
|---|---|
| **Nextcloud** / Seafile | Google Drive, Dropbox, OneDrive, iCloud Drive |
| Nextcloud Calendar & Contacts (CalDAV/CardDAV) | Google Agenda, Google Contacts, iCloud |
| **Collabora / OnlyOffice** | Google Docs, Office 365 |
| **Paperless-ngx** (scan + OCR + classement des papiers) | Classeurs papier, Evernote |
| Joplin Server / Trilium / SilverBullet | Notion, Evernote, OneNote |
| Vikunja / Planka | Todoist, Trello |
| Stirling-PDF | iLovePDF, Adobe Acrobat en ligne |
| Syncthing | Synchronisation iCloud ou Dropbox entre appareils |

## 📸 Photos et médias
| Service | Remplace |
|---|---|
| **Immich** | Google Photos, iCloud Photos |
| **Jellyfin** / Plex | Netflix (pour ta propre bibliothèque), Molotov |
| Navidrome | Spotify (pour ta musique) |
| Audiobookshelf | Audible, applis de podcasts |
| Kavita / Calibre-Web | Kindle, Kobo (bibliothèque d'ebooks et de BD) |
| Tube Archivist / Pinchflat | Archivage de chaînes YouTube |
| Suite *arr (Sonarr, Radarr, Lidarr) + Jellyseerr | Le catalogue « je demande, ça arrive » |

## 🔐 Sécurité et vie privée
| Service | Remplace |
|---|---|
| **Vaultwarden** | 1Password, LastPass, Dashlane |
| **AdGuard Home / Pi-hole** | Bloqueurs de pubs sur chaque appareil (le blocage couvre tout le réseau, TV et téléphones compris) |
| **WireGuard / Tailscale** | NordVPN (pour rentrer chez soi), TeamViewer |
| 2FAuth | Google Authenticator synchronisé |
| Authentik / Authelia | Connexion unique (SSO) pour tous les services |
| Frigate + caméras IP | Ring, Arlo, Netatmo (vidéosurveillance locale avec détection IA, sans abonnement) |

## 🏠 Maison et domotique
| Service | Remplace |
|---|---|
| **Home Assistant** | Google Home, Alexa, SmartThings, les applis Tuya, Xiaomi et Philips |
| Zigbee2MQTT + dongle Zigbee | Les ponts propriétaires (Hue Bridge, Ikea…) |
| Suivi de consommation électrique (compteur Linky + Home Assistant) | Appli EDF, Ecojoko |
| Mealie / Tandoor | Marmiton, Jow (recettes, planning des repas, liste de courses) |
| Grocy | Gestion du stock du frigo et des placards |
| Homebox | Inventaire de la maison (garanties, factures, numéros de série) |

## 💰 Finances et vie perso
| Service | Remplace |
|---|---|
| Firefly III / Actual Budget | Bankin', Linxo, YNAB |
| Ghostfolio | Suivi de portefeuille boursier |
| Wallos | Suivi des abonnements |
| Monica | CRM perso (anniversaires, nouvelles des proches) |
| Wger | MyFitnessPal, applis de muscu |

## 🌐 Web et information
| Service | Remplace |
|---|---|
| FreshRSS / Miniflux | Feedly, Google Actualités |
| Wallabag / Linkwarden / Karakeep | Pocket, Raindrop |
| SearXNG | Google Search (méta-moteur sans pistage) |
| Changedetection.io | Alertes de prix ou de changement sur une page web |
| Homepage / Homarr | Page d'accueil du navigateur avec tous les services |
| Site web ou blog perso (Ghost, Hugo) | Wix, WordPress.com, Medium |

## 💬 Communication
| Service | Remplace |
|---|---|
| Matrix (Synapse) + Element | WhatsApp, Discord, Slack |
| Mumble / TeamSpeak | Discord vocal |
| Jitsi Meet | Zoom, Google Meet |
| ntfy / Gotify | Notifications push vers le téléphone depuis des scripts |
| Serveur mail (Mailcow) ⚠️ difficile | Gmail (déconseillé au début : la délivrabilité est compliquée) |

## 🤖 IA locale
| Service | Remplace |
|---|---|
| Ollama + Open WebUI | Chatbots en ligne, pour des modèles locaux et privés (il faut un bon GPU ou beaucoup de RAM) |
| Whisper | Transcription audio en ligne |
| Immich ML / PhotoPrism | Recherche intelligente dans les photos |
| Stable Diffusion / ComfyUI | Midjourney (GPU nécessaire) |

## 🛠️ Dev, labo et monitoring
| Service | Remplace |
|---|---|
| **Gitea / Forgejo** | GitHub (miroir ou dépôts privés) |
| Woodpecker / Drone CI | GitHub Actions |
| Code-server | VS Code dans le navigateur, partout |
| **Uptime Kuma** | UptimeRobot, Pingdom |
| **Grafana + Prometheus / InfluxDB** | Datadog (graphiques de latence, de débit, de température…) |
| Speedtest Tracker | speedtest.net lancé à la main (mesure la connexion toutes les heures et en garde l'historique) |
| SmokePing | Historique de latence et de perte de paquets |
| n8n / Node-RED | Zapier, IFTTT (automatisations) |
| Portainer / Dockge | Interface graphique pour gérer Docker |
| Proxmox | VirtualBox ou VMware (virtualisation pour un vrai homelab) |

## 🎮 Jeux et loisirs
| Service | Remplace |
|---|---|
| Serveur Minecraft, Valheim, Palworld, CS2… | Serveurs loués (Nitrado, Aternos) |
| Pterodactyl / Crafty | Panneau de gestion des serveurs de jeu |
| Sunshine + Moonlight | GeForce Now (cloud gaming depuis son propre PC) |
| RomM | Bibliothèque de jeux rétro |

## 🏓 Lien avec ce dépôt (Ping-analyse)
- **Héberger le site des classements SQY Ping** (`monclub/`) sur le serveur, derrière Caddy, avec un nom de domaine.
- **Lancer `monclub/update.sh` en tâche planifiée (cron)** sur le serveur, en complément ou à la place du workflow GitHub Actions `update-site.yml`.
- **Garder un historique local** des données FFTT (cache, `history/`) avec sauvegarde.
- **Notifications ntfy** à chaque mise à jour : résumé hebdo, montées et descentes, alertes d'erreur de collecte.

## 💡 Idées plus originales
- **Tableau de bord de la maison** sur une tablette murale (météo, agenda, consommation, trajets)
- **Historique de la connexion internet** pour prouver les coupures au FAI
- **Archivage automatique** de ses données Google, Strava, Spotify et Leetify
- **Serveur d'impression et de scan** partagé (CUPS), scan direct vers Paperless
- **Sauvegarde croisée** : héberger la sauvegarde d'un proche, qui héberge la sienne (sauvegarde hors site gratuite)
- **Station météo** perso avec capteurs et graphiques
- **Contrôle parental** par appareil via AdGuard
- **Wake-on-LAN** : allumer le PC de jeu à distance

### 💶 Économies possibles
En remplaçant Google One (2 To), Netflix, Spotify, 1Password, Dropbox et Ring, on
économise facilement **30 à 60 €/mois**. Le serveur est donc souvent rentabilisé
en un an.

---

# Partie 2 : capacités nécessaires pour un cloud perso performant

## Réseau (le vrai goulot d'étranglement)
| Élément | Minimum | Recommandé |
|---|---|---|
| **Débit montant (upload)** de la box | 50 Mb/s | **Fibre, 500 Mb/s à 1 Gb/s symétrique** |
| Réseau local | Ethernet 1 Gb/s | 2,5 Gb/s pour les gros transferts |
| Connexion du serveur | **Câble obligatoire**, jamais le Wi-Fi | |
| Adresse IP | IPv4 publique (attention au CGNAT) ou Tailscale / Cloudflare Tunnel | IP fixe + nom de domaine |

Depuis l'extérieur, on télécharge à la vitesse d'**upload** de la box.

## Matériel
| Usage | Machine | CPU | RAM | Stockage |
|---|---|---|---|---|
| 1 à 2 personnes, fichiers | Raspberry Pi 5 | 4 cœurs ARM | 8 Go | SSD NVMe |
| **Famille de 3 à 6 personnes, photos et docs** ⭐ | Mini-PC Intel N100/N150 | 4 cœurs x86 | **16 Go** | SSD système + 2 disques en RAID 1 |
| Usage intensif (vidéo, IA, nombreux utilisateurs) | Mini-PC Ryzen, vieux PC ou NAS | 6 à 8 cœurs | 32 Go | SSD + plusieurs disques |

- SSD pour le système et les bases de données, HDD en miroir pour les gros volumes.
- Plus de RAM = plus de cache = plus de vitesse.
- Consommation d'un N100 : environ 10 W, soit 2 à 3 €/mois.

## Logiciel
- **Nextcloud** : complet mais lourd ; à régler impérativement (PostgreSQL, Redis, OPcache, cron).
- **Seafile** : plus rapide pour la synchronisation, moins de fonctionnalités.
- **Immich** pour les photos.
- **Caddy** comme reverse proxy (HTTPS automatique).

## Fiabilité
- Sauvegarde **3-2-1** : 3 copies, 2 supports, 1 hors de la maison. Le RAID n'est pas une sauvegarde.
- **Onduleur (UPS)**.
- **Supervision** (Uptime Kuma) et mises à jour automatiques.
- **Sécurité** : HTTPS, double authentification, fail2ban, ou accès uniquement par VPN.

## Configuration conseillée (point de départ)
Un mini-PC N100 avec 16 Go de RAM, un SSD NVMe et 2 HDD en miroir, branché en
Ethernet sur une box fibre. Côté logiciel : Debian + Docker Compose, Nextcloud
(ou Seafile) + Immich, Tailscale pour l'accès à distance et une sauvegarde
chiffrée hors site. Budget : environ **300 à 450 €** disques compris.

---

# Partie 3 : questionnaire pour cadrer le projet

Les réponses et l'architecture proposée sont dans [architecture.md](architecture.md), le plan d'action dans [plan.md](plan.md), les idées d'améliorations dans [idees.md](idees.md).

### 🎯 Objectifs
1. Quelles sont les **3 priorités** dans le catalogue ci-dessus ?
2. Quels **abonnements payants** supprimer ?
3. Motivation principale : économies, vie privée, apprentissage, ou tout ça ?
4. Projet « je veux que ça marche » ou « je veux apprendre et bidouiller » ?

### 👨‍👩‍👧 Utilisateurs
5. Combien de personnes ? Avec quel niveau technique ?
6. Des personnes extérieures au foyer auront-elles accès ?
7. Combien d'appareils : PC, Mac, iPhone, Android, TV, consoles ?

### 💾 Données
8. Volume actuel : photos, vidéos, documents ?
9. Croissance par an (photos d'un téléphone : souvent 20 à 100 Go/an) ?
10. Existe-t-il déjà une sauvegarde ? Où ?
11. Perte de données acceptable : aucune, ou une journée ?

### 🌐 Réseau
12. FAI et box ? Fibre, ADSL, 4G/5G ?
13. Débits montant et descendant (speedtest) ?
14. **IPv4 publique** ou CGNAT ?
15. **Nom de domaine** existant ou souhaité (environ 10 €/an) ?
16. Emplacement de la box : peut-on y brancher le serveur en Ethernet ?
17. Switch, Wi-Fi maillé, prises CPL ?

### 🖥️ Matériel
18. Matériel réutilisable : vieux PC, portable, Raspberry Pi, NAS, disques durs ?
19. **Budget** de départ ? Budget mensuel (électricité, sauvegarde cloud) ?
20. Contraintes physiques : place, **bruit**, chaleur ?
21. Besoin d'IA locale ou de transcodage vidéo 4K (choix du CPU ou du GPU) ?
22. Objets connectés existants : ampoules, prises, caméras, thermostat ? Marques ?

### 🔒 Accès et sécurité
23. Accès extérieur : jamais, via VPN seulement, ou exposé publiquement ?
24. Données sensibles à protéger particulièrement ?
25. En cas de panne pendant les vacances, qui peut intervenir ?

### 🧠 Compétences
26. Niveau en **Linux** : débutant, à l'aise, expert ?
27. Expérience avec **Docker** ?
28. Temps de maintenance acceptable par mois ?
29. Solution clé en main (Unraid, TrueNAS, CasaOS, Umbrel) ou tout à la main (Debian + Docker Compose) ?

### 🏓 Ping-analyse
30. Faut-il héberger le site SQY Ping et sa mise à jour automatique sur le serveur ?
