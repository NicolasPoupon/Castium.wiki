
## 1. Organisation d'équipe

Cadre de travail recommandé/constaté:

- documentation et suivi sur Notion,
- pilotage des tâches via GitHub Projects,
- synchronisation régulière hebdomadaire (weekly le lundi en général),
- contribution en branches + pull requests.

## 1.1 Règles de push (norme équipe)

1. Toujours pull puis rebase (ou merge) depuis `dev` avant de push.
2. Respecter la norme de commit.
3. Ne jamais push directement sur `main`.
4. Les merges dans `main` passent uniquement par Pull Request validée par un autre développeur.

## 2. Workflow Git

Schéma type:

1. Création d'une branche de travail depuis `dev`.
2. Développement incrémental avec commits fréquents.
3. Ouverture PR.
4. Revue croisée.
5. Merge si CI OK.

Indicateurs observés dans l'historique local:

- 104 commits au total.
- 23 merges de pull requests.
- activité continue de novembre à février.

## 3. Convention de commits

Format:

- `[TYPE] courte description`
- si besoin de détail: compléter dans la carte Notion associée.

Types normalisés:

- `[ADD]`: nouvelle fonctionnalité
- `[FIX]`: correction de bug
- `[REFACT]`: refactorisation sans changement fonctionnel
- `[DOC]`: documentation
- `[TEST]`: ajout/modification de tests
- `[CHORE]`: maintenance (dépendances, tooling, etc.)

Règle de formulation:

- utiliser un verbe d'action (`ajouter`, `corriger`, `améliorer`, `refactoriser`, `documenter`, `tester`, `mettre à jour`).

Répartition (approx. historique local):

- 31 commits `[ADD]`
- 16 commits `[FIX]`
- 3 commits `[REFACT]`

## 4. Rituels d'équipe

Rythme appliqué:

- weekly le lundi (objectifs, blocages, risques),
- revue de backlog toutes les 1-2 semaines,
- rétro courte à la fin de chaque milestone.

Template de compte-rendu d'appel:

- objectifs de la semaine,
- décisions prises,
- problèmes ouverts,
- actions + responsables + date cible.

## 5. Définition du "Done"

Une tâche est terminée si:

- code mergé,
- tests liés passants,
- doc impactée mise à jour,
- feedback UX intégré (si concerné).

## 6. Améliorations process

1. Ajouter labels GitHub (`bug`, `feature`, `tech-debt`, `accessibility`, `security`).
2. Mesurer lead time PR (création -> merge).
3. Versionner un changelog release.

## 7. Stratégie de branches (norme équipe)

Branches principales:

- `main`: version stable et déployée.
- `dev`: version de test avant merge vers `main`.

Branches secondaires:

- `feature/nom-fonctionnalite`: nouvelle fonctionnalité.
- `fix/description-bug`: correction de bug.
- `chore/description` (ou `/description` selon convention interne): maintenance/mise à jour.

## 8. Éléments à compléter

- lien Notion principal : https://www.notion.so/Castium-2a005e7a44ea80698ad3c03c1575bd95
- lien GitHub Project : https://github.com/users/NicolasPoupon/projects/3

