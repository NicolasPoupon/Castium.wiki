## 1. Vision planning

**Période réelle du projet : novembre 2025 → début février 2026**

L’activité de développement visible sur le dépôt GitHub débute **mi-novembre 2025**.  
Les phases de cadrage et de réflexion ont été menées **en amont**, de manière informelle, puis concrétisées rapidement dans le code.

Le planning présenté ci-dessous reflète **le déroulement réel du projet**, basé sur :
- l’historique Git,
- les livrables fonctionnels,
- les jalons techniques atteints.

---

## 2. Organisation transverse

Sur toute la durée du projet :

- **Weekly d’équipe (lundi)** :
  - suivi de l’avancement,
  - identification des blocages,
  - priorisation des tâches,
  - mise à jour du GitHub Project / documentation.

---

## 3. Timeline détaillée

### Novembre 2025 – Cadrage rapide & bootstrap technique

Phase de démarrage effectif du projet.

Travaux réalisés :
- Clarification du périmètre MVP.
- Choix de l’architecture web full-stack.
- Mise en place du socle frontend (Nuxt, i18n, Tailwind).
- Premières pages : landing, authentification, navigation.

Preuves dépôt :
- Premiers commits entre **2025-11-13** et **2025-11-24**.

Livrables :
- Structure du projet.
- Navigation fonctionnelle.
- Base i18n.
- Auth UI initiale.

---

### Décembre 2025 – Socle produit fonctionnel

Phase de construction du cœur applicatif.

Travaux réalisés :
- Intégration de l’authentification Supabase.
- Mise en place des pages films.
- Enrichissement des données via l’API TMDB.
- Début des tests et du pipeline CI.
- Stabilisation de la navigation et du routing.

Preuves dépôt :
- Forte activité en décembre (**~34 commits observés**).

Livrables :
- Authentification opérationnelle.
- Parcours utilisateur cohérent.
- Premier cas d’usage multimédia complet (films).

---

### Janvier 2026 – Accélération des fonctionnalités multimédia

Extension du produit au-delà du cas “films”.

Travaux réalisés :
- Gestion des lectures vidéo locales et cloud.
- Musique locale / cloud.
- Playlists utilisateur.
- Stabilisation globale (auth, i18n, routing, middleware).

Preuves dépôt :
- Activité régulière en janvier (**~19 commits**).

Livrables :
- Support multi-médias.
- Gestion utilisateur avancée.
- Application utilisable sur plusieurs types de contenus.

---

### Début février 2026 – Finalisation & consolidation

Phase de complétion fonctionnelle et de polish.

Travaux réalisés :
- TV (IPTV).
- Radio + proxy.
- Page Settings avancée :
  - streams personnalisés,
  - suppression des données,
  - suppression de compte.
- Support photos (local / cloud).
- Amélioration de la documentation et du README.

Preuves dépôt :
- Forte activité début février (**~42 commits observés**).

Livrables :
- Couverture multimédia complète.
- Paramétrage utilisateur avancé.
- Documentation à jour.

---

## 4. Vue synthétique par phase

| Phase | Objectif principal | Statut |
|---|---|---|
| Novembre | Bootstrap + cadrage rapide | Réalisé |
| Décembre | Socle produit fonctionnel | Réalisé |
| Janvier | Accélération multimédia | Réalisé |
| Début février | Finalisation & consolidation | Réalisé |

---

## 5. Perspectives post-février

Axes d’amélioration identifiés :

- Renforcement QA et tests automatisés.
- Amélioration de l’accessibilité (a11y).
- Optimisation des performances.
- Monitoring et observabilité.
- Préparation d’une release bêta publique.
- Maintien des weekly avec suivi KPI produit/qualité.
