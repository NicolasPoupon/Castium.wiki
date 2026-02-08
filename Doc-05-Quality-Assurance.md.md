
## 1. Objectif QA

Garantir que Castium reste:

- stable,
- testable,
- sécurisé,
- cohérent entre environnement local et production.

## 2. Ce qui est déjà en place

- Tests automatisés via Vitest.
- Pipeline CI GitHub Actions à chaque push (`.github/workflows/tests.yml`).
- Lint/format via ESLint + Prettier.
- Convention de commits avec préfixes (`[ADD]`, `[FIX]`, `[DOC]`, etc.).

Exécution observée localement:

- `pnpm --dir castium test`
- résultat: 4 fichiers de tests passés, 7 tests passés.

## 3. Stratégie de test prévue par la suite (projet)

Niveaux:

- Unitaire: fonctions pures (parsing, helpers, règles métier).
- Intégration: composables + accès Supabase mocké.
- Composant: rendu/props/events.
- Fonctionnel: parcours utilisateur clés (auth, upload, favoris, playlists).
- E2E (à ajouter): Cypress/Playwright sur environnements de pré-prod.

## 4. Revue de code et collaboration

Cadre recommandé:

1. Feature branch par sujet.
2. Pull request obligatoire.
3. Au moins 1 relecture croisée.
4. Merge si CI verte + checklist QA validée.

Checklist PR:

- Test local exécuté.
- Lint exécuté.
- Impact DB/migration documenté.
- Impact accessibilité traité ou listé.

## 5. Feedback utilisateurs (entourage)

Méthode proposée:

- Sessions tests guidées (30-45 min).
- 5 scénarios imposés (inscription, musique, film, radio, réglages).
- Grille de feedback simple:
- tâche réussie (oui/non)
- difficulté ressentie (1 à 5)
- bug rencontré (oui/non)
- verbatim utilisateur

Objectif minimal:

- 8 à 12 testeurs externes.
- 2 vagues (mi-parcours puis avant livraison finale).

## 6. Gestion des environnements

Environnements cibles:

- Dev local: machine dev + base dev Supabase.
- Pré-prod/recette: build proche prod, jeux de données de test.
- Prod: base prod + déploiement final.

Règles:

- Jamais de données sensibles réelles en dev local.
- Variables d'environnement séparées (`.env` distincts).
- Migrations testées en dev avant application prod.

## 7. Indicateurs QA à suivre

- Taux de réussite CI (% de pipelines verts).
- Nombre de bugs ouverts/fermés par sprint.
- Temps moyen de correction d'un bug bloquant.
- Couverture de test (objectif à introduire avec seuil minimal).

## 8. Prochaines améliorations QA

1. Ajouter un rapport de couverture (Vitest coverage).
2. Ajouter des tests E2E critiques.
3. Ajouter des tests de non-régression sur les composables majeurs.
4. Automatiser un check sécurité dépendances (Dependabot/Snyk/GHAS).
