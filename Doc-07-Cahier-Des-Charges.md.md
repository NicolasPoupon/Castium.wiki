
## 1. Objectif global

Créer une plateforme web multimédia personnelle, unifiée et moderne, permettant de gérer et consommer plusieurs types de contenus au même endroit.

Contrainte de sujet:

- projet inspiré d'une application existante (Kodi),
- conservation des fonctionnalités fondamentales d'un media center,
- liberté technique avec obligation de justification argumentée.

## 2. Périmètre fonctionnel réalisé

| Domaine | Exigence | Statut |
|---|---|---|
| Authentification | Signup/Login/Logout + reset password | Fait |
| Films | Listing, détail, recherche, métadonnées TMDB | Fait |
| Musique locale | Lecture, playlists, likes, reprise | Fait |
| Musique cloud | Upload/lecture/gestion playlists | Fait |
| Spotify | OAuth + playlists + recherche + lecture | Fait |
| Podcasts | Local + cloud + progression | Fait |
| Vidéo (lectures) | Local + upload cloud + progression | Fait |
| YouTube | OAuth + playlists + lecture | Fait |
| TV | IPTV catégories/langues + favoris | Fait |
| Radio | Stations + favoris + proxy flux | Fait |
| Photos | Local + cloud + dossiers/favoris | Fait |
| Settings | Langue, thème, streams perso, suppression données/compte | Fait |
| CI tests | Workflow tests sur push | Fait |

## 3. Exigences non-fonctionnelles

| Exigence | État |
|---|---|
| Performance front acceptable | Partiellement validé |
| Sécurité accès données utilisateurs | En place (RLS + auth) |
| Accessibilité WCAG AA | Partiellement couverte |
| Observabilité production | À renforcer |
| Collaboration outillée (Notion, GitHub, CI) | En place |
| Méthode agile + pilotage hebdomadaire | En place (weekly lundi) |
| Développement piloté par les tests (TDD) | Partiellement appliqué |

## 4. Améliorations prioritaires

1. Renforcer les tests métier (composables + flows critiques).
2. Mettre en place couverture de tests et seuil minimal CI.
3. Finaliser accessibilité clavier/focus/contraste/ARIA.
4. Ajouter monitoring erreurs front/API.
5. Uniformiser suppression de compte (voie unique robuste).

## 5. Nouvelles fonctionnalités possibles

- Recommandations personnalisées (machine learning léger ou rules engine).
- Synchronisation multi-appareils plus fine (positions temps réel).
- Partage de playlists (privé/public).
- Mode hors-ligne pour certains contenus.
- Profiling d'usage et dashboard personnel.

## 6. Critères d'acceptation (soutenance)

1. Montrer l'alignement avec le besoin \"type Kodi\".
2. Justifier les choix techniques avec comparaison argumentée.
3. Démontrer la conduite de projet (collaboration, CI, qualité, tests).
4. Présenter un plan d'amélioration crédible post-livraison.
