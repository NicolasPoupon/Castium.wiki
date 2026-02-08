
## 1. Stack test

- Vitest
- Vue Test Utils
- jsdom
- GitHub Actions CI

## 2. Types de tests actuellement en place

## 2.1 Unit tests

- Fichier: `castium/tests/unit/math.unit.test.ts`
- But: tester des fonctions isolées (`sum`).

## 2.2 Integration tests

- Fichier: `castium/tests/integration/math.integration.test.ts`
- But: tester interaction entre fonctions (`sum` + `average`).

## 2.3 Component tests

- Fichier: `castium/tests/component/TestButton.spec.ts`
- But: rendu composant + événement click.

## 2.4 Functional tests

- Fichier: `castium/tests/functional/LoginForm.functional.test.ts`
- But: scénario utilisateur de soumission de formulaire.

## 3. Résultat observé

Commande exécutée:

- `pnpm --dir castium test`

Résultat:

- 4 fichiers de tests passés
- 7 tests passés

## 4. CI

Workflow:

- `.github/workflows/tests.yml`
- déclenchement à chaque push
- install + run `pnpm test`

## 5. Limites actuelles

- couverture métier réelle encore faible (beaucoup d'exemples).
- peu de tests sur composables critiques (auth, player, uploads, suppression compte).
- pas de tests E2E observés.
- coverage non intégrée dans la pipeline.

## 6. Plan d'amélioration test

1. Ajouter tests unitaires sur parsers et utilitaires média.
2. Ajouter tests intégration sur composables Supabase mockés.
3. Ajouter E2E (Playwright) sur flows critiques.
4. Ajouter couverture + seuil (ex: 70% global puis montée progressive).
