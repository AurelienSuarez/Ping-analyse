# Benchmark des enceintes compatibles Home Assistant

> Prix indicatifs (ordres de grandeur, à vérifier) et qualité d'intégration telle que documentée
> par Home Assistant et sa communauté.
> Sources Bose et Marshall : [bose.com](https://www.bose.com/soundtouch-end-of-life),
> [What Hi-Fi](https://www.whathifi.com/speakers/wireless-speakers/bose-extends-the-life-of-its-soundtouch-speakers-following-backlash-heres-which-features-will-still-work),
> [SoundTouchPlus](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus/discussions/37),
> [manuel Marshall Uxbridge](https://www.marshall.com/on/demandware.static/-/Library-Sites-SharedLibrary-Marshall/default/images/cms-pages/user/Uxbridge_Online_User_manual_Google_Assistant_2020-02-25_en.pdf),
> [test Acton III](https://armorsound.com/best-marshall-acton-iii-stereo-home-speaker-review/). « Local » = fonctionne sans passer par le cloud du fabricant.

## Critères

- **Intégration** : officielle dans Home Assistant, locale ou cloud.
- **Annonces** : faire parler l'enceinte (« La lessive est finie ») et reprendre la musique après.
- **Music Assistant** : piloter la musique et le multiroom depuis Home Assistant.
- **AirPlay 2** : envoyer le son depuis l'iPhone et l'Apple TV.
- **Assistant vocal** : micro intégré.

## Tableau comparatif

| Marque / modèle | Intégration HA | Annonces | Music Assistant | AirPlay 2 | Assistant vocal | Prix indicatif | Note |
|---|---|---|---|---|---|---|---|
| **Sonos** (Era 100, Era 300, Move 2, barres de son) | ✅ Officielle, **locale**, très complète | ✅ Excellentes (reprise de la musique) | ✅ Natif | ✅ | Sonos Voice / Alexa | Environ 250 à 500 € | ⭐⭐⭐⭐⭐ |
| **Apple HomePod mini / HomePod** | 🟡 Via AirPlay et l'intégration Apple TV, contrôle limité | 🟡 Possibles via Music Assistant | ✅ Via AirPlay | ✅ | Siri | Environ 100 € (mini), 350 € (HomePod) | ⭐⭐⭐⭐ (écosystème Apple) |
| **Devialet Phantom I / II** | ✅ Officielle, locale | 🟡 Possibles via AirPlay, à tester | 🟡 Via AirPlay, à tester | ✅ | ❌ | Plusieurs centaines à milliers d'€ | ⭐⭐⭐⭐ (son exceptionnel) |
| **Bang & Olufsen** (gamme récente : Beosound A5, Balance…) | ✅ Officielle, locale | ✅ | 🟡 Via AirPlay | ✅ | Selon modèle | Plus de 1 000 € | ⭐⭐⭐⭐ |
| **Google Nest / Google Home** | ✅ Google Cast, local pour le son | ✅ Très bonnes | ✅ Natif (Cast) | ❌ | Google Assistant (cloud) | Environ 60 à 120 € | ⭐⭐⭐ (vie privée) |
| **Amazon Echo** | 🟡 Via le cloud Amazon, moins fiable | 🟡 | ❌ ou limité | ❌ | Alexa (cloud) | Environ 50 à 120 € | ⭐⭐ |
| **Denon / Marantz (HEOS)** | ✅ Officielle, locale | ✅ | ✅ | ✅ (récents) | ❌ | Environ 300 € et plus | ⭐⭐⭐⭐ |
| **Yamaha MusicCast** | ✅ Officielle, locale | ✅ | ✅ Via DLNA/AirPlay | ✅ (récents) | ❌ | Environ 200 à 500 € | ⭐⭐⭐ |
| **Bluesound (BluOS)** | ✅ Officielle, locale | ✅ | ✅ | ✅ | ❌ | Environ 300 à 800 € | ⭐⭐⭐⭐ |
| **WiiM** (streamers et enceintes, plateforme LinkPlay) | ✅ Officielle, locale | ✅ | ✅ | ✅ | Selon modèle | Environ 90 à 250 € | ⭐⭐⭐⭐ (rapport qualité/prix) |
| **Bose SoundTouch** (anciens modèles) | ❌ Cloud arrêté en mai 2026 ; contrôle local partiel via projets communautaires (API ouverte par Bose) | 🟡 Via Music Assistant (DLNA/UPnP), à tester | 🟡 DLNA | Selon modèle | ❌ | Occasion | ⭐ |
| **Bose Smart** (gamme actuelle : barres de son, Home Speaker) | 🟡 Pas d'intégration officielle ; Google Cast ou AirPlay selon le modèle | 🟡 Via Google Cast | 🟡 Via Cast / AirPlay | Selon modèle | Alexa (cloud) | Environ 300 à 900 € | ⭐⭐ |
| **Marshall Wi-Fi** (Uxbridge, anciennes gammes « Multi-room » et « Voice ») | 🟡 Via Google Cast (Chromecast intégré), pas d'intégration dédiée | ✅ Via Google Cast | ✅ Via Cast | ✅ | Google ou Alexa selon modèle | Environ 150 à 400 € (souvent en occasion) | ⭐⭐⭐ |
| **Marshall gamme III** (Acton III, Stanmore III, Woburn III) | ❌ Bluetooth uniquement, pas de Wi-Fi | ❌ | ❌ | ❌ | ❌ | Environ 250 à 500 € | ⭐ |
| **Home Assistant Voice** | ✅ Native | ✅ | ✅ | ❌ | ✅ **100 % local** (avec Ollama) | Environ 60 $ | ⭐⭐⭐⭐ pour la voix, ⭐ pour la musique |

## Points clés

- **Meilleure intégration Home Assistant** : Sonos. Tout fonctionne en local, les annonces coupent puis
  reprennent la musique proprement, et Music Assistant les gère nativement.
- **Le plus cohérent avec un iPhone et une Apple TV** : HomePod mini. Siri, AirPlay, hub Matter/Thread,
  mais un contrôle plus limité depuis Home Assistant.
- **Meilleur rapport qualité/prix** : WiiM. Un streamer WiiM peut aussi rendre « connectée » une
  enceinte ou une chaîne hi-fi existante.
- **Assistant vocal privé** : Home Assistant Voice, à combiner avec une vraie enceinte pour la musique.
- **Bose** : la gamme SoundTouch a perdu son cloud en mai 2026 ; la gamme Smart passe par Google Cast
  ou AirPlay, sans intégration dédiée. Possible, mais pas un bon choix pour Home Assistant.
- **Marshall** : seuls les modèles Wi-Fi avec Chromecast s'intègrent (via Google Cast). Les gammes III,
  en Bluetooth seul, ne sont pas pilotables par Home Assistant.
- **À éviter pour ce projet** : Amazon Echo (cloud, intégration fragile), sauf pour des annonces simples
  à petit prix.

## Recommandation pour l'appartement

| Pièce | Proposition |
|---|---|
| Salon | **Devialet** (déjà là, après réparation) avec l'Apple TV |
| Chambre ou cuisine | **HomePod mini** (Siri, réveil musical) ou **Sonos Era 100** (meilleure intégration) |
| Assistant vocal | **Home Assistant Voice** (local, avec la RTX 5070) |
| Plus tard, petit budget | **Streamer WiiM** sur une enceinte existante |

## Avec Spotify (service utilisé)

- **Spotify Connect** : lancer la musique depuis l'appli Spotify directement sur l'enceinte, sans passer
  par le téléphone. Pris en charge par Sonos, Devialet, WiiM, Bluesound, HEOS, Google Cast, Marshall Wi-Fi.
- **HomePod** : **pas de Spotify intégré**, seulement en AirPlay depuis l'iPhone, et Siri ne peut pas
  lancer Spotify sur le HomePod. Moins intéressant avec Spotify.
- **Home Assistant** : intégration Spotify officielle (compte Premium) pour piloter les enceintes
  Spotify Connect, et Music Assistant avec Spotify comme source (Premium requis).

**Recommandation mise à jour** : pour la chambre ou la cuisine, **Sonos Era 100** plutôt qu'un HomePod mini
(Spotify Connect natif + meilleure intégration Home Assistant). La Devialet reste au salon (Spotify Connect).

## Plan audio par pièce

Besoins exprimés : un « home cinéma » 2 enceintes autour de l'écran du bureau, une commande vocale à côté
du clavier, une enceinte avec contrôle vocal dans la chambre, la Devialet au salon (peut-être une 2e cette
année) avec un objet de contrôle vocal. Service de musique : Spotify.

### Bureau (PC gaming)
Pour le jeu, les enceintes doivent être **branchées au PC en filaire** (pas de décalage du son).
Pour la musique et Home Assistant, il leur faut **aussi** du Wi-Fi (Spotify Connect, AirPlay, Google Cast).

| Option | Matériel | Avantages | Prix indicatif |
|---|---|---|---|
| **Économique** | 2 enceintes actives de bureau (ex. Edifier MR4 ou R1280DBs) branchées au PC + **streamer WiiM** sur leur 2e entrée | Gaming sans latence, Spotify Connect, AirPlay et Home Assistant via le WiiM | Environ 200 à 300 € |
| **Premium** | **KEF LSX II** (ou LSX II LT) : paire d'enceintes Wi-Fi avec entrée USB-C pour le PC | Un seul produit, très bon son, Spotify Connect, AirPlay 2, Chromecast | Environ 1 000 à 1 400 € |
| Bonus | Petit caisson de basses | Plus d'impact en jeu et en film | Environ 150 à 400 € |

#### Options détaillées pour le bureau (prix relevés, à vérifier)

| Option | Branchement au PC | Streaming | Home Assistant | Prix relevé |
|---|---|---|---|---|
| **Edifier MR4 + WiiM Pro / Pro Plus** | Jack (sans latence) | Spotify Connect, AirPlay 2, Chromecast via le WiiM | ✅ Intégration officielle locale (WiiM/LinkPlay) | Environ 300 à 320 € le pack ([Kirstein](https://www.kirstein.de/fr/HiFi/Streamers-en-reseau/WiiM-Pro-Plus-Edifier-MR4-Ensemble-Stereo-Streaming.html)) |
| **Triangle AIO Twin** (marque française) | Jack, optique ou Bluetooth | Wi-Fi, AirPlay, Spotify Connect (AirPlay 2 et Chromecast : sources contradictoires) | 🟡 Pas d'intégration dédiée connue | Environ 699 € la paire ([LDLC](https://www.ldlc.com/en/product/PB00433177.html), [Triangle](https://www.trianglehifi.fr/en/collections/enceintes-bluetooth/categorie_multiroom)) |
| **KEF LSX II LT** | **USB-C** (tout-en-un) | Spotify Connect, AirPlay 2, Chromecast | 🟡 Via Google Cast | Environ 990 à 999 €, vue à 849 € en promo ([KEF](https://eu.kef.com/products/lsx-2-lt), [LDLC](https://ldlc.com/fiche/PB00727465.html), [Son-Vidéo](https://www.son-video.com/article/enceintes-enceintes-enceintes-sans-fil-hi-fi/kef/lsx-2-lt-blanc)) |
| ❌ Paire de Sonos Era 100 | Entrée ligne avec adaptateur | Spotify Connect, AirPlay 2 | ✅ | Déconseillé : décalage du son en jeu |
| ❌ Enceintes Bluetooth | Bluetooth | — | ❌ | Déconseillé : décalage du son en jeu |

**Commande vocale à côté du clavier** : **Home Assistant Voice** (local, avec la RTX 5070).
Exemples : « mode jeu » (Hue en couleurs, notifications coupées), « mets le PC en veille » (via HASS.Agent),
« lance ma playlist focus sur le bureau ».

### Chambre
| Matériel | Rôle | Prix indicatif |
|---|---|---|
| **Sonos Era 100** | Musique (Spotify Connect), contrôle vocal de la musique (Sonos Voice Control), annonces | Environ 250 € |
| **Home Assistant Voice** (table de nuit) | Domotique à la voix : « bonne nuit », réveil, chauffage | Environ 60 $ |
Réveil : lumière Hue progressive + playlist Spotify sur l'Era 100.

#### Options détaillées pour la chambre (prix indicatifs)

| Option | Musique (Spotify) | Commande vocale | Home Assistant | Vie privée | Prix indicatif |
|---|---|---|---|---|---|
| **Sonos Era 100 + Home Assistant Voice** | ✅ Spotify Connect, bon son | Sonos Voice (musique) + HA Voice local (domotique) | ✅ Officielle, locale | ✅ | Environ 250 € + 60 $ |
| **Home Assistant Voice + petite enceinte filaire** | 🟡 Via Music Assistant (pas de Spotify Connect direct) | ✅ 100 % local, pour tout | ✅ Native | ✅✅ | Environ 60 $ + 50 à 100 € |
| **Google Nest Audio / enceinte Google Home** | ✅ Spotify Connect | Google Assistant (cloud) pour tout | 🟡 Son local via Cast ; commandes vocales HA via le cloud | ❌ | Environ 60 à 120 € |
| Amazon Echo | ✅ Spotify | Alexa (cloud) | 🟡 Via le cloud | ❌ | Environ 50 à 120 € |
| HomePod mini | ❌ Pas de Spotify intégré | Siri | 🟡 | ✅ | Environ 100 € |

Pour une chambre : bouton de coupure du micro, mode nuit (volume limité le soir), réveil Hue + musique.

### Salon
| Matériel | Rôle | Prix indicatif |
|---|---|---|
| **Devialet** (après réparation) | Musique (Spotify Connect), son de l'Apple TV | Déjà possédée |
| 2e Devialet (plus tard) | Paire stéréo avec la première | Selon modèle |
| **Home Assistant Voice** | Commande vocale locale : « mode cinéma », « pause », lumières | Environ 60 $ |
Sans rien acheter : la **télécommande Siri de l'Apple TV** pilote aussi les lumières et scènes via HomeKit Bridge.

#### Détails pour le salon

**Son de la TV et de l'Apple TV vers la Devialet**
| Branchement | Avantages | Limites |
|---|---|---|
| **Câble optique** TV → Devialet | Simple, fiable, sans décalage, tous les appareils branchés à la TV | Le volume se règle avec la télécommande Devialet ou Home Assistant |
| **AirPlay** Apple TV → Devialet | Sans câble, l'Apple TV compense le décalage image/son | Seulement le son de l'Apple TV |

**Une ou deux Devialet ?**
- Une seule : très bien pour la musique et les films.
- Deux en **paire stéréo** (gauche/droite de la TV) : vraie scène sonore pour les films et les jeux.
  Modèle actuel : **Phantom I**. Pour la paire stéréo, viser une 2e Phantom I de la même version
  (103 dB ou 108 dB), y compris en occasion.

**Contrôle vocal**
| Option | Ce que ça permet | Prix indicatif |
|---|---|---|
| **Home Assistant Voice** (recommandé) | « Mode cinéma », « pause », « joue ma playlist sur la Devialet », lumières, chauffage, en local | Environ 60 $ |
| Télécommande Siri de l'Apple TV (déjà possédée) | Lumières et scènes via HomeKit Bridge, recherche de films | Gratuit |

**Automatisations salon**
- **Mode cinéma** : un film démarre sur l'Apple TV → Hue tamisées, Devialet sur l'entrée TV, notifications en silencieux.
- **Pause intelligente** : on met en pause → lumières douces ; on relance → elles se re-tamisent.
- **Musique d'accueil** : en rentrant le soir, une playlist Spotify démarre à faible volume (désactivable).
- **Annonces** sur la Devialet (« la lessive est finie »), sauf pendant un film.

**En attendant la réparation** : le son passe par la TV, et tout le reste (Hue, scènes, voix) fonctionne déjà.

### Multiroom
**Music Assistant** regroupe Devialet, Sonos et enceintes du bureau : la même playlist Spotify dans toutes
les pièces, ou la musique qui suit d'une pièce à l'autre.

### Budget audio total (hors Devialet)
| Scénario | Bureau | Chambre | Voix (3 × HA Voice) | Total indicatif |
|---|---|---|---|---|
| Économique | Environ 250 € | Environ 250 € | Environ 180 $ | **Environ 700 €** |
| Premium | Environ 1 200 € | Environ 250 € | Environ 180 $ | **Environ 1 650 €** |

Ce budget est séparé de celui du serveur.

