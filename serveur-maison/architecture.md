# Serveur maison : réponses et architecture proposée

## Réponses au questionnaire (21/12/2026)

| Sujet | Réponse |
|---|---|
| Priorités | Domotique, gestionnaire de mots de passe, médias ; fichiers et photos bienvenus |
| Utilisateurs | 1 personne, + 1 personne présente quelques jours par semaine |
| Connexion | Fibre |
| Matériel | Rien, départ de zéro (seulement la box fibre) |
| Budget | Plus de 700 € |
| Niveau | Docker : professionnel. Linux : grand débutant. Habitué au « vibe coding » |
| Approche | La plus puissante, avec explication de l'option simple |
| Accès | Une appli sur le téléphone qui marche à la maison et à l'extérieur |
| Objets connectés | Robot aspirateur-laveur Xiaomi, ampoules Philips Hue, Apple TV, lave-linge Samsung connecté, compteur Linky. Thermostat non connecté. Ouvert à l'achat d'objets |
| IA locale | Pourquoi pas, à condition que ce soit utile |
| Emplacement | À côté de la box, dans le meuble TV |
| Médias | Apple TV, pas de bibliothèque de fichiers pour l'instant |

## Ce que les réponses impliquent

- **Meuble TV** : machine **compacte et silencieuse**, qui chauffe peu. Pas de disques
  durs mécaniques (bruyants) : stockage **100 % SSD NVMe**.
- **Pas de bibliothèque de films** : pas besoin de plusieurs To tout de suite. Jellyfin
  reste possible plus tard ; l'Apple TV sert de lecteur (applis Infuse ou Swiftfin).
- **Débutant en Linux mais expert Docker** : tout sera décrit en **Docker Compose** dans ce
  dépôt. Linux se limite à quelques commandes, documentées pas à pas.
- **Accès depuis le téléphone partout** : **Tailscale** (VPN) toujours actif sur le téléphone.
  Les mêmes applis marchent à la maison et dehors, sans rien exposer sur internet.

## Les deux options

### Option puissante (recommandée) : Proxmox
Proxmox est un système qui transforme la machine en hôte de **machines virtuelles** :

```
Mini-PC (Proxmox VE)
├── VM « Home Assistant OS »     → domotique, applis HA, sauvegardes intégrées
├── VM « Debian + Docker »       → tous les autres services en Docker Compose
│     ├── Vaultwarden            (mots de passe)
│     ├── Immich                 (photos)
│     ├── Nextcloud ou Seafile   (fichiers)
│     ├── Jellyfin               (médias, plus tard)
│     ├── AdGuard Home           (bloqueur de pubs)
│     ├── Caddy                  (HTTPS)
│     ├── Uptime Kuma + ntfy     (supervision, notifications)
│     └── Site SQY Ping + cron   (mise à jour automatique)
└── VM/conteneur « IA »          → Ollama + Open WebUI (optionnel)
```

- **Avantages** : chaque bloc est isolé (une erreur dans Docker ne casse pas la
  domotique), **instantanés** avant chaque modification (retour arrière en un clic),
  sauvegarde de VM complètes, possibilité d'ajouter des machines de test.
- **Inconvénients** : une couche de plus à comprendre au début.

### Option simple : Debian + Docker Compose (ou CasaOS)
Un seul système, tous les services en Docker Compose, y compris Home Assistant en
conteneur. CasaOS ajoute une interface graphique façon « App Store ».

- **Avantages** : plus simple, moins de RAM consommée.
- **Inconvénients** : Home Assistant en conteneur n'a pas le magasin d'add-ons, pas
  d'instantanés faciles, tout est sur le même système.

**Choix proposé : Proxmox.** Le budget le permet, et ce dépôt contiendra toute la
config, donc la complexité supplémentaire reste guidée.

## Matériel envisagé

> Les prix sont des ordres de grandeur, à vérifier au moment de l'achat (le prix de la
> RAM et des SSD varie beaucoup).

| Profil | Exemple | Pour |
|---|---|---|
| **Équilibré** | Mini-PC Intel Core Ultra / AMD Ryzen 7, 32 à 64 Go de RAM, 2 emplacements NVMe | Tous les services + petits modèles d'IA. Silencieux, environ 15 à 30 W |
| **IA sérieuse** | Mini-PC AMD Ryzen AI Max (mémoire unifiée 64 à 128 Go) | Tout ce qui précède + modèles d'IA de taille moyenne à grande, plus cher |

À compléter avec :
- **2 SSD NVMe de 2 à 4 To en miroir** (une panne de SSD ne perd rien)
- **Dongle Zigbee/Thread** (ex. Home Assistant Connect ZBT-2 ou SMLIGHT SLZB-06) pour les futurs objets
- **Petit onduleur** (protection contre les coupures de courant)
- **Câble Ethernet** vers la box
- **Sauvegarde hors site** chiffrée (stockage cloud de quelques euros par mois ou disque chez un proche)

## Domotique : intégration des objets existants

| Objet | Intégration Home Assistant | Remarque |
|---|---|---|
| Ampoules Philips Hue | Intégration Hue officielle | **100 % locale**, très fiable |
| Apple TV | Intégration Apple TV | Lecture, pause, allumage. Et via **HomeKit Bridge**, tout HA apparaît dans l'appli Maison et Siri |
| Robot Xiaomi | Intégration officielle Xiaomi Home | Passe par le cloud Xiaomi. Démarrer le ménage quand on part, par exemple |
| Lave-linge Samsung | Intégration SmartThings | Cloud. Notification « lessive terminée » sur le téléphone |
| Compteur Linky | Module TIC (ex. LiXee ZLinky en Zigbee) ou API Enedis | Le module donne la consommation en temps réel ; l'API, le lendemain |
| Thermostat | À acheter | Dépend du type de chauffage (électrique, gaz, collectif) |

## IA locale : à quoi bon ?

À être honnête, les IA en ligne restent meilleures pour discuter. L'IA locale sert surtout à :
- **Assistant vocal local** pour Home Assistant (« allume le salon »), sans Alexa ni Google
- **Recherche intelligente dans les photos** (Immich : « plage », « chat », visages)
- **Classement automatique des papiers** scannés (Paperless + IA)
- **Transcription** de vocaux ou de réunions (Whisper)
- **Chatbot privé** sur ses propres documents, sans les envoyer à un tiers
- **Détection de personnes** sur des caméras (Frigate), si on en ajoute

Les quatre premiers usages tournent très bien sur le profil « équilibré ». Le profil
« IA sérieuse » n'est utile que pour faire tourner de gros modèles de discussion.

## Applis sur le téléphone

| Appli | Usage |
|---|---|
| **Tailscale** | Connexion au serveur, à la maison comme dehors (toujours activée) |
| **Home Assistant** | Domotique, notifications, localisation (« je rentre, allume le chauffage ») |
| **Bitwarden** (pointé vers Vaultwarden) | Mots de passe, remplissage automatique |
| **Immich** | Sauvegarde automatique des photos |
| Nextcloud ou Seafile | Fichiers |
| Infuse ou Swiftfin (Apple TV, iPhone) | Médias Jellyfin |

## Questions encore ouvertes
1. Téléphone iPhone ou Android ?
2. Type de chauffage : électrique, gaz individuel, collectif ?
3. Volume actuel de photos (iCloud, Google Photos) ?
4. La deuxième personne doit-elle avoir ses propres comptes (photos, mots de passe) ?
5. Profil matériel : équilibré ou IA sérieuse ?
