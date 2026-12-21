# Serveur maison : idées, améliorations et intégrations

Idées adaptées à l'équipement déjà présent (Hue, Apple TV, robot Xiaomi, lave-linge Samsung,
Linky, chaudière, PC gaming RTX 5070, iPhone) et aux centres d'intérêt (sport, ping, jeux, Docker).

## ⭐ Les 10 coups de cœur

| Idée | Pourquoi | Matériel en plus |
|---|---|---|
| **Mode cinéma automatique** | Quand l'Apple TV lance un film, les Hue baissent ; à la pause, elles remontent doucement | Aucun |
| **Lessive terminée** | Notification sur l'iPhone, puis rappel si la machine n'est pas vidée 30 min après | Aucun |
| **Ménage quand personne n'est là** | Le robot Xiaomi démarre dès que tout le monde est parti, et s'arrête au retour | Aucun |
| **Jouer aux jeux du PC sur la TV** | Sunshine sur le PC + Moonlight sur l'Apple TV : les jeux du PC en streaming dans le salon, PC réveillé à distance | Une manette |
| **Assistant vocal 100 % local** | « Allume le salon », « Il fait combien dehors ? » en français, traité par la RTX 5070, sans Siri ni cloud | Haut-parleur Home Assistant Voice (environ 60 $) |
| **Le PC gaming dans Home Assistant** | HASS.Agent sur Windows : état du PC, jeu lancé, mise en veille à distance, lumières en « mode jeu » | Aucun |
| **Coût réel de chaque appareil** | Avec le ZLinky : ce que coûtent une session de jeu, une lessive, une semaine de chauffage | Module ZLinky (déjà prévu) |
| **Tableau de bord sportif** | Strava + résultats de ping (données FFTT de ce dépôt) sur un même écran | Aucun |
| **Runner GitHub Actions maison** | La mise à jour automatique du site SQY Ping tourne sur le serveur, plus sur les machines de GitHub | Aucun |
| **Détecteurs de fuite d'eau** | Sous le lave-linge et la chaudière : alerte immédiate + coupure possible | 2 capteurs Zigbee (environ 15 € pièce) |

## 🏠 Domotique avancée

- **Scènes par la voix ou un bouton** : « Je pars » (tout s'éteint, chauffage en éco, robot lancé),
  « Je rentre », « Bonne nuit » (lumières éteintes, chauffage baissé, alarme vérifiée). Via Siri,
  l'Apple Watch, un bouton Zigbee ou un widget iPhone.
- **Réveil lumineux** : les Hue s'allument progressivement avant l'alarme (déclenché par une
  automatisation de l'appli Raccourcis de l'iPhone).
- **Lumière qui suit la présence** : capteur de présence mmWave (détecte même une personne immobile)
  dans le salon ou la salle de bain.
- **Simulation de présence en vacances** : les Hue s'allument et s'éteignent comme d'habitude.
- **Qualité de l'air** : capteur de CO₂ qui prévient quand il faut aérer, et coupe le chauffage
  si une fenêtre reste ouverte.
- **Détecteur de fumée connecté** : alerte sur l'iPhone même quand on n'est pas là.
- **Heures creuses** : lancer la lessive à distance au bon moment si l'abonnement électrique en a.
- **Chauffage malin** : planning, mode absence, « boost » par la voix, consigne différente quand
  on reçoit quelqu'un.
- **Accès invité** : un compte Home Assistant limité à la domotique pour les personnes de passage,
  avec leur accord pour toute fonction de présence.

## 🏃 Sport et ping

- **Rappel de match** : la veille d'une rencontre de championnat (calendrier tiré des données du club),
  notification avec l'heure, l'adversaire, la météo et le temps de trajet jusqu'à la salle.
- **Résultats automatiques** : après la journée de championnat, les résultats et l'évolution des points
  FFTT arrivent dans Home Assistant (les scripts de `monclub/` publient vers Home Assistant).
- **Objectif du mois** : une lampe Hue change de couleur selon l'avancement d'un objectif Strava.
- **Résumé de la semaine** le dimanche soir : kilomètres, séances, matchs joués.
- **Résumé IA du week-end de ping** : `weekly_summary.py` + Ollama pour un texte rédigé, envoyé en notification.

## 🎮 Jeux

- **Moonlight sur l'Apple TV** (voir coups de cœur) : manette Bluetooth, jeux du PC sur la TV.
- **Serveur de jeu pour les amis** sur le mini-PC (Minecraft, ou serveur privé pour un jeu en ligne).
- **Statistiques de jeu** : un tableau de bord avec ses stats (par exemple CS2 via Leetify) à côté du sport.
- **Lumières de jeu** : les Hue passent en couleurs « jeu » quand un jeu se lance sur le PC.

## 🤖 IA locale (RTX 5070)

- **Assistant vocal local** Home Assistant (Whisper pour comprendre, Piper pour parler, Ollama pour réfléchir).
- **Briefing du matin rédigé** : l'IA transforme météo, transports et agenda en trois phrases naturelles.
- **Papiers classés automatiquement** : Paperless-ngx + IA lit, nomme et range factures et courriers.
- **Recherche dans les photos** : « photos de match de ping », « coucher de soleil », grâce à Immich.
- **Transcription** de vocaux et de réunions avec Whisper.

## 🐳 Côté Docker et infrastructure

- **GitOps** : tous les fichiers Docker Compose dans ce dépôt ; un outil (Komodo, Portainer, Dockge)
  déploie automatiquement à chaque commit.
- **Mises à jour sous contrôle** : Renovate propose une PR quand une image a une nouvelle version ;
  Docker Scout signale les failles connues des images utilisées.
- **Supervision** : Grafana + Prometheus (température, consommation, disques), Uptime Kuma, alertes ntfy.
- **Speedtest Tracker** : historique du débit de la fibre, preuve en cas de souci avec le FAI.
- **Tailscale exit node** : sur un Wi-Fi public, passer par la connexion de la maison.
- **Connexion unique** (Authelia ou Authentik) et passkeys pour tous les services.
- **Plus tard** : deuxième machine pour un cluster Proxmox, ou Proxmox Backup Server pour des sauvegardes
  incrémentales.

## 🍎 Écosystème Apple

- **HomeKit Bridge** : tout Home Assistant dans l'appli Maison, Siri et le Centre de contrôle.
- **Widgets et notifications interactives** de l'appli Home Assistant (boutons « Arrêter le chauffage »,
  « Lancer le robot » directement dans la notification).
- **CarPlay** : l'appli Home Assistant s'affiche dans la voiture (scènes « Je rentre », chauffage).
- **Apple TV comme hub Thread/Matter** : base pour les futurs objets Matter.
- **Apple Watch** : scènes et raccourcis au poignet.

## 🧾 Vie quotidienne

- **Homebox** : inventaire avec factures et garanties (à commencer par le matériel du serveur).
- **Mealie** : recettes, planning des repas et liste de courses partagée.
- **Actual Budget** : budget perso, abonnements, économies réalisées grâce au serveur.
- **Rappels d'entretien** : entretien annuel de la chaudière, filtre du robot, contrôle technique.

## 💶 Finances

- **Ghostfolio** : suivi de portefeuille (actions, ETF, crypto), performance, dividendes, répartition.
  Alternative auto-hébergée aux applis de suivi boursier.
- **Actual Budget** ou **Firefly III** : budget, catégories de dépenses, import des relevés bancaires
  (fichiers CSV ou OFX).
- **Wallos** : tous les abonnements au même endroit, avec rappel avant chaque renouvellement.
- **Dans Home Assistant** : cours des marchés en capteurs, alerte si un ETF ou une crypto bouge de plus de X %.
- **Prix des carburants** : intégration communautaire qui affiche la station la moins chère autour de soi.
- **Électricité** : si le contrat est en option Tempo, alerte la veille d'un jour rouge et décalage
  automatique des appareils gourmands.
- **Changedetection.io** : alerte quand un prix baisse (par exemple le mini-PC de la liste de courses).
- **Résumé financier du dimanche** rédigé par l'IA locale (les données ne quittent pas la maison).

## 📰 Actualités

- **FreshRSS** ou **Miniflux** : un lecteur RSS pour toutes ses sources (presse, blogs tech, sport,
  Docker, ping), lisible sur l'iPhone avec une appli compatible.
- **Revue de presse IA** : chaque matin, Ollama résume les articles de la nuit en quelques lignes, par thème.
- **Briefing audio du matin** sur les enceintes : météo, transports, actualités résumées, marchés.
- **Alertes ciblées** : notification seulement pour certains mots-clés (une équipe, une entreprise,
  une sortie de jeu, une nouvelle version de Docker).
- **Wallabag** ou **Karakeep** : mettre un article de côté pour le lire plus tard, même hors ligne.

## 🔊 Enceintes connectées

Comparatif détaillé : [benchmark-enceintes.md](benchmark-enceintes.md).

| Choix | Points forts | Limites | Ordre de prix |
|---|---|---|---|
| **HomePod mini** | Siri, AirPlay 2, s'accorde avec l'iPhone et l'Apple TV, hub Thread/Matter | Assistant vocal Apple uniquement | Environ 100 € |
| **Sonos (Era 100…)** | Très bon son, excellente intégration Home Assistant en local, AirPlay 2 | Plus cher | Environ 250 € |
| **Home Assistant Voice** | Assistant vocal 100 % local (avec Ollama sur la RTX 5070) | Petit haut-parleur : à coupler à une vraie enceinte pour la musique | Environ 60 $ |
| **Devialet (Phantom I/II, Mania, Dione)** | Son haut de gamme, AirPlay 2, **intégration Home Assistant officielle** en local (Phantom I et II testées) | Pas d'assistant vocal intégré ; Mania partiellement reconnue (pas de lecture/pause) ; très cher | Plusieurs centaines à plusieurs milliers d'euros |
| Echo (Amazon) ou Nest (Google) | Pas chers, bonnes annonces vocales | Cloud et collecte de données, à l'opposé du projet | Environ 50 à 100 € |

**Avec Home Assistant :**
- **Music Assistant** (module de Home Assistant) : une seule interface pour la musique (Spotify,
  radios, fichiers locaux…) vers toutes les enceintes, en multiroom.
- **Annonces vocales** : « La lessive est finie », « Ton train part dans 10 minutes », « Il va pleuvoir ».
- **Musique qui suit** : la musique passe d'une pièce à l'autre, s'arrête quand on sort.
- **Réveil en douceur** : lumière Hue progressive + radio ou playlist à faible volume.

**Combinaison conseillée** : HomePod mini (musique, Siri, Matter) dans le salon, et plus tard un
Home Assistant Voice pour l'assistant vocal local.

## 🛒 Matériel en plus, par ordre d'intérêt

| Article | Usage | Ordre de prix |
|---|---|---|
| 2 détecteurs de fuite d'eau Zigbee | Lave-linge, chaudière | Environ 15 € pièce |
| Manette Bluetooth | Moonlight sur l'Apple TV | Environ 40 à 60 € |
| Haut-parleur Home Assistant Voice | Assistant vocal local | Environ 60 $ |
| Capteur de CO₂ | Qualité de l'air | Environ 40 à 80 € |
| Capteur de présence mmWave | Lumières automatiques | Environ 30 à 80 € |
| Détecteur de fumée connecté | Sécurité | Environ 30 à 50 € |
| HomePod mini | Musique, Siri, annonces, hub Matter | Environ 100 € |

Prix indicatifs, à vérifier au moment de l'achat.
