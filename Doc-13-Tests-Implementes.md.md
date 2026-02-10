# Doc 13 - Tests et couverture: état actuel

## 1. Stack de test

- Vitest (runner)
- Vue Test Utils (tests composants Vue 3)
- jsdom (environnement DOM simulé)
- @vitest/coverage-v8 (coverage)
- GitHub Actions (CI)

## 2. Périmètre des tests présents

Répertoire: `castium/tests/`

- `unit/`: 16 fichiers
- `integration/`: 5 fichiers
- `component/`: 9 fichiers
- `functional/`: 5 fichiers
- total exécuté par Vitest: 36 fichiers

Exemples représentatifs:

- unitaire: `castium/tests/unit/composables/useTheme.test.ts`
- integration: `castium/tests/integration/api-validation.test.ts`
- composant: `castium/tests/component/Settings.test.ts`
- fonctionnel: `castium/tests/functional/complete-workflows.test.ts`

## 3. CI tests + couverture

Workflow:

- `.github/workflows/tests.yml`

Déclenchement:

- push sur toutes les branches
- pull_request vers `main` et `develop`

Pipeline:

1. checkout du repo
2. setup Node 22
3. setup pnpm 10
4. cache du store pnpm
5. `pnpm install` dans `castium/`
6. `vitest --run --coverage` + export JUnit
7. commentaire de couverture sur PR (`davelosert/vitest-coverage-report-action`)
8. annotations de tests (`dorny/test-reporter`)
9. upload artifacts coverage HTML

Schéma de fonctionnement:

![Schema CI tests et couverture](../screenshots/tests-coverage-ci-flow.svg)

## 4. Limites actuelles

- pas de seuil de couverture bloquant en CI (aucun `threshold` configuré).
- pas de suite E2E (Playwright/Cypress) active dans la pipeline.
- plusieurs zones métier restent à couvrir (pages media, flux longs, erreurs réseau).

## 5. Plan d'amélioration cible

1. introduire des seuils progressifs de couverture dans Vitest.
2. ajouter un lot E2E minimal sur les flows critiques (auth + lecture media).
3. couvrir prioritairement les composables métier volumineux (cloud/local media, radio, video upload).
4. ajouter une métrique de tendance de couverture par PR.

---

<p align="center">
  <img src="../branding/Logo.svg" alt="Castium" width="72" />
</p>

<p align="center">
  <strong>Castium Docs</strong><br/>
  <a href="./INDEX.md">Hub</a> · <a href="../../README.md">README</a> · <a href="../../LICENSE">Licence MIT</a><br/>
  <em>Mise à jour: 2026-02-10</em>
</p>
