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

## Réponses complémentaires (21/12/2026)

| Sujet | Réponse |
|---|---|
| Téléphone | iPhone |
| Chauffage | Type inconnu, à vérifier |
| Photos et vidéos | 100 à 500 Go |
| Matériel | Question : un Mac mini peut-il convenir ? IA sérieuse intéressante selon le prix |

## Prix relevés (mi-décembre 2026, à revérifier avant achat)

| Machine | Prix relevé |
|---|---|
| Mac mini M6 16 Go / 256 Go | Environ 863 € en promo (1 049 € chez Apple) |
| Mac mini M6 16 Go / 512 Go | 1 269 € chez Apple |
| Mac mini M5 Pro 24 Go / 512 Go | 1 999 € chez Apple |
| Mini-PC Ryzen AI Max+ 395, 128 Go | Environ 3 300 à 4 000 $ (le prix de la RAM a fortement augmenté) |

Sources : [labonneconfig.fr](https://labonneconfig.fr/ordinateurs/apple/mac-mini),
[stephanelarue.com](https://stephanelarue.com/mac-mini-m6-amazon-fait-tomber-le-prix-a-863-e-186-e-sous-le-tarif-dapple/),
[computingforgeeks.com](https://computingforgeeks.com/mini-pc-prices/),
[storagediskprices.com](https://storagediskprices.com/ryzen-ai-max-395-mini-pc/).

## Mac mini comme serveur maison

**Points forts**
- Très silencieux, consomme peu, compact : idéal dans le meuble TV.
- Excellent pour l'IA locale grâce à la mémoire unifiée (Ollama tourne nativement avec accélération GPU).
- macOS : pas besoin d'apprendre Linux pour l'administration de base.
- Docker Desktop fonctionne bien, et Home Assistant OS peut tourner dans une VM (UTM).

**Points faibles**
- **Pas de Proxmox** sur Apple Silicon : l'option « puissante » devient macOS + Docker Desktop + VM Home Assistant.
- Docker tourne dans une VM Linux : Ollama doit être installé en natif (pas en conteneur) pour profiter du GPU.
- Le passage d'un dongle USB Zigbee à une VM est délicat : prendre un coordinateur **Ethernet** (ex. SMLIGHT SLZB-06).
- Stockage interne cher chez Apple : prévoir un **SSD externe** (boîtier USB4/Thunderbolt) pour les données.
- macOS est moins pensé pour tourner sans écran 24 h/24 : réglages à faire (redémarrage auto après coupure, ouverture de session auto, pas de veille).

**Verdict** : bon choix pour un débutant Linux qui veut de l'IA locale, à condition de prendre
**au moins 24 à 32 Go de mémoire**. 16 Go suffisent pour les services, mais pas pour faire tourner
Home Assistant, Docker et de l'IA en même temps.

## Réponses complémentaires (2)

| Sujet | Réponse |
|---|---|
| Machine | Autour de 1 000 € ; possibilité d'en ajouter une autre plus tard |
| Budget max tout compris | 2 000 € |
| Deuxième personne | Accès à la domotique seulement |
| Chauffage | Radiateurs à eau avec chaudière individuelle |

## Combiner deux machines plus tard ?

Oui, mais pas en « fusionnant » leur puissance en un seul gros ordinateur. Deux machines
peuvent en revanche **se répartir le travail** :

- **Cluster Proxmox** : les machines se gèrent depuis une seule interface, et on déplace une
  VM de l'une à l'autre en quelques clics. Avec 3 machines (ou 2 + un petit arbitre),
  une VM redémarre automatiquement sur l'autre machine si la première tombe en panne.
- **Répartition des services** : par exemple, la première machine garde la domotique et les
  services, la deuxième s'occupe de l'IA. Ollama s'appelle par le réseau, donc Home Assistant
  ou Immich peuvent l'utiliser où qu'il tourne.
- **IA répartie** : des outils comme exo ou llama.cpp (mode RPC) peuvent découper un gros modèle
  sur plusieurs machines, surtout efficace entre Mac reliés en Thunderbolt. Sur Ethernet
  classique, c'est nettement plus lent.

**Stratégie retenue** : une première machine pour les services aujourd'hui, une machine
dédiée à l'IA plus tard si le besoin se confirme.

## Chauffage : radiateurs à eau + chaudière

- **Thermostat connecté** qui pilote la chaudière (ex. Netatmo, Tado, ou thermostat Zigbee),
  à choisir selon la marque et le modèle de la chaudière (vérifier la compatibilité
  **OpenTherm** : réglage plus fin et économies).
- **Têtes thermostatiques Zigbee** sur les radiateurs (ex. Sonoff TRVZB, Aqara) pour régler
  chaque pièce.
- Le tout piloté par Home Assistant : chauffage baissé quand personne n'est là, relancé
  à l'approche du retour (localisation de l'iPhone).

## Réponses complémentaires (3)

| Sujet | Réponse |
|---|---|
| Première machine | Piste : réutiliser un ordinateur existant, ou une alternative au Mac mini |
| Radiateurs | 4, bientôt 3 |
| Chaudière | Saunier Duval / Vaillant (modèle exact à relever) |
| Calendrier | Pas encore décidé |

## Alternatives au Mac mini (ordres de grandeur, prix à vérifier)

| Gamme | Exemples | Pour |
|---|---|---|
| Petit budget | Mini-PC Intel N150, 16 Go (Beelink, GMKtec, Geekom) : environ 200 à 600 $ | Services légers, Home Assistant, Vaultwarden. Pas d'IA |
| **Milieu de gamme** | Mini-PC AMD Ryzen 7 8845HS, 32 Go (Beelink SER8, GMKtec K8 Plus, Minisforum UM880) : environ 500 à 1 300 $ | Proxmox + tous les services + petite IA |
| Occasion pro | Lenovo ThinkCentre Tiny, Dell OptiPlex Micro, HP EliteDesk Mini reconditionnés | Très bon rapport qualité/prix, robustes et silencieux |
| Réutilisation | Ordinateur existant | Gratuit pour démarrer, à évaluer (puissance, bruit, consommation) |

Chez Saunier Duval et Vaillant, les thermostats connectés de la marque (MiGo, sensoHOME / myVAILLANT)
communiquent avec la chaudière via le protocole **eBUS**. Un adaptateur eBUS permet aussi de piloter la
chaudière directement depuis Home Assistant. Le modèle exact de chaudière confirmera la compatibilité.

## Ordinateur existant

| Composant | Valeur |
|---|---|
| Processeur | AMD Ryzen 5 7500F (6 cœurs, 12 threads, sans puce graphique intégrée) |
| RAM | 32 Go |
| Carte graphique | NVIDIA GeForce RTX 5070, 12 Go GDDR7 |
| Stockage | 1 To (932 Go affichés) |

**Évaluation**
- **Puissance** : largement suffisante pour tous les services, au niveau d'un mini-PC haut de gamme.
- **IA locale** : la carte graphique 12 Go est le vrai atout. Elle fait tourner rapidement des modèles
  de 8 à 14 milliards de paramètres, Whisper, la reconnaissance photo d'Immich et la génération d'images.
- **Limites pour un serveur 24 h/24** : consommation au repos d'environ 50 à 80 W avec la carte graphique
  (environ 100 à 150 € d'électricité par an, contre 15 à 30 € pour un mini-PC), tour plus grande
  et plus chaude pour un meuble TV, et le 7500F ne peut pas démarrer sans carte graphique.

**Stratégie proposée : deux machines complémentaires**
1. **Petit mini-PC allumé 24 h/24** (Intel N150 16 Go, ou Ryzen 7 en 32 Go pour Proxmox confortable) :
   Home Assistant, Vaultwarden, AdGuard, Immich, fichiers, site SQY Ping.
2. **L'ordinateur existant comme machine IA à la demande** : allumé à distance par Wake-on-LAN
   quand on en a besoin, il fait tourner Ollama sur la carte graphique, appelé par le réseau
   depuis le mini-PC.

En attendant l'achat, l'ordinateur existant peut servir de **labo d'apprentissage**
(Docker, Home Assistant en test, premiers essais d'IA) sans rien acheter.

## Décision : PC gaming = machine IA à la demande

Le PC (sous Windows, sur le bureau, relié en Ethernet via un équipement TP-Link) reste le PC de jeu.
Il n'est **pas** le serveur 24 h/24, mais il sert de **machine IA à la demande** :

- **Ollama pour Windows** installé en natif (utilise directement la carte graphique), avec écoute
  sur le réseau local (variable `OLLAMA_HOST=0.0.0.0`) et une règle du pare-feu Windows.
- **Wake-on-LAN** activé dans le BIOS et la carte réseau Windows : le serveur ou l'iPhone allume le PC
  à distance. Le lien est un kit CPL TP-Link TL-PA7017P (AV1000, port Gigabit, prise intégrée) :
  le CPL transporte le paquet de réveil comme un câble, à confirmer par un test. Débit réel attendu
  de quelques centaines de Mb/s, largement suffisant pour l'IA (du texte).
- Ajouté à **Tailscale** pour être joignable aussi depuis l'extérieur.
- Pendant une partie, l'IA est déchargée de la carte graphique (pas de conflit avec le jeu).
- Windows n'est pas activé : aucun impact sur Ollama, Tailscale ou le Wake-on-LAN. Vérifier dans
  Paramètres > Système > Activation s'il n'existe pas déjà une licence numérique liée à la carte mère.

**Le serveur 24 h/24 sera donc un mini-PC à acheter**, à côté de la box.

## Budget serveur : 1 000 $

Financement de 1 000 $ disponible pour le serveur.

### Un Ryzen 7 ou 3 à 4 mini-PC Intel N150 ?

| | 1 × Ryzen 7 8845HS, 32 Go | 3 à 4 × Intel N150, 16 Go |
|---|---|---|
| Cœurs / threads | 8 / 16 sur une machine | 4 / 4 par machine |
| Puissance d'un seul service | **Élevée** (un service ne tourne que sur une machine) | Faible |
| RAM disponible pour un service | 32 Go | 16 Go max (la RAM ne s'additionne pas) |
| Analyse photo Immich, transcodage | Rapide | Lent |
| Résistance aux pannes | Non (une seule machine) | Oui, avec un cluster Proxmox (3 machines) |
| Complexité | Simple | Cluster, stockage partagé, réseau : beaucoup plus complexe |
| Consommation | Environ 15 à 25 W | Environ 30 à 50 W au total |

**Conclusion** : un Ryzen 7 est plus performant pour un usage maison. Plusieurs petites machines
ne se combinent pas en une grosse ; elles servent surtout à apprendre le clustering
(Proxmox HA, Kubernetes, Docker Swarm) et à tolérer une panne. Un cluster reste possible plus tard
en ajoutant des machines au Ryzen.

### Répartition indicative (à confirmer avec les prix du moment)

| Poste | Ordre de grandeur |
|---|---|
| Mini-PC Ryzen 7 8845HS, 32 Go, 1 To | 550 à 800 $ |
| Deuxième SSD NVMe pour le miroir | 80 à 150 $ |
| Petit onduleur | 60 à 100 $ |
| Dongle Zigbee/Thread | 30 à 70 $ |

L'adaptateur eBUS et les têtes thermostatiques peuvent venir dans un second temps.

### Et un Mac mini, dans ce budget ?

Dans 1 000 $, on atteint le Mac mini M6 de base (16 Go, 256 Go).

| | Mac mini M6 16 Go / 256 Go | Mini-PC Ryzen 7 32 Go / 1 To |
|---|---|---|
| RAM | 16 Go (non extensible) | 32 Go (extensible) |
| Stockage | 256 Go, SSD externe obligatoire | 1 To + emplacement pour un 2e SSD (miroir) |
| Proxmox, VM isolées, instantanés | Non | Oui |
| Docker | Docker Desktop (dans une VM) | Natif |
| Home Assistant OS | VM UTM, dongle USB délicat | VM Proxmox, simple |
| IA locale | Son point fort, mais déjà couvert par le PC gaming | Faible, déjà couverte par le PC gaming |
| Silence, consommation | **Excellents** (quelques watts au repos) | Bons (15 à 25 W) |
| Accessoires dans le budget | Difficile (SSD externe en plus) | Oui |

**Conclusion** : le principal atout du Mac mini (l'IA locale) est déjà apporté par le PC gaming.
Pour un serveur 24 h/24, le Ryzen 7 offre plus de RAM, plus de stockage, Proxmox et le miroir
de SSD, pour le même prix. Le Mac mini se justifierait seulement s'il servait aussi d'ordinateur
de bureau, ou pour éviter complètement Linux.

## Chaudière et compteur (relevés sur photo)

| Équipement | Modèle |
|---|---|
| Chaudière | Saunier Duval **ThemaClassic V18/24-LC/1** (gaz, mixte chauffage + eau chaude) |
| Compteur | Linky monophasé Sagemcom (60 A) |

### Pilotage de la chaudière : trois options

| Option | Comment | Local ? | Remarques |
|---|---|---|---|
| **A. Contact sec + têtes Zigbee** (recommandée) | Un relais Zigbee branché sur l'entrée thermostat de la chaudière la met en marche ou à l'arrêt ; les têtes thermostatiques Zigbee règlent chaque pièce | Oui | Simple, peu cher, fiable. Home Assistant décide quand chauffer |
| B. Écosystème officiel Saunier Duval | Régulateur MiPro Sense ou MiSet + passerelle MiGo Link, puis intégration myPyllant dans Home Assistant | Non (cloud) | Plus cher ; compatibilité exacte de la ThemaClassic à confirmer avec un installateur |
| C. eBUS direct | Adaptateur eBUS + logiciel ebusd | Oui | Pour bidouiller : les données disponibles sur ce modèle sont mal documentées |

Sources : [forum HACF (ThemaClassic)](https://forum.hacf.fr/t/informations-chaudiere-saunier-duval-a-connecter/73208),
[forum HACF (eBUS + ebusd)](https://forum.hacf.fr/t/gestion-chaudiere-saunier-duval/11065),
[saunierduval.fr](https://www.saunierduval.fr/particulier/nos-produits/connectivite/),
[myPyllant](https://github.com/signalkraft/mypyllant-component).

⚠️ Le branchement sur la chaudière (option A) se fait chaudière hors tension ; en cas de doute,
le faire faire lors de l'entretien annuel.

### Compteur Linky
- Le port **TIC** (téléinformation) est sous le cache du bas du compteur, accessible sans outil.
- Un module **LiXee ZLinky** (Zigbee, alimenté par le compteur) s'y clipse et envoie la consommation
  **en temps réel** à Home Assistant, en local.
- Alternative sans matériel : l'API Enedis (consommation de la veille, via le cloud).

## Intégrations envisagées : Strava, météo, transports, voiture

| Source | Intégration Home Assistant | Ce qu'elle apporte |
|---|---|---|
| **Météo** | Météo-France (officielle) | Prévisions, **pluie dans l'heure**, vigilances |
| **Transports en commun** | Intégration communautaire basée sur l'API PRIM d'Île-de-France Mobilités (si trajets en Île-de-France) | Prochains passages, perturbations sur ses lignes |
| **Trafic routier** | Waze Travel Time (officielle) | Temps de trajet en voiture en temps réel |
| **Strava** | Intégration communautaire (HACS) via l'API Strava, avec une appli API Strava à créer | Dernières activités, distances, totaux de la semaine |
| **Voiture** | Selon la marque (Renault, Tesla, Kia/Hyundai, Peugeot/Citroën… ont des intégrations) | Autonomie, verrouillage, position, charge |
| **Voiture (toutes marques)** | Appli Home Assistant de l'iPhone : connexion CarPlay ou Bluetooth de la voiture | Savoir quand on part ou arrive en voiture |

### Idées d'automatisations
- **Briefing du matin** (notification ou Apple TV) : météo, pluie prévue, prochain train, temps de trajet en voiture.
- **« Pars maintenant »** : notification quand il faut partir pour attraper son train, en tenant compte des perturbations.
- **Pluie en approche** : alerte avant une sortie vélo ou course, ou si une fenêtre est ouverte (avec un capteur).
- **Après une activité Strava** : résumé de la semaine, chauffage relancé, lumière et musique au retour.
- **Arrivée en voiture** : lumières allumées et chauffage relancé dès que la voiture approche.
- **Voiture** : rappel si elle n'est pas verrouillée le soir, ou si l'autonomie est basse avant un long trajet du lendemain.
- **Tableau de bord** sur l'Apple TV ou une tablette : météo, transports, activité sportive de la semaine.

## Enceinte Devialet

Une enceinte **Devialet Phantom I** est déjà présente, **à faire réparer**. Modèle testé avec l'intégration
Home Assistant officielle ; entrée optique pour la TV. Une fois revenue :
- mettre à jour le firmware via l'appli Devialet (2.16.1 minimum pour l'intégration Home Assistant) ;
- l'intégrer dans Home Assistant (phase 2) : musique, annonces vocales, mode cinéma avec l'Apple TV et les Hue.

## Questions encore ouvertes
- ~~Modèle Devialet~~ : **Phantom I** (version 103 dB ou 108 dB à vérifier dans l'appli Devialet).
- Marque et modèle de la voiture ?
- Trajets habituels (lignes de transport, gare, trajet domicile-travail) ?
1. ~~Gamme~~ : **Ryzen 7 32 Go validé** (voir [plan.md](plan.md)).
2. ~~Carte graphique~~ : **RTX 5070 12 Go**.
3. ~~Chaudière~~ : **ThemaClassic V18/24-LC/1**.
