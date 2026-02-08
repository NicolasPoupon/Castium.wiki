# Doc 6 - Présentation de la solution Castium

## 0. Cadre du sujet

Le sujet de départ s'appuie sur Kodi:

- reproduire au plus proche les fonctionnalités clés d'un media center,
- rester libre sur les choix techniques, à condition de pouvoir les justifier,
- être évalué sur le produit ET sur la méthode (collaboration, CI, gestion de projet, agilité, tests).

Référence: https://kodi.tv/

## 1. Problème adressé

Les utilisateurs ont souvent leurs contenus dispersés:

- vidéos locales,
- musique locale et cloud,
- playlists Spotify,
- contenu YouTube,
- radios web,
- chaînes IPTV,
- photos.

Résultat: expérience fragmentée, faible continuité entre appareils, peu de personnalisation globale.

## 2. Proposition de valeur Castium

Castium centralise ces usages dans une interface unique:

- même logique de navigation,
- compte unique,
- favoris/progression par domaine,
- expérience multimédia cohérente.

## 3. Pourquoi ces choix techniques répondent au besoin

- Nuxt: accélère la livraison d'un front riche et organisé.
- Supabase: permet auth + DB + storage avec contrôle d'accès fin.
- APIs spécialisées (TMDB/Spotify/YouTube/Radio/IPTV): enrichissement contenu sans réinventer les catalogues.
- Composables métier: structure claire et extensible.

Lien direct avec le sujet:

- logique \"media center\" proche de Kodi (multi-médias, personnalisation, extensions via APIs),
- justification explicite des choix dans la documentation technique/comparative.

## 4. Fonctionnalités couvertes

- Films/séries avec métadonnées.
- Musique locale/cloud + Spotify.
- Podcasts locaux/cloud.
- TV + radio + flux personnalisés.
- Lectures vidéos locales/cloud + YouTube.
- Photos locales/cloud.
- Paramètres avancés (langue, thème, sécurité compte, suppression données).

## 5. Bénéfices utilisateurs

- Gain de temps d'accès au contenu.
- Réduction de la fragmentation outils.
- Expérience homogène quel que soit le média.
- Contrôle renforcé des données personnelles.

## 6. Limites actuelles

- Couverture de tests encore partielle.
- Accessibilité non finalisée WCAG AA complète.
- Observabilité/monitoring produit à renforcer.

## 7. Vision d'évolution

- se rapprocher encore du niveau de personnalisation d'un media center complet,
- augmenter la profondeur test-driven sur les flux critiques,
- améliorer la maturité ops (monitoring + qualité de service).
