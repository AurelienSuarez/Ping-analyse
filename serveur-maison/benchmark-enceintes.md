# Benchmark des enceintes compatibles Home Assistant

> Prix indicatifs (ordres de grandeur, à vérifier) et qualité d'intégration telle que documentée
> par Home Assistant et sa communauté. « Local » = fonctionne sans passer par le cloud du fabricant.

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
| **Home Assistant Voice** | ✅ Native | ✅ | ✅ | ❌ | ✅ **100 % local** (avec Ollama) | Environ 60 $ | ⭐⭐⭐⭐ pour la voix, ⭐ pour la musique |

## Points clés

- **Meilleure intégration Home Assistant** : Sonos. Tout fonctionne en local, les annonces coupent puis
  reprennent la musique proprement, et Music Assistant les gère nativement.
- **Le plus cohérent avec un iPhone et une Apple TV** : HomePod mini. Siri, AirPlay, hub Matter/Thread,
  mais un contrôle plus limité depuis Home Assistant.
- **Meilleur rapport qualité/prix** : WiiM. Un streamer WiiM peut aussi rendre « connectée » une
  enceinte ou une chaîne hi-fi existante.
- **Assistant vocal privé** : Home Assistant Voice, à combiner avec une vraie enceinte pour la musique.
- **À éviter pour ce projet** : Amazon Echo (cloud, intégration fragile), sauf pour des annonces simples
  à petit prix.

## Recommandation pour l'appartement

| Pièce | Proposition |
|---|---|
| Salon | **Devialet** (déjà là, après réparation) avec l'Apple TV |
| Chambre ou cuisine | **HomePod mini** (Siri, réveil musical) ou **Sonos Era 100** (meilleure intégration) |
| Assistant vocal | **Home Assistant Voice** (local, avec la RTX 5070) |
| Plus tard, petit budget | **Streamer WiiM** sur une enceinte existante |
